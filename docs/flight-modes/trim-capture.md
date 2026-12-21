# Trim Capture

**Trim Capture** records the radio's own trim offsets in flight and keeps them
on the flight controller until restart. It is not an automatic trim: you still
trim the model with the radio's trim buttons. Trim Capture records those trim
settings and applies the same offset on the flight controller, so RATE keeps
the trim as a fixed surface offset instead of reading it as a command to keep
rotating.

It replaces the old AUTO TRIM mode. Unlike that mode, it does not average stick
or servo output, and it does not change any servo's center, limits or trim
setting. It captures the radio trim you have already dialled in.

If you fly RATE, set up TRIM CAPTURE alongside the RATE switch. Without it,
radio trim is a stick input to the rate loop and keeps commanding a rotation.
The Configurator groups **RATE** and **TRIM CAPTURE** together on the Modes tab
and in the Setup Wizard, and the Ethos wizard lists them one after the other.

## Coming from snapshot 0.0.46 or earlier

Up to snapshot 0.0.46 the flight controller had its own servo trim, stepped
by the radio's trim buttons on a spare channel, with **Trim** turned off in
the radio's aileron, elevator and rudder mixes. Snapshot 0.0.47 (MSP API
22.17) removed that trim. **Change your radio before you fly**, in this
order:

1. Delete the **TRIM** free mix that sent the trim buttons to the spare
   channel.
2. Set every trim to zero. The trim values kept moving while Trim was off in
   the mixes, and your old servo trims were moved into the servo centers
   when the backup was restored.
3. Turn **Trim** back on in the **Ailerons**, **Elevator** and **Rudder**
   mixes.
4. On the bench, check that each trim click moves its surface the right way
   in MANUAL or DAMPED.

Until then the trim buttons do nothing. The full procedure is in
[Upgrading to DAMPED](../getting-started/upgrading-to-damped.md).

## How to capture

1. **Arm and fly in MANUAL or DAMPED.** Trim Capture only captures in those
   two modes, while armed, airborne, receiving a receiver signal and with no
   failsafe active. It does not capture in RATE, ANGLE, Attitude Hold, Trainer,
   PASSTHROUGH or a GPS mode.
2. **Trim with the radio.** Use the transmitter's own trim buttons until the
   model flies straight with the sticks still.
3. **Start the capture.** With the TRIM CAPTURE switch off for at least 0.2 s,
   hold it on. After the switch has been on for 1.0 s the capture starts, so
   hold it on for about 2 seconds in total.
4. **Keep the sticks still.** The roll, pitch and yaw channels must stay
   within 10 µs of each other for 1.0 s. Any movement restarts that 1 second
   window. The capture has to finish within 5 s of the request.
5. **Release the switch once the trim is captured.** The offsets stay in RAM
   until the flight controller restarts. They are not saved to EEPROM and are
   not part of a CLI backup.

A capture is cancelled, with the previous trim left unchanged, if the switch
goes off, the model leaves MANUAL or DAMPED, disarms, loses the receiver link,
enters failsafe, or does not finish within 5 s. A capture is also refused if
any axis is more than 30% of full stick travel away from center.

## What happens after the capture

- The captured offset is subtracted from the stick input the control law sees,
  so radio trim is not treated as a stick command. In RATE it is therefore not
  a command to rotate.
- The offset is added back on the flight controller as a surface offset, so
  the surfaces stay trimmed. The captured trim stays in effect in every mode
  while the flight controller is running, with leveling and hold modes closing
  their loop on top of it.
- In MANUAL and DAMPED the radio's own trim still moves the surfaces as before;
  PASSTHROUGH continues to send the raw radio channels unchanged. Taking the
  capture does not itself change where the surfaces sit in those two modes,
  because the radio trim was already reaching them.
- A later capture replaces the previous one. A restart clears the captured
  offsets and returns to using the radio trims alone.

Trim Capture does not change servo **Center**, **Min/Max** or **Scale**, and
there is no per-servo trim setting. Set the mechanical linkage and servo
travel first; use Trim Capture only for a small, steady in-flight offset.

## Status and callouts

The System Status telemetry reports Trim Capture as idle, capturing or captured
(bits 22-23). The Ethos Lua suite calls out "Trim captured" or "Trim
cancelled"; the callout can be switched on or off under **Settings → Audio →
Events → FC status → Trim capture**.

There is no trim readout in the Configurator. The [Servos](../configurator/tabs/servos.md)
tab has no Trim column; the captured offsets exist only in the flight
controller's RAM and disappear on restart.

!!! note "Trying it on the bench"
    Trim Capture only captures while the aircraft is armed and the flight
    detector considers it airborne, and arming is blocked while the
    Configurator or the CLI is connected over USB. The detector needs a
    sustained roll or pitch stick input with a matching gyro response, so
    with the props off it normally will not enter the airborne state and the
    capture will not run. Use the status telemetry and the "Trim captured" /
    "Trim cancelled" callout to confirm what happened in flight.

Trim Capture fixes a steady, always-there offset -- it isn't the right tool
for a pitch change that only shows up when flaps go down. If the plane
trims out fine clean but balloons (or dips) with flaps out, see
[Mixer → Flap-to-Elevator Compensation](../configurator/tabs/mixer.md#flap-to-elevator-compensation)
instead.
