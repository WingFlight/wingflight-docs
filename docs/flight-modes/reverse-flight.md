# Bidirectional (4D) Throttle

Bidirectional throttle is for aircraft with a motor that can run backwards,
usually on a tilting (thrust vector) mount at the nose. With it, mid stick is
zero thrust, above mid is forward thrust and below mid is reverse thrust. The
flight controller works out when the aircraft has really reversed and turns
the gyro's corrections round at the right moment, so the gyro keeps helping
in both directions.

The default, **NORMAL**, is the usual one-way throttle. It changes nothing on
an existing setup.

!!! warning "New and not yet flown"
    Bidirectional throttle needs firmware and a Configurator that include it.
    It has been tested in the simulator only, not on the bench or in flight.
    Take the propeller off for every first test, and be ready to disarm.

## What you need

- A motor and ESC that can run both ways (a 3D or bidirectional ESC).
- Every motor set to bidirectional (`motor_control_mode = BIDIR`) on the
  [Motors](../configurator/tabs/motors.md) tab. Without this, arming is
  refused with `MOTOR_PROTO`.
- An **ARM** switch on the [Modes](../configurator/tabs/auxiliary.md) tab.
  With bidirectional throttle the sticks never arm or disarm, because the
  throttle stick rests at mid. Without an ARM switch, arming is refused with
  `NO_ARM_SWITCH`.
- On a model with a thrust vector mount, the
  [Thrust Vector](../configurator/tabs/thrust-vector.md) loop set up as usual.

## Setting it up

