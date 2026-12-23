# Adaptive Attitude Lock

Adaptive Attitude Lock (AAL) keeps the attitude you command. The stick moves a
**reference attitude**, and a spring pulls the aircraft back to that reference
whenever something else moves it: a gust, torque roll, a trim or CG change.
Centre the sticks and the aircraft stays where you left it, in any
orientation: upright, inverted, knife-edge or in a hover.

The spring is strongest with the sticks centred and fades as you move a stick
out, so full stick feels like plain [RATE](base-mode.md). The Configurator
calls the mode **ADAPTIVE ATT LOCK** (box permanent ID 67).

## How it differs from RATE and Attitude Hold

| | RATE | [Attitude Hold](atthold.md) | Adaptive Attitude Lock |
|---|---|---|---|
| Stick | Rotation rate | Passes through to the base mode while that axis tracks | Rotation rate. AAL always flies on RATE, whatever the RATE switch says |
| Centred stick | The rate loop holds zero rotation; the I-term holds against slow disturbances | Each axis freezes its attitude once it has stopped rotating, then holds it | The reference stops where the stick stopped; the spring holds the aircraft to it |
| Stick out | Rate command only | No hold on that axis | The reference moves with the stick; the spring stays on at reduced strength, so a gust during a manoeuvre is still corrected |
| Releasing a stick | Stops rotating | Settles, then freezes (up to 0.4 s) | No settle step: the reference has already stopped |
| Large disturbance | Not corrected back | Gives up after 90° of error or a 3 s stall | The stored error is bounded by **Max attitude error**; beyond it the reference is dragged along |
| I-term | On | On, slowly drained while holding | Off on all axes |

Attitude Hold switches each axis between tracking and holding. AAL has no
such switch: it always holds a reference, and the stick moves the reference.
While the aircraft follows the stick exactly, the error stays at zero and the
spring does nothing. It only acts on the difference between where you asked
the aircraft to go and where it went.

## Setting it up

1. Update the Configurator and the radio scripts. The AAL settings are sent at
   the end of the PID profile, so older clients neither show nor change them.
2. Put **ADAPTIVE ATT LOCK** on a switch position of its own, on the
   [Modes](../configurator/tabs/auxiliary.md) tab or in the Mode switches step
   of the [Setup Wizard](../getting-started/aircraft-setup.md) (Configurator or
   Ethos suite). It is optional and not assigned unless you add it. The wizard
   warns if its range shares a switch position with ANGLE, ATT HOLD or
   TRAINER, because those override it there.
