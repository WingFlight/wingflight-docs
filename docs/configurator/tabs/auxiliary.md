# Modes

The Modes tab maps flight modes and other
switchable features onto transmitter auxiliary channels -- defining which
switch position(s) activate ARM,
[Attitude Hold](../../flight-modes/atthold.md),
[Trim Capture](../../flight-modes/trim-capture.md),
[Trainer Mode](../../flight-modes/trainer.md), and any other mode
supported by the firmware.

![Modes tab](../../assets/images/configurator-auxiliary.png)

Each mode card shows the live channel position (a marker on the slider) so
you can confirm a switch flip actually lands inside the range you've set,
without needing to fly to find out.

With no flight mode switch on, the aircraft flies
[DAMPED](../../flight-modes/base-mode.md), which needs no assignment.
**TRIM CAPTURE** (box 60) is in the **Flight** group, next to **MANUAL**: it
captures the radio trim in MANUAL or DAMPED and keeps it in RAM until restart,
so ANGLE, ATT HOLD and the GPS modes don't read the radio trim as stick input.
See [Trim Capture](../../flight-modes/trim-capture.md).

**RATE** (box 66) is removed: **TRADITIONAL** (box 65) was retired before it.
Their boxes stay reserved, and leftover assignments, and conditions linked to
them, are cleared when the configuration loads.

For [Trim Capture](../../flight-modes/trim-capture.md), the card's **?** help
explains the capture steps: arm in MANUAL or DAMPED, trim with the radio, keep
the sticks still and hold the switch until captured. An in-flight capture stays
in RAM until restart; the same switch used disarmed on the ground saves the
trim to the settings.

## Ranges and Links

A mode activates from one of two kinds of assignment, and a single mode can
have several of either:

- A **Range** watches one receiver channel -- the mode is active whenever
  that channel's value falls between the Min/Max you set, so a 3-position
  switch can, for example, leave a mode off, on, or on-with-a-different-
  range depending on position.
- A **Link** activates a mode automatically whenever a *different* mode is
  already active -- useful for bundling modes together (e.g. always
  enabling one mode alongside another) without needing a spare switch or
  matching their ranges by hand. ARM can't be linked to or from, and a mode
  already defined by a link can't itself be linked to (no chained links).

When a mode has more than one Range/Link, each one past the first gets an
**AND**/**OR** setting: the mode activates when *all* of its AND
conditions are true, or when *at least one* OR condition is true.

Changes here don't take effect on the flight controller until you hit
Save.

## Choosing a training mode

Use **ANGLE** for stick-commanded attitude and a return toward level when the
sticks are centered. Use **TRAINER** for DAMPED flight with pitch/bank
limits and no self-leveling. See [Trainer Mode](../../flight-modes/trainer.md)
for a comparison and setup instructions.

TRAINER is available without Expert Mode in updated Configurators; older
versions hide it behind Expert Mode. It also requires an available
accelerometer and firmware built with trainer support. If **Hide unused modes**
is enabled, turn it off to find a mode that has no switch range yet.

Give ANGLE and TRAINER separate switch ranges: enabling them together
does not combine their behavior.
