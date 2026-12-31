# Trim Capture

Trim Capture tells the flight controller where your trimmed stick centre is,
so ANGLE, ATT HOLD and the GPS modes don't read your radio trim as a stick
command.

You still trim the model the normal way, with the radio's trim buttons, in
MANUAL or DAMPED. Then, in flight, you flick the TRIM CAPTURE switch with your
hands off the sticks. From then on the stabilised modes fly with that trim, and
the surfaces keep it in every mode.

An in-flight capture lasts until the flight controller restarts. To keep the
trim for the next battery, flick the same switch again after landing, disarmed:
the flight controller saves the trim and uses it from then on.

## Why the stabilised modes need it

In MANUAL and DAMPED the stick moves the surfaces, so a trim click simply moves
the surface a little. That is all a trim needs to do.

In ANGLE and ATT HOLD, and in the GPS modes that level with them, the stick asks
for a **target attitude** or a **turn**. A trim click looks like a small stick
input that never goes away, so the controller slowly drifts off the attitude
you asked for, or stops holding it at all (see
[ATT HOLD and radio trim](atthold.md#radio-trim-can-stop-an-axis-from-holding)).

Trim Capture removes that. Once the trim is captured, the stabilised modes see
the trimmed stick as centred, and the surfaces keep the trim in every mode.

If you only ever fly MANUAL and DAMPED, you don't need Trim Capture.

## Before your first flight

1. On the [Modes](../configurator/tabs/auxiliary.md) tab, or in the Setup
   Wizard, put **TRIM CAPTURE** on a switch of its own. Any switch works, but
   a spring-loaded (momentary) switch is best: you hold it for a couple of
   seconds and it can't be left on by mistake. A switch left on does no harm,
   but it does nothing more until you turn it off and on again.
2. Make sure **Trim** is turned on in your radio's aileron, elevator and rudder
   mixes, so the trim buttons move the surfaces. Check on the bench in MANUAL
   or DAMPED that each trim click moves its surface the right way.

## Capturing the trim in flight

1. **Fly in MANUAL or DAMPED.** The capture does nothing in ANGLE, ATT HOLD,
   Trainer, PASSTHROUGH or a GPS mode, or armed on the ground before take-off:
   the radio says **"Trim capture unavailable"** instead. (Disarmed, the switch
   saves the trim instead; see below.)
2. **Trim the model with the radio** until it flies straight and level on its
   own.
3. **Let go of the sticks.** Anything you hold on a stick is captured as trim,
   and a model that is still rotating ends the capture: keep it steady for the
   second the capture takes.
4. **Turn the TRIM CAPTURE switch on and hold it**, sticks still, until the
   radio says **"Trim captured"**. That takes at least 2 seconds: one second
   for the switch to count, then one second of still sticks. If the sticks
   move, the second starts again; after about 6 seconds the capture gives up.
5. **Turn the switch off.** Letting go before the capture has finished
   cancels it.

That's it.

**No callouts?** "Trim captured" and the other callouts come from the Ethos
Lua suite. Without them, hold the switch on for about 3 seconds with the sticks
still, then let go. To check the result, open **Flight Tuning → Trim Capture**
in the Ethos suite, or fly in ANGLE or ATT HOLD with the sticks centred: the
model should hold without slowly drifting the way it was trimmed. In MANUAL and
DAMPED the surfaces are where the radio trim puts them either way.

## Saving the trim on the ground

An in-flight capture is forgotten when the flight controller restarts, for
example with a new battery. Saving it on the ground keeps it. The switch only
saves while the model is **disarmed**; armed, it captures in flight instead (or
is refused on the ground before take-off).

1. **Land and disarm.** Leave the radio trims where they are.
2. **Let go of the sticks.** Keep the model still for the second the save takes.
3. **Turn the TRIM CAPTURE switch on and hold it** until the radio says
   **"Trim saved"**, about 2 seconds, as in flight.
4. **Turn the switch off.**

The saved trim is used from every power-up on, in every mode. You don't need to
have captured in flight first: the save reads the radio trims as they are now.
An in-flight capture still replaces it until the next restart; save again after
landing if you want to keep the new one.

The save also needs:

- **The receiver link up and no failsafe.** The flight controller reads the
  trim from the live stick channels.
- **The Configurator and the CLI disconnected.** While either is connected the
  switch does nothing and the radio says "Trim capture unavailable". Both keep
  their own copy of the settings, so a later **Save** in the Configurator could
  put the old trim back; blocking the switch also keeps a switch test on the
  bench from writing the settings. At the field nothing is plugged in, so this
  doesn't get in the way. The Ethos Lua suite on the radio is not a
  Configurator connection and doesn't block the save.

**From the radio, without the switch:** in the Ethos Lua suite, open
**Flight Tuning → Trim Capture**. The page shows the saved trim and which trim is
in use. Its Tool button offers **Save**, the same ground save as the switch (still
disarmed, sticks still for a second), and **Clear**. This one works with the
Configurator connected, because the request comes from the connection itself.

**To remove the saved trim**, centre the radio trims and save again, use **Clear** on the
Lua suite's Trim Capture page, or set
`trim_capture_roll`, `trim_capture_pitch` and `trim_capture_yaw` to 0 in the
CLI.

## Things to know

- **Save it on the ground to keep it.** An in-flight capture is kept only
  until the flight controller restarts (a new battery, for example); after
  that the last trim saved on the ground applies, or none. Saving after
  landing (above) keeps it. A saved trim is part of a CLI `diff` backup.
- **Capture or save again after re-trimming.** If you add trim clicks after a
  capture, the stabilised modes read the new clicks as a small stick command.
  Fly MANUAL or DAMPED, trim, and capture again, then save after landing. A new
  capture replaces the old one; it does not add to it.
- **The saved trim belongs to the radio trims it was saved with.** If you fly
  the model from another radio or model memory with different trims, save
  again (or remove the saved trim).
- **Leave the radio trims where they are.** The radio trim still trims the
  surfaces; the capture only tells the flight controller where that trimmed
  centre is. Centring the radio trims afterwards puts the model out of trim in
  MANUAL and DAMPED, and the stabilised modes read the change as a stick input
  the other way.
- **Nothing moves when you capture.** The surfaces stay where your trim already
  had them. The capture only changes what the stabilised modes consider
  "centred".
- **It is for small, steady trims.** A capture is refused if the trimmed
  position is more than 30 % of the stick travel away from centre, or if the
  model is still rotating (more than 20 °/s on any gyro axis) while the sticks
  are held still. Set up the linkages and servo centres first; Trim Capture
  does not change servo Center, Min/Max or Scale.
- **Flaps are a different problem.** If the model only balloons or dips when
  the flaps go down, see
  [Mixer → Flap-to-Elevator Compensation](../configurator/tabs/mixer.md#flap-to-elevator-compensation).

## If it didn't work

| What you heard | What it means |
| --- | --- |
| "Trim captured" | Done. |
| "Trim saved" | Done, on the ground: the trim is kept for every flight from now on. |
| "Trim not captured" | An in-flight capture started but ended without a trim. The switch went off too early, you changed mode, the receiver link was lost or you disarmed, the model was still rotating, or the sticks did not stay still within 5 s. The previous trim is kept. Let go of the sticks and try again. |
| "Trim not saved" | The same on the ground: a ground save started but ended without a trim, or you armed during it. The saved trim is unchanged. |
| "Trim capture unavailable" | The flight controller refused the request because a capture isn't allowed right now, or because the trimmed position was more than 30 % of the stick travel from centre. In flight: check that you are in MANUAL or DAMPED, with a receiver link and no failsafe, and with [bidirectional (4D) throttle](reverse-flight.md) that you are flying forward. Armed on the ground before take-off, a capture isn't allowed; disarm to save instead. Disarmed: disconnect the Configurator or the CLI, or centre the radio trims. Nothing changed, and a refused over-limit capture keeps the previous trim. |
| Nothing (with the callouts on) | The switch didn't count as a request. Check that it was off for a moment before you turned it on, and that you held it on for at least a second. Firmware and Lua suite versions from before "Trim capture unavailable" also say nothing when they ignore the switch. |

The callouts come from the Ethos Lua suite, in the same words as AegisV2. They
can be turned on or off under
**Settings → Audio → Events → FC status → Trim capture**. When you save from the
Lua suite's Trim Capture page, the page also shows the flight controller's
reason under "Trim not saved" or "Trim capture unavailable", for example
"Sticks did not stay still.", "Model was still moving." or "Sticks too far from
centre. Check the trims."

## The details

For anyone who wants the exact rules:

- **Starting a capture.** With the receiver link up, the switch must be off for
  at least 0.2 s, then on for 1.0 s. One switch press starts one capture at
  most. A switch left on at power-up does nothing until it has been off.
- **When it captures.** In flight: only while armed, flying (the flight
  controller has seen a stick input with a matching rotation since arming),
  with a receiver signal, no failsafe, and in MANUAL or DAMPED. With
  [bidirectional (4D) throttle](reverse-flight.md), only while flying
  forward. On the ground
  (a save): disarmed, with a receiver signal, no failsafe, and no Configurator
  or CLI session, in any mode. Armed but not yet flying, the switch is
  refused.
- **The measurement.** The roll, pitch and yaw channels must each stay within
  10 µs of where they were for 1.0 s; a bigger movement starts that second
  again. The gyro must stay below 20 °/s on every axis; a model that keeps
  rotating ends the capture with reason "moving" (13). The average of each
  channel over that second, measured from the stick centre (**Stick Center** on
  the [Receiver](../configurator/tabs/receiver.md) tab), becomes the captured
  trim. It has to finish within 5 s of the capture starting (so within about
  6 s of the switch turning on), and the switch has to stay on until it does.
- **The limit.** If any axis is more than 30 % of full stick travel from
  centre, the capture is refused (state "refused" with reason "too far"): the
  previous trim is kept and nothing is written to the settings.
- **What it changes.** The captured offset is taken off the stick the stabilised
  control law sees, and put back on the surfaces as a fixed offset. In MANUAL
  and DAMPED the surfaces end up where the radio trim already put them.
  PASSTHROUGH still sends the raw radio channels.
- **Where it is kept.** An in-flight capture: in the flight controller's
  memory only, until a restart. A ground save: in the settings, as
  `trim_capture_roll`, `trim_capture_pitch` and `trim_capture_yaw` (µs from
  Stick Center, -250 to 250), used whenever no in-flight capture has replaced
  it. The saved trim resets to none when updating from firmware before Trim
  Capture was restored, because the parameter group version changed. There is
  no trim readout in the Configurator and no trim column on the
  [Servos](../configurator/tabs/servos.md) tab.
- **Status.** The System Status telemetry reports idle, capturing, captured
  or refused (bits 22-23). "Captured" is shown for 3 s after a successful
  capture, and "refused" for 3 s after a switch request the flight controller
  refused. Bit 29 is set with "captured" when the capture was a ground save,
  and bit 30 is set with "refused" when the captured trim was over the 30 %
  limit.

!!! note "Trying it on the bench"
    Take the propeller off. Arming is blocked while the Configurator or the CLI
    is connected over USB. Once armed, the flight controller only counts the
    model as flying after it sees at least 10 % roll or pitch stick together
    with the model rotating the same way faster than 15°/s for a quarter of a
    second: hold some right roll stick and roll the model right by hand. It
    stays "flying" until you disarm.

## Coming from snapshot 0.0.46 or earlier

Up to snapshot 0.0.46 the flight controller had its own servo trim, stepped by
the radio's trim buttons on a spare channel, with **Trim** turned off in the
radio's aileron, elevator and rudder mixes. Snapshot 0.0.47 (MSP API 22.17)
removed that trim, and Trim Capture replaces the old AUTO TRIM mode.
**Change your radio before you fly**, in this order:

1. Delete the **TRIM** free mix that sent the trim buttons to the spare
   channel.
2. Set every trim to zero. The trim values kept moving while Trim was off in
   the mixes, and your old servo trims were moved into the servo centres
   when the backup was restored.
3. Turn **Trim** back on in the **Ailerons**, **Elevator** and **Rudder**
   mixes.
4. On the bench, check that each trim click moves its surface the right way
   in MANUAL or DAMPED.

Until then the trim buttons do nothing. The full procedure is in
[Upgrading to DAMPED](../getting-started/upgrading-to-damped.md).