3. Keep a way out on another switch position: DAMPED or RATE with AAL off,
   or MANUAL. ATT HOLD, ANGLE and TRAINER also override AAL (see
   [Mode priority](#mode-priority)).
4. AAL flies on RATE, so your [Rates](../configurator/tabs/rates.md) set the
   stick feel. Make sure they suit you in RATE first. While AAL is engaged
   the Rates tab shows RATE as the active base mode.
5. Capture the radio trim with [Trim Capture](trim-capture.md) in MANUAL or
   DAMPED. The captured trim is added to the surfaces in AAL too. An
   uncaptured radio trim is read as stick and slowly moves the reference.
6. The settings are on the [Profiles](../configurator/tabs/profiles.md#flight-mode-settings)
   tab under **Adaptive Attitude Lock**, shown once the mode has a switch
   assigned. On the radio they are on Flight Modes → **Att Lock** (Ethos, see
   [Flight Tuning](../ethos-suite/flight-tuning.md#flight-modes)) and in the
   **Adaptive Att Lock** section of **Profile - Various** (EdgeTX).

Engaging AAL from DAMPED fades the base mode to RATE over 150 ms, the same as
the RATE switch. The reference starts at the attitude the aircraft is in when
the mode engages, and the spring fades in over **Capture fade-in**, so
switching it on does not jerk the aircraft.

## Settings

Per PID profile. They follow profile selection, copying and reset.

| Configurator | CLI | Range | Default | What it does |
|---|---|---|---|---|
| Roll / Pitch / Yaw spring gain | `aal_gain` (roll, pitch, yaw) | 0-25.0 °/s per ° (CLI 0-250, ×10) | 4.0 (CLI `40,40,40`) | Correction rate per degree of error. 0 turns the spring off on that axis |
| Stick deadband | `aal_deadband` | 0-100 % | 5 | Stick deflection treated as centred: full spring, and the reference is kept |
| Spring at full stick | `aal_authority_min` | 0-100 % | 0 | Spring strength left at full stick |
| Max attitude error | `aal_max_error` | 5-80° | 30 | The most error the reference may store |
| Reference relax time | `aal_relax_time` | 10-2500 ms (CLI 1-250, ×10 ms) | 200 ms (CLI 20) | How fast the reference catches up with the aircraft at full stick |
| Capture fade-in | `aal_capture_time` | 0-2000 ms | 300 | Spring fade-in after the mode engages; 0 engages at once |
| Max correction rate | `aal_max_rate` | 10-1800 °/s | 300 | Clamp on the spring's correction rate |

### Tuning

Start with the defaults, at a safe height, in smooth air. Change one setting
at a time.

- **Spring gain.** If the aircraft drifts off and comes back slowly, or feels
  soft after a gust, raise the gain on that axis a step at a time (for
  example 4.0, 5.0, 6.0). If it wobbles or oscillates after a disturbance or
  after you centre the stick, lower it. The spring acts through the rate
  loop, so an aircraft that does not track well in RATE will not hold well in
  AAL: tune RATE first. Yaw can usually take a lower gain than roll and pitch.
- **Stick deadband.** Inside it the reference does not move and the spring is
  at full strength. Raise it if small stick movements, a worn gimbal or an
  uncaptured trim make the reference creep. Lower it if fine corrections near
  centre feel dead.
- **Spring at full stick.** The spring fades from full at the deadband to this
  value at full stick, along a curve that drops quickly at first. At 0 (the
  default) full stick flies exactly like RATE. Raise it to keep some lock
  during big inputs, at the cost of the stick feeling heavier at the end of
  its travel.
- **Max attitude error.** If the aircraft is pushed further than this from the
  reference, the reference is dragged along, so the spring never pulls back by
  more than this. Lower it if recoveries from large upsets are too violent;
  raise it to hold through larger disturbances. With the default gain the
  correction for a 30° error is 4 × 30 = 120 °/s.
- **Reference relax time.** While a stick is out of the deadband, the
  reference relaxes towards the aircraft's real attitude: fully at full stick,
  partly in between. A shorter time means less is pulled back when you centre
  the stick after a hard manoeuvre; a longer time keeps more of the lock while
  you fly. If the aircraft carries on past where you stopped after a fast roll
  or loop, shorten it.
- **Capture fade-in.** Lengthen it if switching AAL on still gives a bump.
- **Max correction rate.** A clamp on the spring's correction, applied to the
  roll, pitch and yaw correction together so its direction is kept. It only
  matters when gain × max error is above it, which it is not with the
  defaults. Lower it to soften recoveries from large upsets.

## Mode priority

- An **ATT HOLD**, **ANGLE** or **TRAINER** switch overrides AAL, so turning
  one of them on is an immediate way out.
- **Failsafe**, **GPS Rescue**, **RTH** and **Loiter** take over from AAL.
- **PASSTHROUGH** and **MANUAL** bypass it.

When AAL is back in charge after any of these, it starts again from the
aircraft's current attitude, with the spring fading in, instead of returning
to an old reference.

## Limits

- **No I-term.** The rate loop's I-term is off on all axes while AAL is on;
  the spring and the rate loop's P and D are the only feedback. A steady
  disturbance (an out-of-trim surface, a CG offset, steady torque roll) is
  held with a small steady error, larger with a lower gain. Capture the trim
  so the spring does not have to hold it.
- **Yaw is held relative only.** There is no magnetometer heading: yaw is held
  against the flight controller's own attitude estimate, which can drift
  slowly.
- **On the ground** (before [flight is detected](index.md#flight-detection))
  the spring works at 25 % of its strength and the reference follows the
  aircraft with the relax time, so nothing builds up while the aircraft sits
  on the ground.
- **At the surface limit.** While the mixer is saturated on an axis (the
  surface is at its limit), the stored error on that axis relaxes: more
  correction is not possible, and holding it back would only come back as a
  kick later.
- **No attitude estimate, no lock.** Until the flight controller has an
  attitude estimate, AAL makes no correction.
- **Telemetry.** The CRSF flight mode string shows `AAL`. The numeric flight
  mode sensor that the radio scripts read is 16 bits wide and cannot show AAL,
  so radio callouts and dashboards show the other active modes instead. See
  [Telemetry](../reference/telemetry.md).

## Testing

1. **Bench, props off.** Remove the propeller. With AAL on, tilt the model by
   hand on each axis: the surfaces should push back against the movement,
   gently (25 % before flight is detected), and return to centre shortly
   after you stop. If a surface helps the movement instead, do not fly: check
   the gyro direction in the [Setup Wizard](../getting-started/aircraft-setup.md)
   first. Then switch ATT HOLD, ANGLE, TRAINER, MANUAL and PASSTHROUGH on in
   turn and check each one takes over.
2. **First flights.** Take off in your usual mode. At a safe height, in smooth
   air, switch AAL on in straight and level flight. Make small inputs and
   centre the stick: the model should stop where you left it. Then try gentle
   rolls and loops, and inverted flight.
3. **Then** knife-edge, harrier, hover and other 3D manoeuvres, and
   low-speed flight, once the gains are settled.

## Logging

Set the Blackbox debug mode to `AAL` (`set debug_mode = AAL`) and choose the
axis with `debug_axis` (0 roll, 1 pitch, 2 yaw). The fields are for that
axis:

| Field | Value |
|---|---|
| 0 | Rate setpoint sent to the rate loop (stick plus correction), °/s |
| 1 | Attitude error, ° ×10 |
| 2 | Spring authority, ×1000 (1000 = full) |
| 3 | Spring correction rate, °/s ×10 |
| 4 | Reference relax weight, ×1000 (1000 = relaxing at the full rate) |
| 5 | Capture fade-in, ×1000 (1000 = spring fully in) |
| 6 | Flags: 1 error clamped to Max attitude error, 2 mixer saturated on this axis, 4 on the ground |

The Blackbox header records the AAL settings of the active profile in one
`aal` line. How the lock works inside the firmware is in
[Adaptive Attitude Lock Internals](../contributing/tech/aal.md).
