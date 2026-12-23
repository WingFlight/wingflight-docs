# Adaptive Attitude Lock Internals

How the Adaptive Attitude Lock (AAL) flight mode works inside the firmware.
For flying and tuning it, see [Adaptive Attitude Lock](../../flight-modes/aal.md).
Read [Flight Dynamics](flight-dynamics.md) first; the conventions here are the
ones in its section 1.

| Part | Source (wingflight-firmware) |
|---|---|
| Algorithm | [flight/aal.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/flight/aal.c), [flight/aal.h](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/flight/aal.h) |
| Forced RATE base mode, I-term off, setpoint hook | [flight/pid.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/flight/pid.c) (`aalIsActive()`) |
| Mode priority and gating | [fc/core.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/fc/core.c) `processRxModes()` |
| Settings | `aalConfig_t` in [pg/pid.h](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/pg/pid.h), defaults in [pg/pid.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/pg/pid.c), CLI in [cli/settings.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/cli/settings.c) |
| MSP | 11 bytes at the end of `MSP_PID_PROFILE` / `MSP_SET_PID_PROFILE`, after prop-hang relax, in [msp/msp.c](https://github.com/WingFlight/wingflight-firmware/blob/master/src/main/msp/msp.c) |
| Unit tests | `src/test/unit/aal_unittest.cc` |

## Identity

| Item | Value |
|---|---|
| Box | `BOXAAL`, name `ADAPTIVE ATT LOCK`, permanent ID 67. Reported only with an accelerometer |
| Flight mode flag | `AAL_MODE`, bit 16. `flightModeFlags` is now 32 bits wide |
| Debug mode | `DEBUG_AAL`, per axis through `debug_axis` |
| CRSF flight mode string | `AAL` (after `ATT HOLD`, before `TRIM CAPTURE`) |
| Parameter group | `PG_AAL_CONFIG`, an array of `aalConfig_t`, one per PID profile, version 0. Separate storage, like `pidAxisConfig_t`, so adding it did not reset PID profiles |
| Blackbox header | `aal` = gain roll, pitch, yaw, deadband, authority_min, max_error, relax_time, capture_time, max_rate |
| Mode override | `BOXAAL` may be forced disarmed by the bench mode override (`isModeOverrideAllowed()`), like ANGLE and ATT HOLD |

## Settings and units

Stored values, as on the CLI and the wire. `aalInit()` converts them on
profile load and clamps them again there, because `MSP_SET_PID_PROFILE` is not
the only way in.

| Field | Stored | Runtime | Default |
|---|---|---|---|
| `gain[3]` | U8, deg/s per degree ×10, ≤ 250 | ÷ 10 | 40 |
| `deadband` | U8, percent stick | 0..1 | 5 |
| `authority_min` | U8, percent | 0..1 | 0 |
| `max_error` | U8, degrees, 5-80 | rad | 30 |
| `relax_time` | U8, 10 ms, ≥ 1 | s | 20 (200 ms) |
| `capture_time` | U16, ms, ≤ 2000 | s | 300 |
| `max_rate` | U16, deg/s, 10-1800 | deg/s | 300 |

On the wire the order is gain roll, pitch, yaw, deadband, authority_min,
max_error, relax_time (U8 each), capture_time, max_rate (U16 each). The
firmware reads the block only when all 11 bytes are present, so an older
client's shorter write leaves the lock untouched. MSP reset of the PID profile
also resets the AAL block.

## Signal chain

AAL is a layer in `pidApplySetpoint()`, in the same place as ATT HOLD and
TRAINER, and only when ATT HOLD is not active:

```
 sp.setpoint (RATE stick, deg/s, gyro sign)
      │
      ▼
 aalApply(axis): rate_i = setpoint_i + correction_i
      │
      ▼
 rate PID on RATE (P, D, F, B; I weight faded to 0) ─► mixer
```

The work is done once per PID loop, on the roll call (`aalUpdate()`); the
pitch and yaw calls only add their correction.

### 1. Reference integration

The reference `q_ref` is a unit quaternion in the same frame as the IMU's
`q` (sensor frame relative to earth). Each loop it is advanced by the pilot's
rate command:

```
q_ref <- normalize(q_ref (x) [1, 0.5·ω·dT])      ω = DEG→RAD(getSetpoint(roll, pitch, yaw))
```

This is the same first-order step `imuMahonyAHRSupdate()` uses to integrate
the gyro, in the same body frame. `getSetpoint()` is already in the gyro sign
convention (RC yaw is negated once in `setpoint.c`), so while the gyro equals
the setpoint, `q_ref` and `q_est` move alike and the error stays at zero. The
error is therefore the attitude-space integral of (setpoint − gyro), plus
whatever the estimator's accelerometer correction adds to `q_est`.

`dT` is `pidGetDT()`. The attitude task runs at 500 Hz, slower than the PID
loop, so `q_est` is up to one attitude period old.

### 2. Error

```
q_e = conj(q_est) (x) q_ref,  sign-flipped so w >= 0      (shortest path)
e   = rotation_vector(q_e) = axis × angle (rad), body frame
```

`aalQuatToRotationVector()` uses `2·atan2(|v|, w) / |v|`, so the measure is
the true angle (unlike the hold engine's `2 × vector part`, which saturates at
2 rad). Component `e_i` has the sign of the rate needed on body axis `i` to
reach the reference, the same sign as setpoint and gyro on that axis. No Euler
angles are used, so the attitude sign quirks (pitch positive nose-down) do not
apply.

### 3. Authority

Per axis, from the stick deflection `d = getDeflection(i)` (after the RC
deadband, ±1):

```
x   = clamp((|d| − deadband) / (1 − deadband), 0, 1)
a_i = a_min + (1 − a_min)·(1 − x)²
```

Full authority inside the deadband, falling quickly at first to `a_min` at
full stick.

### 4. Relaxation

The anchor relaxes towards `q_est` per axis on the body-frame error:

```
relax_i = 1 − a_i       (1 on the ground, 1 while the mixer is saturated on axis i)
e_i    <- e_i − e_i·min(relax_i·dT / relax_time, 1)
```

A centred stick keeps the whole reference; full stick tracks the aircraft with
time constant `relax_time`. On the ground (`!isAirborne()`) and while
`pidAxisSaturated(i)`, relax is forced to 1: nothing should build up against
an aircraft sitting on the ground, and on a saturated axis more correction is
unattainable, so stored error would only come back as a kick.

### 5. Stored-error bound

```
if |e| > max_error:  e <- e · max_error / |e|
```

The stored error itself is bounded, not just the output, so a large
correction can never come back later. With `max_error` at most 80°, below 90°,
the shortest-path error cannot flip sides.

If any axis relaxed or the bound applied, the reference is rebuilt from the
estimate: `q_ref = normalize(q_est (x) quat(e))`. Otherwise `q_ref` is left
alone, so a long lock with centred sticks does not accumulate rounding.

### 6. Spring and vector clamp

```
strength     = capture · (airborne ? 1 : 0.25)
correction_i = strength · a_i · gain_i · RAD→DEG(e_i)        deg/s
if |correction| > max_rate:  correction <- correction · max_rate / |correction|
```

`capture` ramps 0 → 1 over `capture_time` after engaging. The clamp is on the
three-axis vector, so it keeps the direction of the correction.

### 7. Rate loop

While `aalIsActive()`:

- `pidRateAxis()` returns true on every axis: AAL flies on RATE whatever the
  RATE switch says, because the reference moves by the rate command. From
  DAMPED the change fades over the usual 150 ms base-mode blend.
- `pidItermTarget()` returns 0, so the I weight fades to zero on all axes. The
  spring and the rate PD are the only feedback, so no hidden integral can wind
  up behind the bounded error.
- Prop-hang relax does not treat it as plain rate flight.

## Mode arbitration and lifecycle

In `processRxModes()` AAL is the last entry of the leveling-family chain:
**ATTHOLD > ANGLE > TRAINER > AAL**. Any of those switches clears `AAL_MODE`.
The lock is then fed:

```
aalSetState(FLIGHT_MODE(AAL_MODE) && !safetyLevelingActive && !mixerStabilizationBypassed())
```

with `safetyLevelingActive = ANGLE | GPS_RESCUE | FAILSAFE | LOITER | RTH`, so
failsafe, the GPS modes, PASSTHROUGH and MANUAL preempt it. A rising edge
(`aalReset()`) starts `q_ref` at the current `q_est`, zeroes the error and
restarts the capture fade; a falling edge discards all state. So the lock
always restarts from the current attitude after it was preempted. Until
`isAttitudeEstimateReady()`, `aalUpdate()` resets every loop and makes no
correction.

The `AAL_MODE` flag stays set while the lock is preempted by a safety mode or
bypassed; `aalIsActive()` is the engaged state.

## Debug fields

`DEBUG_AAL`, for the `debug_axis` axis:

| Field | Value |
|---|---|
| 0 | Output rate setpoint, deg/s |
| 1 | Error `e_i`, degrees ×10 |
| 2 | Authority `a_i`, ×1000 |
| 3 | Correction, deg/s ×10 |
| 4 | Relax weight `relax_i`, ×1000 |
| 5 | Capture fade, ×1000 |
| 6 | Flags: bit 0 clamped by `max_error`, bit 1 mixer saturated, bit 2 on the ground |

## Known limitations

- **No I-term.** A steady disturbance is held with a steady error of
  roughly (rate-loop shortfall) / gain. A separate bias path that learns it is
  future work.
- **Yaw is relative.** The yaw component holds against the estimator's yaw,
  which without a magnetometer is gyro integration (with GPS course when
  available) and drifts.
- **Ground.** Before `isAirborne()` latches, the spring is at 25 % and the
  reference relaxes fully, so the bench shows a gentle correction that fades
  with `relax_time`.
- **Saturation.** While the mixer is saturated on an axis the stored error on
  that axis relaxes, so an attitude lost through lack of authority is not
  recovered later.
- **Telemetry.** The numeric flight mode sensor (ID 89, CRSF custom `0x1201`,
  U16) carries only the low 16 bits of `flightModeFlags`, so it cannot show
  bit 16. The CRSF flight mode string can.
- **Telemetry status bit 21** ("a flight aid is holding") is not set by AAL.

Other modules treat AAL as they treat ATT HOLD:

- **Trim Capture** is refused while `AAL_MODE` is set (`trimModeActive()` in
  `flight/trim_capture.c`), since AAL flies RATE whatever the RATE switch says.
- **Tune Advisor** does not sample while `AAL_MODE` is set
  (`plainRateFlight()` in `flight/tune_advisor.c`): the spring shapes the
  setpoint, so it is not plain RATE flight.
- **`MSP2_WING_BASE_MODE_CONFIG`** bit 0 ("RATE flown now") is also set while
  the lock is engaged.
