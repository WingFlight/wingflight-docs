# Rates

The Rates tab configures the controller-side stick response: the Rate,
Expo and DAMPED and MANUAL throws. All rates, expo and throws are set here
on the flight controller, not in the radio's channel mixer.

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

## Rate and Expo

These values shape the stick path. **Rate** sets the full-stick rotation
rate in RATE and the maximum rate ANGLE, and the modes that level with it,
can command on roll and pitch, so it still matters when RATE is not selected.
**Expo** is shared by the RATE curve and the DAMPED/MANUAL throw path.

Each axis (Roll, Pitch, Yaw) has two values:

- **Rate [°/s]** sets your top speed: the rotation rate at full stick in
  degrees per second, from 5 to 1000 °/s in 5 °/s steps (default 250 roll,
  200 pitch, 150 yaw). The firmware stores it as Rate % (1-200%,
  100% = 500 °/s), and the Configurator, Ethos Lua page and EdgeTX Lua page
  all show and edit the full-stick °/s. Raise it for a faster, more
  aerobatic top end; lower it for a calmer ceiling on how fast the aircraft
  can rotate no matter how hard you throw the stick. An **Active** badge
  appears on the Rate row while RATE mode is active.
- **Expo [%]** softens the response right around center, for finer small
  corrections, without touching your top speed. At 0% Expo, the response
  is a dead straight line from center to max. Raising Expo bends more of
  the stick's throw into that straight line's shadow near center (gentler
  small inputs) while still reaching the same rate at full deflection. The
  same cubic expo shapes the throw path in DAMPED and MANUAL, so one expo
  per axis sets the feel in every mode.

### Quick troubleshooting

| What you're seeing in the air | Try |
|---|---|
| Not enough punch, too slow to snap into a hard maneuver at full stick | Raise Rate |
| Uncontrollable/overshoots on big stick inputs, feels dangerous at full deflection | Lower Rate |
| Small corrections near center feel too sensitive or nervous | Raise Expo |
| Feels numb/dead right around center, hard to make fine corrections | Lower Expo |

## Throws

The **Throws** table below the rates sets the stick throw for the active
rate profile, in both **DAMPED** (the default base mode) and **MANUAL**.
The throw is shaped by the shared axis **Expo** above. See
[DAMPED and RATE](../../flight-modes/base-mode.md) for how the base mode
uses them.

| Column | Range | Default | What it does |
|---|---|---|---|
| **Throw [%]** | 10-100 | 41 roll, 33 pitch, 30 yaw | Full-stick surface travel, as a percentage of the PASSTHROUGH throw |

The throws belong to the active rate profile, like the rate and expo above.
In DAMPED and MANUAL the stick moves the surface through the throw, shaped
by the shared axis expo, and the PID gains do not change that travel; in
RATE the same throw sets the feedforward match, so at **F = 100** the
feedforward alone gives the throw at full-stick rate. Because the expo is
shared, changing it affects both RATE and the DAMPED/MANUAL stick feel. Set
each servo's full travel in PASSTHROUGH first, then choose the axis throws
here.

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
