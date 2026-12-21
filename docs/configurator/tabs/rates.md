# Rates

The Rates tab configures the controller-side stick response: the RATE-mode
rate, expo and shape, and the DAMPED and MANUAL throws. All rates, expo and
throws are set here on the flight controller, not in the radio's channel
mixer.

![Rates tab](../../assets/images/configurator-rates.png)

Rates are independent of PID tuning ([Profiles](profiles.md)) -- rates
shape *stick input*, while profiles control how well the aircraft *tracks*
whatever attitude that input commands.

Like PID profiles, up to six rate profiles can be stored and switched
between from the profile tabs at the top of the page, and copied from one
to another -- the live curve chart and 3D preview update immediately so you
can compare a change before committing to it.

## Set rates and expo in Wingflight, not on the radio

Leave the transmitter's roll, pitch and yaw channels linear: 100% weight,
no dual rates, no expo and no custom curves. The radio is for channel
endpoints, reversing and trims; Wingflight applies the stick shaping.

This works the same whether you fly DAMPED, RATE, or switch between them.
The radio always sends the same flat stick channels, and the RATE switch
only changes how the flight controller interprets them. Shaping the stick
in the radio would stack a second curve on top of the controller's and make
the numbers here (and in the Ethos Lua pages) inaccurate.

For RATE, trim with the radio and use
[Trim Capture](../../flight-modes/trim-capture.md) so the trim is applied as
a surface offset rather than as a rotation command.

## Rate, Shape, and Expo

These values shape the RATE stick path. **Rate** also sets the maximum rate
ANGLE, and the modes that level with it, can command on roll and pitch, so
it still matters when RATE is not selected.

Each axis (Roll, Pitch, Yaw) has three values, and it's worth knowing
exactly what each one changes, because two of them interact in a way
that's easy to get backwards:

- **Rate** sets your top speed -- the rotation rate, in °/s, you get at
  full stick deflection. It's shown directly in the **Max Vel** column, and
  it's the *only* one of the three that changes it. Raise it for a faster,
  more aerobatic top end; lower it for a calmer ceiling on how fast the
  aircraft can rotate no matter how hard you throw the stick.
- **Expo** softens the response right around center, for finer small
  corrections, without touching your top speed. At 0% Expo, the response
  is a dead straight line from center to max. Raising Expo bends more of
  the stick's throw into that straight line's shadow near center (gentler
  small inputs) while still reaching the same Max Vel at full deflection.
- **Shape** sets how sharply the curve bends within that softened region --
  in other words, how much of the rate increase is saved up for the last
  part of the stick throw versus spread evenly across it. Critically,
  **Shape only does anything if Expo is above 0%** -- at 0% Expo the curve
  is a straight line and Shape has no effect at all, since there's no curve
  left for it to shape.

### Quick troubleshooting

| What you're seeing in the air | Try |
|---|---|
| Not enough punch, too slow to snap into a hard maneuver at full stick | Raise Rate |
| Uncontrollable/overshoots on big stick inputs, feels dangerous at full deflection | Lower Rate |
| Small corrections near center feel too sensitive or nervous | Raise Expo |
| Feels numb/dead right around center, hard to make fine corrections | Lower Expo |
| Response feels flat/linear the whole way, no extra "kick" out near the stick ends | Raise Shape |
| Changing Shape doesn't seem to do anything | Check Expo isn't at 0% -- Shape has no effect there |

## Throws

The **Throws** table below the rates sets the stick throw and expo for the
active rate profile, in both **DAMPED** (the default base mode) and
**MANUAL**. See [DAMPED and RATE](../../flight-modes/base-mode.md) for how the
base mode uses them.

| Column | Range | Default | What it does |
|---|---|---|---|
| **Throw [%]** | 10-100 | 41 roll, 33 pitch, 30 yaw | Full-stick surface travel, as a percentage of the PASSTHROUGH throw |
| **Expo [%]** | 0-100 | 30 | Cubic expo on the DAMPED and MANUAL stick path; 0 is linear and higher values soften the centre |

The throws belong to the active rate profile, like the rates and expo above.
In DAMPED and MANUAL the stick moves the surface through the throw and the
PID gains do not change that travel; in RATE the same throw sets the
feedforward match, so at **F = 100** the feedforward alone gives the throw at
full-stick rate. The DAMPED/MANUAL expo and the RATE expo are separate
settings: set them to suit each mode, or match them if you want the two modes
to feel closer around centre. Set each servo's full travel in PASSTHROUGH
first, then choose the axis throws here.

This table needs firmware with MSP API 22.17. The firmware clamps values to
the ranges above, applies changes straight away, and refuses a save while the
model is armed.

## Dynamics (expert mode)

A few extra per-axis shaping options live under Dynamics, hidden unless
expert mode is on:

- **Response Time** smooths the raw stick input itself before it becomes a
  setpoint -- larger values add more smoothing (and more perceived lag), 0
  disables it. Useful for a twitchy transmitter/stick or a deliberately
  softer, more scale-like feel.
- **Setpoint Boost Gain/Cutoff** sharpens the RATE stick path for a snappier
  feel, boosting it based on how fast the stick itself is moving. It does not
  affect DAMPED or MANUAL. This is a different mechanism from the **B**
  (Boost) column in [PID Gains](profiles.md#pid-gains) -- this one reshapes
  the stick signal itself, per rate profile, before it ever reaches the PID
  loop, rather than boosting Feedforward inside the PID loop.
- **Dynamic Ceiling Gain** (Yaw) reduces how much stick travel is needed to
  reach max yaw rate while the stick is moving rapidly toward full
  deflection -- useful for making a fast full-stick yaw flick reliably hit
  max rate.
- **Dynamic Deadband Gain/Filter** (Yaw) temporarily widens the yaw
  deadband while the stick is moving rapidly back through center, to
  smooth out an unwanted wobble on a fast-centering yaw input.