The Configurator's Setup Wizard covers this: choose bidirectional throttle in
the Motor step, check the ESC neutral and the reverse spin there, set up the
gimbal in the Gimbal step, and pick the 4D flying style. The wizard asks for
THRUST VECTOR as a mode when the model has a gimbal. The settings are also on the
[Receiver](../configurator/tabs/receiver.md#throttle-mode) tab, which shows
the live direction, thrust and gyro factors while you move the stick.

1. Set the ESC itself to bidirectional (3D) mode.
2. On the Receiver tab, set **Throttle Mode** to **Bidirectional (4D)**
   (`throttle_mode = BIDIRECTIONAL`). The Configurator also sets every motor
   to bidirectional. Save; the flight controller reboots.
3. With the propeller off, check that the motor stops with the throttle at
   mid stick, runs forward above and backwards below. With a PWM or OneShot
   ESC, set the ESC's PPM centre throttle to the zero-thrust pulse the
   Configurator shows, or move **ESC neutral** (`esc_neutral`) in the Setup
   Wizard's Motor step to where your ESC initialises.
4. Under **Reversal per Axis**, choose what happens to each axis in reverse
   (see below). The defaults suit a model whose surfaces sit in the free
   airflow.
5. Assign an ARM switch.
6. The model flies [DAMPED](base-mode.md): the gyro only damps, and by itself
   nothing holds the attitude while it flies backwards. Turn on the
   [DAMPED lock](base-mode.md#damped-lock) if you want it held.

To arm, the throttle must be at mid stick, inside the deadband.

## How it reverses

**The sticks do not reverse.** Each stick moves its surfaces and the gimbal
the same way in both directions and keeps its full travel through a reversal,
as on a model without a gyro. You fly the reversed effect as you would
without one. Only the gyro's correction turns round, and it fades out while
it might have the wrong sign.

The two kinds of control turn round at different moments:

- **The gimbal** pushes the nose with the thrust, so it turns round when the
  thrust does. That is a moment after the stick crosses mid: the ESC first
  brakes the prop, then spins it up the other way (`reverse_motor_time`).
- **The surfaces** work with the air flowing over them, so they turn round
  when the aircraft starts flying the other way, after it has stopped
  (`reverse_time_constant`). Between the thrust reversing and the aircraft
  moving the other way, the surfaces' gyro is off. The sticks still move the
  surfaces, and the gimbal's gyro carries the model through the stop.

For each axis you choose what its actuator follows (`reverse_roll_gyro`,
`reverse_pitch_gyro`, `reverse_yaw_gyro`):

| Setting | Use it for |
|---|---|
| **MOTION** (default) | A surface in the free airflow. Its gyro turns round when the direction of flight does. |
| **THRUST** | An actuator whose effect follows the thrust: a surface in the prop wash, or one servo that moves both a surface and the thrust line (a rudder linked to the gimbal, a motor on an elevon). Drive that servo from the surface's stabilized input only. |
| **NONE** | One that never reverses, such as differential thrust. Its gyro fades in with the thrust. |

A surface's gyro never turns round before the throttle has been below mid.

**In a vertical line** with reverse thrust, for example reverse thrust used as
a brake after a dive, the model can keep sinking nose-first for seconds with
the surfaces still working the normal way round. There the vertical speed
decides instead of the estimate: the surfaces turn round when the model
sinks nose-first slower than `reverse_vario_crossover`. This needs an
altitude estimate (a barometer or GPS altitude). Set the crossover to 0 to
turn it off.

**Stick reversal.** With `reverse_roll_stick`, `reverse_pitch_stick` or
`reverse_yaw_stick` set to **ON**, the stick on that axis turns round at the
same moment as its gyro, so the model answers that stick the same way in
both directions.

## DAMPED and other modes

- **DAMPED:** the stick flies the throw in both directions. The
  [DAMPED lock](base-mode.md#damped-lock) reverses and fades with the gyro.
- **Modes with an I-term**, such as ANGLE and ATT HOLD, keep it through the
  handover and start each direction from the trim they last learned in that
  direction. These trims are cleared on the ground.
- **MANUAL:** the same stick travel without the gyro. With bidirectional
  throttle and THRUST VECTOR on, MANUAL also drives the gimbal from the stick.
- **PASSTHROUGH:** unchanged.
- **[Trim Capture](trim-capture.md)** in flight works only while flying
  forward; in reverse or a hang the flight controller refuses it (reason "not
  flying forward"). A ground save works in any mode.
- **[Prop-Hang Relax](prop-hang-relax.md)** also detects the tail-up hang on
  reverse thrust.

## Arming and safety

- Arming needs the ARM switch, the throttle at mid stick inside the deadband,
  and every motor set to bidirectional.
- Once airborne, the throttle resting in the deadband does not disarm the
  model and does not count as idle.
- Failsafe sets zero thrust. [GPS Rescue](gps-rescue.md) falls back to
  landing. [GPS RTH and Loiter](gps-rth.md) do not engage.

!!! note "Bidirectional PWM and OneShot ESCs, any throttle mode"
    A motor set to bidirectional on PWM or OneShot now rests at the ESC's
    neutral when stopped: `esc_neutral`, or the middle of **Throttle
    Minimum** to **Throttle Maximum** when it is 0. Before, it rested at
    **Minimum Command**, which a 3D ESC reads as full reverse. DShot is not
    affected.

## Settings

All are global settings, not per profile.

| Setting | Range | Default | What it does |
|---|---|---|---|
| `throttle_mode` | `NORMAL`, `BIDIRECTIONAL` | `NORMAL` | `BIDIRECTIONAL` turns on 4D throttle |
| `throttle_deadband` | 0-200 µs | 40 | The motor is stopped this far either side of mid stick |
| `throttle_reverse_hysteresis` | 0-200 % | 50 | How far past the deadband, as a percentage of it, the stick must go to change direction |
| `throttle_reverse_limit` | 10-100 % | 100 | The largest reverse thrust |
| `reverse_motor_time` | 10-1000 ms | 80 | How long the ESC, motor and prop take to reverse |
| `reverse_time_constant` | 50-5000 ms | 400 | How quickly the model's speed follows the thrust |
| `reverse_fade` | 1-50 % | 15 | The thrust or speed over which a gyro correction fades back in |
| `reverse_motor_dwell` | 0-250 ms | 0 | How long the motor rests at zero before it may reverse |
| `reverse_roll_gyro`, `reverse_pitch_gyro`, `reverse_yaw_gyro` | `MOTION`, `THRUST`, `NONE` | `MOTION` | When that axis' gyro turns round, see [How it reverses](#how-it-reverses) |
| `reverse_roll_stick`, `reverse_pitch_stick`, `reverse_yaw_stick` | `OFF`, `ON` | `OFF` | `ON`: the stick turns round with that axis' gyro |
| `reverse_vario_crossover` | 0-200 (0.1 m/s) | 30 | Nose-first sink rate at which the surfaces turn round in a vertical line; 0 is off |
| `reverse_vario_fade` | 1-100 (0.1 m/s) | 15 | Fade either side of the crossover |
| `esc_neutral` | 0-2000 µs | 0 | Zero-thrust pulse of a bidirectional PWM or OneShot ESC; 0 is the middle of the throttle range |

The settings can't be saved from the Configurator while the model is armed.
The motor settings take effect after a reboot, `esc_neutral` at once.

## Logs

The Blackbox header records the settings on a `reverse_flight` line. Debug
mode `REVERSE_FLIGHT` logs:

| Field | Value |
|---|---|
| 0 | Measured speed along the body axis in a vertical line, cm/s (0 when not measured) |
| 1 | Throttle, x1000 (-1000 full reverse to 1000 full forward) |
| 2 | Estimated thrust, x1000 |
| 3 | Estimated speed, x1000 |
| 4 | Gimbal gyro factor, x1000 (-1000 reversed to 1000 normal) |
| 5 | Surface gyro factor, x1000 |
| 6 | Direction (1 forward, -1 reverse) |
| 7 | Internal state |
