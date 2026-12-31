# Rates

The Rates tab sets how far the sticks move the surfaces: a **Throw** and an
**Expo** for roll, pitch and yaw, used in DAMPED and MANUAL. They are set here
on the flight controller, not in the radio's channel mixer.

![Rates tab](../../assets/images/configurator-rates.png)

They are independent of PID tuning ([Profiles](profiles.md)): the PID gains do
not change how far the stick moves a surface.

Like PID profiles, up to six rate profiles can be stored and switched
between from the profile tabs at the top of the page, and copied from one
to another -- the live curve chart updates immediately so you can compare a
change before committing to it.

## Set throws and expo in Wingflight, not on the radio

Leave the transmitter's roll, pitch and yaw channels linear: 100% weight,
no dual rates, no expo and no custom curves. The radio is for channel
endpoints, reversing and trims; Wingflight applies the stick shaping. Shaping
the stick in the radio would stack a second curve on top of the controller's
and make the numbers here (and in the Lua pages) inaccurate.

For [Trim Capture](../../flight-modes/trim-capture.md), trim with the radio and
capture the trim in MANUAL or DAMPED, so ANGLE, ATT HOLD and the GPS modes see
the trimmed stick as centred.

## Throws

| Row | Range | Default | What it does |
|---|---|---|---|
| **Throw [%]** | 10-100 | 41 roll, 33 pitch, 30 yaw | Full-stick surface travel in DAMPED and MANUAL, as a percentage of the PASSTHROUGH throw |
| **Expo [%]** | 0-100 | 30 | Softens the response around center without changing the full-stick travel. 0 is a straight line |

Set each servo's full travel in
[PASSTHROUGH](../../flight-modes/setup-gyro-off.md#passthrough-set-your-throws-here)
first, then choose the axis throws here. See
[DAMPED](../../flight-modes/base-mode.md) for how the base mode uses them.

The firmware clamps values to the ranges above, applies changes straight away,
and refuses a save while the model is armed. The throws need firmware with MSP
API 22.17; with older firmware the tab shows the rate settings that firmware
uses instead.

### Quick troubleshooting

| What you're seeing in the air | Try |
|---|---|
| Not enough punch, too slow to snap into a hard maneuver at full stick in DAMPED or MANUAL | Raise Throw |
| Uncontrollable/overshoots on big stick inputs, feels dangerous at full deflection | Lower Throw |
| Small corrections near center feel too sensitive or nervous | Raise Expo |
| Feels numb/dead right around center, hard to make fine corrections | Lower Expo |

## Dynamics (expert mode)

A few extra per-axis shaping options live under Dynamics, hidden unless
expert mode is on:

- **Response Time** smooths the raw stick input itself before it becomes a
  setpoint -- larger values add more smoothing (and more perceived lag), 0
  disables it. Useful for a twitchy transmitter/stick or a deliberately
  softer, more scale-like feel.
- **Setpoint Boost Gain/Cutoff** sharpened the stick in RATE mode, which
  current firmware no longer has. It does not affect DAMPED or MANUAL. This is
  a different mechanism from the **B**
  (Boost) column in [PID Gains](profiles.md#pid-gains) -- this one reshapes
  the stick signal itself, per rate profile, before it ever reaches the PID
  loop, rather than boosting Feedforward inside the PID loop.
- **Dynamic Ceiling Gain** (Yaw) reduces how much stick travel is needed to
  reach full yaw while the stick is moving rapidly toward full
  deflection -- useful for making a fast full-stick yaw flick reliably hit
  full travel.
- **Dynamic Deadband Gain/Filter** (Yaw) temporarily widens the yaw
  deadband while the stick is moving rapidly back through center, to
  smooth out an unwanted wobble on a fast-centering yaw input.
