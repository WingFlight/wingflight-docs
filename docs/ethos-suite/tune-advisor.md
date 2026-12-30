# Tune Advisor

While you fly in DAMPED, the flight controller measures how the gyro damps your model. The Tune Advisor page
combines your last flights and suggests what to change on each axis. **Save** writes the change for you. Then fly
again and come back.

*Configuration* → *Flight Tuning* → *Tune Advisor*

It looks at three things:

| | Question | What it changes |
| --- | --- | --- |
| **Wobble** | Does the model swing by itself while you hold the stick still? | Lowers P and D |
| **Stops** | Does the model bounce back when you centre the stick? | Raises P, or Gyro authority when the gyro is already at its limit |
| **Stick** | Does the gyro work against your stick in a turn? | Tells the gyro how fast the model turns |

It gives no advice on the [DAMPED lock](../flight-modes/base-mode.md#damped-lock).

It needs firmware newer than 0.0.47 on a board with more than 128 KB of flash. Other firmware shows *Needs newer
firmware*. The radio's background task must be running.

## Fly for it

1. Fly in DAMPED. Time in any other mode is not counted.
2. Roll, then centre the stick and let the model settle. Do at least ten of those, then the same with pitch and, if
   you like, rudder.
3. Fly straight for a while without touching the stick, at low and at high throttle.
4. Land and disarm. **Keep the pack plugged in until the radio says "Tune data saved"**, about 15 seconds. Until then
   the measurements are only in the flight controller.

One flight may be enough, or it may take a few. *Needs more flying* and *Needs more stops* show what is missing.

The page combines up to the last 5 flights on the same tune. After you change a setting that acts on an axis, or
switch profile, it starts again from the next flight.

## What it suggests

- **Wobble 5% of the time or more**: P and D go down by a fifth. This comes first: while the model wobbles, there is
  no advice on the stops.
- **Stops bounce back 12% or more**: P goes up by a fifth. If the gyro was at its limit in half the stops or more,
  *Axis Feel > Gyro authority* goes up by a quarter instead.
- **The gyro takes 10% or more of your stick in turns**: *match the gyro to how fast the model turns*. **Save** sets
  half of what it measured first, and all of it if the next flights still show the gyro taking your stick. If the
  model then feels loose, see [DAMPED stick rate](../flight-modes/base-mode.md#damped-stick-rate).

It stays near your own tune, the last values you set by hand: P and Gyro authority go at most 50% above them, and P
at most 50% below. Past that it says so. Look for the cause in the model then: slop in the linkages, flutter, a weak
servo or a loose mount. The same goes when a P that was lowered for a wobble still lets the stops bounce back.

*Too uneven to judge* is common in 3D flying and on the rudder.

## Applying the changes

**Save** is greyed out unless the model is connected and disarmed, on the profiles it was flown on, and there is a
change to make. It applies the axis on screen only.

It lists the changes and asks you to confirm. It writes nothing if the settings on the flight controller are not the
ones the flights were flown with: fly again on the current settings.

| Message | What happened |
| --- | --- |
| Could not read the settings... | Nothing was changed. |
| The settings on the flight controller are not the ones these flights were flown with... | Nothing was changed. Fly again on the current settings. |
| Disarm first... | Nothing was saved. |
| Writing failed... or The PID or rate profile changed... | Nothing was saved. Restart the flight controller to undo any part already sent. |
| Saving was not confirmed... or reading back did not confirm it... | The changes may already be stored. Restart the flight controller, then check *PIDs* and *Axis Feel*. |

Every change is added to `changes.csv` beside the flight history on the SD card, with the old and the new value, so you
can always set one back by hand.

**Tool** erases the saved flights and the flight controller's measurements, after asking. Use it when they no longer
describe the model, for example after a repair or a new prop.

## Adjustments in flight

- **Leave tune adjustments alone while collecting.** Changing a gain or throw in flight starts the measurements again.
- **A *Mapped* adjustment (a knob or slider) overrides Save**: the setting goes back to what the knob says. Set its
  *Type* to *Off* before you apply advice to that setting.

## On EdgeTX

The EdgeTX scripts have a *Tune Advisor* page with the same rules. It reads the flight controller directly, so check
it after landing, before you unplug the pack. You make the P, D and Gyro authority changes yourself on *PID Gains* and
*Base Mode*. **[Match gyro to stick]** writes the stick match for you. **[Clear data]** starts the measurements again.
It does not know your own values, so stop raising a gain that does not help.

## See also

- [Tune Advisor Internals](../contributing/tech/tune-advisor.md) for the exact measurements, thresholds and formulas.
- [DAMPED](../flight-modes/base-mode.md) for what the gyro does and how Gyro authority works.
