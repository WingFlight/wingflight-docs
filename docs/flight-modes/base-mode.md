# DAMPED and RATE

With no MANUAL, PASSTHROUGH or leveling mode active, the aircraft flies its
**base mode**. There are two: **DAMPED** (the default) and **RATE**. Both read
the same flat stick channels and share the common stick conditioning
(smoothing, response/accel limiting and yaw dynamic range) and the same
per-axis cubic **Expo**, but they shape the stick differently: DAMPED uses
the **Throws** (`throw`), while RATE uses the rate profile's **Rates** curve
(`rc_rates`). They do different things with the stick:

| Base mode | Stick to surface | Gyro |
|---|---|---|
| **DAMPED** | Moves the surface through the throw | Only damps rotation: P on the gyro plus D, capped by gyro authority |
| **RATE** | Commands a rotation rate | The rate PID closes the loop on the commanded rate, with P, I, D, F and B |

The base mode is selected by the **RATE** switch (box 66). With no RATE
switch assigned, or the switch off, the aircraft flies **DAMPED**, the
default. Assign **RATE** on the [Modes](../configurator/tabs/auxiliary.md)
tab of the Configurator, or on the **Modes** page under *Flight Tuning* in
the [Ethos Lua suite](../ethos-suite/flight-tuning.md#flight-modes). The
throws, rate and expo are on the [Rates](../configurator/tabs/rates.md) tab,
or the **Rates** page in the Ethos Lua suite; gyro authority and I-term stick
limit are on the [Profiles](../configurator/tabs/profiles.md#axis-feel) tab,
or **Flight Feel → Axis Feel** in the Ethos Lua suite.

## Radio setup

Leave the transmitter's roll, pitch and yaw channels linear -- 100% weight,
no dual rates, expo or custom curves -- and keep the same radio trims in both
modes. All rates, expo and throws are set in the flight controller, on
the [Rates](../configurator/tabs/rates.md) tab or the Ethos Lua pages. The
RATE switch only chooses which base mode the controller flies; no radio mix
or mode-specific rate curve is needed.

Trim with the radio in MANUAL or DAMPED, then use
[Trim Capture](trim-capture.md) before flying RATE so the trim is applied as
a surface offset rather than as a rotation command.

## DAMPED

In DAMPED the stick moves the control surface, the way it would on an aircraft
without a gyro, and the gyro only damps rotation:

- Full stick moves the surface by the axis **throw**, a percentage of its
  PASSTHROUGH travel, shaped by the shared axis **Expo**. The defaults are
  41% roll, 33% pitch and 30% yaw, with 30% expo. Set the throws on the
  [Rates](../configurator/tabs/rates.md#throws) tab, the **Rates** page in
  the Ethos Lua suite, or with the CLI `throw` setting; set the expo on the
  Rates table or with the CLI `roll_expo`, `pitch_expo` and `yaw_expo`
  settings.
- The gyro correction is P on the gyro rate plus D, capped by the axis's
  **gyro authority** (5-100% of full surface travel, default 40%). It evens
  out gusts and stops rotation without taking the stick's travel.
- There is no I-term, so radio trims and deployed flaps are plain surface
  offsets: nothing integrates them away and gives them back as a bump when
  they change.
- P, I, D, F, the master gain, gain curves and the rates do not change how far
  the stick moves the surface. Throttle and GPS speed attenuation still scale
  the whole surface command as before (100% with the defaults).
- **MANUAL** is DAMPED without the gyro: the same throw and expo, with no
  attenuation. See [Passthrough and Manual](setup-gyro-off.md).

At the default throws, full stick in DAMPED gives the same travel MANUAL had
before the throws were split out, so a model already set up at the defaults
keeps its full-stick travel. A model with its own rates or F sets the throws
once, for example by measuring what full stick gives in MANUAL.

## RATE

In RATE the stick commands a rotation rate. The rate PID runs with P, I, D, F
and B as before, with two differences:

- **F is a feedforward match in percent** (0-200%, default 65), not an
  absolute gain. At 100 the feedforward alone gives the throw at the
  full-stick rate, and P and I correct the rest. The throw is shared with
  DAMPED and MANUAL: it sets the surface travel RATE's feedforward matches at
  full-stick rate. RATE and DAMPED use the same per-axis expo, so one expo
  setting shapes both stick paths. Stored F values are kept and read as
  percent; values above 200 are clamped when the configuration loads.
- **B** adds stick feel in RATE only. It is off in DAMPED.

The RATE box is permanent ID 66 (flight mode bit 15). Assign **RATE** on the
[Modes](../configurator/tabs/auxiliary.md) tab, or choose it in the Setup
Wizard. **TRADITIONAL** is retired: its box ID 65 and bit 14 stay reserved, and
a leftover TRADITIONAL switch assignment is cleared when the configuration
loads.

### RATE on some axes only

Each axis can be kept out of RATE. With **RATE** off for an axis under
[Axis feel](../configurator/tabs/profiles.md#axis-feel) on the Profiles tab
(`roll_rate_mode`, `pitch_rate_mode`, `yaw_rate_mode`, per PID profile,
default on), that axis stays DAMPED while the RATE switch is on: the stick
moves its surface directly and the gyro only damps. For example, roll can fly
DAMPED with pitch and yaw in RATE. Without the RATE switch every axis is
DAMPED either way.

Leveling, the holds and the fades between modes work per axis as before. The
[Tune Advisor](../ethos-suite/tune-advisor.md) skips an axis that stays
DAMPED, and [Trim Capture](trim-capture.md) is still refused while the RATE
switch is on.

### RATE + TRIM CAPTURE

If you fly RATE, set up [Trim Capture](trim-capture.md) alongside it, on its
own switch. The Configurator groups **RATE** and **TRIM CAPTURE** together on
the Modes tab and in the Setup Wizard for this reason.

RATE reads the stick as a rotation command, so a radio trim offset would keep
commanding a turn. Trim Capture records the radio trim in MANUAL or DAMPED and
applies it as a surface offset on the flight controller. The RATE stick input
then sits at center with the surfaces trimmed, so radio trim is not read as a
rotation command. The capture does not run in RATE, and the captured offset
stays in RAM until restart.

### Flaps

Flaps are not interlocked with the base mode: lowering them does not switch
modes or beep. The mixer moves the flap surfaces, and any
[flap-to-elevator compensation](../configurator/tabs/mixer.md#flap-to-elevator-compensation),
in either mode. What changes is what the gyro does about the pitch change the
flaps cause:

- **DAMPED:** there is no I-term, so a deployed flap is a plain surface offset,
  as on an aircraft without a gyro.
- **RATE:** with the stick centred the loop commands zero pitch rate, so the
  flap's pitching moment is seen as a rate error. P and D resist it, and I
  absorbs part of an uncompensated moment. I is capped by its error limit and
  decays (default 0.6 s time constant), so it settles while the flaps stay
  down rather than winding up, and its small contribution fades out as a brief
  bump when they retract. With flap compensation tuned to cancel the pitch
  change in the mixer, only the short deployment transient reaches the loop.

RATE is a rate command, not an attitude hold. With uncompensated flaps the
aircraft pitches and needs stick correction in RATE. Tune
[flap-to-elevator compensation](../configurator/tabs/mixer.md#flap-to-elevator-compensation)
so the airframe does not pitch when the flaps go down, or fly flaps in DAMPED.

### Leveling and hold modes

[ANGLE](../configurator/tabs/auxiliary.md) and the modes that level with it (failsafe, GPS
rescue, LOITER and RTH) close the roll and pitch loop on either base mode.
[Attitude Hold](atthold.md) and [Trainer](trainer.md) layer on top of the base
mode: on DAMPED an axis tracks through the throw and gets P on the error and I
only while holding or limiting.

Changes between DAMPED and RATE fade over 150 ms, so no surface steps when the
mode changes. Once I has faded out in DAMPED it is cleared, so engaging RATE
or a hold starts from zero rather than a stale trim.

The [Tune Advisor](../ethos-suite/tune-advisor.md) only measures in RATE.

## Settings

| Setting | Scope | Range | Default | What it does |
|---|---|---|---|---|
| `throw` | rate profile | 10-100% | 41 / 33 / 30 | Full-stick travel in DAMPED and MANUAL, as a percentage of the PASSTHROUGH throw, shaped by the shared axis expo; also RATE's full-stick feedforward reference |
| `roll_expo` / `pitch_expo` / `yaw_expo` | rate profile | 0-100% | 30 / 30 / 30 | Shared cubic expo on the RATE curve and the DAMPED/MANUAL throw path; 0 is linear |
| `gyro_authority` | PID profile | 5-100% | 40 / 40 / 40 | Cap on P and D in DAMPED, as a percentage of full surface travel; 100 leaves them uncapped |
| `iterm_stick_limit` | PID profile | 0-100% | 0 / 0 / 0 | Stick deflection in RATE beyond which I stops building; fades out from half this limit. 0 is off |
| `roll_rate_mode` / `pitch_rate_mode` / `yaw_rate_mode` | PID profile | OFF, ON | ON | OFF keeps that axis DAMPED while the RATE switch is on |

These settings need firmware with MSP API 22.17 (the DAMPED base mode). The
throws and shared expo are per rate profile and are on the
[Rates](../configurator/tabs/rates.md) tab; the gyro authority and I-term
stick limit are per PID profile and are on the
[Profiles](../configurator/tabs/profiles.md#axis-feel) tab. The per-axis RATE switch needs firmware from after MSP API 22.17
that includes it; on older firmware every axis follows the RATE switch.
Saving them is refused while the model is armed. `rate_default` was removed: RATE is
selected only by the RATE switch. Earlier snapshots also had a separate
`throw_expo` setting; it is removed and the throws use the shared axis expo
above.
