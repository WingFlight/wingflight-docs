# Radio Callouts and Alerts

The WingFlight Lua suite for Ethos radios reads the flight controller's
status over telemetry. It tells you about important changes in two ways:

- **Spoken callouts**, such as "Backup receiver active" or "GPS not
  responding".
- **An alert along the bottom of the screen**: a system toast on Ethos 26.2
  and later, on any screen; on older Ethos, a banner along the bottom of the
  dashboard that stays up for as long as a problem lasts.

This page explains what each one means and what to do about it.

## What you need

- Telemetry working between the flight controller and the radio, over FrSky
  S.Port, F.Port or FBUS, or over CRSF (ELRS and Crossfire). Telemetry is on in
  new and reset configurations. For CRSF, `crsf_telemetry_mode` must be
  `CUSTOM`, which is the default; native CRSF telemetry doesn't carry the
  status sensors. See [Telemetry](telemetry.md).
- The **System Status** and **System Config** telemetry sensors selected on the
  [Receiver tab](../configurator/tabs/receiver.md#telemetry-sensors). They are
  in the default sensor list, and the suite's **Default** button on the radio
  selects them too.
- Firmware and Lua suite versions that include the status sensors. Older
  firmware does not send them, so none of the alerts on this page appear.

## The alert toast or banner

When the flight controller reports a problem, an alert appears across the
bottom of the screen:

- **Red**: critical. Something is wrong now and needs your attention in the
  air.
- **Amber**: warning. Usually something to fix before you fly.

Only one banner shows at a time, the most important one. If other problems are
active too, the banner ends with a count, for example
**BACKUP RX IN CONTROL (+2)**. When the top problem clears, the next one takes
its place.

How it shows depends on the Ethos version:

- **Ethos 26.2 and later**: a system toast, shown by the suite's background
  task. It appears on any screen, not only the dashboard, and works even if
  the dashboard widget isn't on screen or fails to load. A toast only stays
  up for a few seconds, so:
    - it appears when a problem starts, and again when the top problem or the
      count changes;
    - a red (critical) alert comes back every 30 seconds while it lasts, for
      10 seconds each time;
    - an amber (warning) alert shows once, for 6 seconds, each time it
      starts.

    Touch a toast to close it. The dashboard draws no banner, so the alert
    isn't shown twice.
- **Older Ethos**: a banner across the bottom of the dashboard. It stays up
  while the condition lasts. It isn't a pop-up that times out, and there's
  nothing to dismiss.

A problem must hold for half a second before it is toasted, so a flickering
condition doesn't fill the screen. If the suite's background task isn't
running, the dashboard shows that as a banner on every Ethos version.

## Status alerts

These come from the flight controller's status telemetry. In the table, "When
it starts" and "When it clears" are the callouts.

| Banner | When it starts | When it clears | What it means | What to do |
|---|---|---|---|---|
| **BACKUP RX IN CONTROL** (red) | "Backup receiver active" | "Main receiver restored" | The main receiver has lost its signal and the [backup receiver](../flight-modes/backup-rx-input.md) is now flying the model. See the note below. | Fly back towards you and land. Find out why the main link dropped before the next flight. |
| **FAILSAFE** (red) | (the flight mode callout says "Failsafe") | – | The flight controller is in a failsafe stage. You will rarely see this, because telemetry travels over the main link, so a link loss usually cuts telemetry too. | Follow your failsafe plan. See [Failsafe](../configurator/tabs/failsafe.md). |
| **BATTERY CRITICAL** (red) | (the low voltage callout covers this) | – | Pack voltage is below the critical level set on the [Power tab](../configurator/tabs/power.md), or, if consumption alerts are on, the pack capacity is used up. | Land now. |
| **GYRO OVERFLOW** (red) | "Gyro overflow" | – | The gyro has been driven past its measuring range, usually by violent vibration or a crash. The stabiliser can't trust its readings while this lasts. | Land and check the flight controller's mounting, props and motor balance. |
| **BACKUP RX NO SIGNAL** (amber) | "Backup receiver lost" | "Backup receiver OK" | A configured backup receiver isn't receiving. With two backups, this fires when either is down. If the main link drops now, part or all of the backup is missing. | Check that each backup receiver is powered and bound, and that its transmitter module is on. The Rx Backup diagnostics page shows which one is down. |
| **RTH UNAVAILABLE** or **LOITER UNAVAILABLE** (amber) | (the flight mode callout says "RTH, unavailable" or "GPS Loiter, unavailable") | – | The RTH or Loiter switch is on, but the mode can't fly. It needs the model armed, an accelerometer, a good GPS fix and, for RTH, a recorded home position. Short GPS dropouts (up to 5 s) are ridden through without this callout, so in flight it means the fix has been lost for longer. | Wait for a GPS fix before arming. See [GPS RTH and Loiter](../flight-modes/gps-rth.md). |
| **GPS CAN'T NAVIGATE** (amber) | – | – | A GPS RTH or GPS LOITER switch, or the GPS Rescue failsafe, is set up, but the GPS protocol is NMEA, FBUS or CRSF, or it is a u-blox GPS on a 9600 baud port. Navigation only runs on a u-blox GPS at 19200 baud or faster. This comes from the settings, so it shows on the bench without a fix. | Fit a u-blox GPS and set the protocol to UBLOX on the [GPS tab](../configurator/tabs/gps.md). If it already is, raise the GPS port's baud rate (see [Serial Ports](serial-ports.md)). |
| **GPS NOT RESPONDING** (amber) | "GPS not responding" | – | The GPS was working earlier in this session and has stopped talking to the flight controller. This is a wiring or power fault, not a lost fix. | Check the GPS wiring and power. GPS modes will not work until it comes back. |
| **ACC NOT CALIBRATED** (amber) | – | – | The accelerometer has never been calibrated. Self-levelling, Attitude Hold and GPS modes level to the wrong attitude. | Calibrate the accelerometer on the [Setup tab](../configurator/tabs/setup.md) with the model level. |
| **SETUP ACTIVE** (amber) | (the flight mode callout says "Setup") | – | The model is in the [setup state](../flight-modes/setup-gyro-off.md#the-setup-state): a setup tool is holding it, such as the Configurator's setup wizard or a servo, motor or mixer test override. The outputs aren't under normal control, and flight mode callouts pause until it ends. | Close the setup wizard or turn the override off in the Configurator. Arming is blocked meanwhile. |
| **REBOOT REQUIRED** (amber) | – | – | A setting was changed that only takes effect after a reboot. | Power cycle the flight controller. |
| **BLACKBOX FULL** (amber) | "Blackbox full" | – | The onboard [Blackbox](../configurator/tabs/blackbox.md) log storage is full, so this flight isn't being logged. | Download the logs if you want them, then erase the flash. |

!!! note "When you'll hear the backup receiver callouts"
    Telemetry reaches the radio through the main receiver. With ELRS,
    Crossfire and FrSky, telemetry uses the same radio link as control, so
    when that link drops, the radio usually loses telemetry too. It then can't
    hear "Backup receiver active". Ethos announces the telemetry loss instead,
    and when the link comes back you'll hear "Main receiver restored".

    You'll hear "Backup receiver active" when the main receiver keeps its
    radio link but stops delivering control to the flight controller, for
    example a broken signal wire while S.Port telemetry uses its own wire.

    "Backup receiver lost" and "Backup receiver OK" are the ones to rely on:
    they tell you before takeoff whether the backup can take over.

A problem that is already present when the radio connects shows its alert,
but isn't announced. You'll hear it when it changes after that. Link changes
must hold for a moment before they're announced, so a flickering link doesn't
chatter.

## Other status callouts

These callouts have no banner:

| Callout | What it means |
|---|---|
| "Trim captured" | [Trim Capture](../flight-modes/trim-capture.md) finished a capture in flight. The offsets are kept in RAM until the flight controller restarts, and a new capture replaces them. |
| "Trim saved" | [Trim Capture](../flight-modes/trim-capture.md#saving-the-trim-on-the-ground) finished a capture made disarmed on the ground and saved it in the flight controller's settings. It is used from every power-up until an in-flight capture replaces it. |
| "Trim not captured" | An in-flight trim capture ended without a trim: the switch went off, the flight mode, link, failsafe or a disarm no longer allowed it, the model was still rotating faster than 20 °/s, or the sticks did not stay still within 5 s. The previous trim is unchanged. |
| "Trim not saved" | The same for a capture made disarmed on the ground (a ground save), or one ended by arming. The saved trim is unchanged. |
| "Trim capture unavailable" | The TRIM CAPTURE switch was used where the flight controller does not allow a capture: armed but not yet flying, in another mode than MANUAL or DAMPED, without a receiver link, in failsafe, in reverse or a hang with [bidirectional (4D) throttle](../flight-modes/reverse-flight.md), or disarmed with the Configurator or the CLI connected. Also said when the trimmed position is more than 30 % of stick travel from centre: that refusal keeps the previous trim. Nothing changed. |
| "Control limit" | The stabiliser asked for full control surface travel: it has run out of authority. Off by default, because it can be chatty on 3D models. If you hear it often in flight, increase the [throws](../configurator/tabs/rates.md#throws) or reduce the gains. |

## Flight mode and other callouts

These existed before the status alerts, and work the same way.

| Callout | When |
|---|---|
| "Armed" / "Disarmed" | The model is armed or disarmed. |
| Flight mode name ("Angle", "Att Hold", "RTH", "GPS Loiter", "GPS Rescue", "Failsafe", "Manual", "Passthrough", "Damped", …) | The active flight mode changes. "Unavailable" follows the name when a GPS mode is switched on but can't engage. |
| "Setup" | A setup tool starts holding the model (the [setup state](../flight-modes/setup-gyro-off.md#the-setup-state)). Flight mode callouts pause until it ends, and then only a mode that changed meanwhile is announced. |
| "GPS Fix" / "GPS Fix Lost" | The GPS gains or loses its position fix. Useful on the bench while you wait to arm. |
| "Profile" + number, "Rates" + number, "Thrust Vector" + number | The PID, rate or thrust vector profile changes. |
| "Battery" + capacity and cell count | The battery profile changes. |
| "Low Voltage" | Pack voltage is below the warning level, repeated at the set interval. |
| "Fuel" + percentage, "Low Fuel" | SmartFuel crosses a callout step, or reaches empty. |
| "ESC Temperature Warning", "BEC Voltage Warning", "RX Batt Voltage Warning" | Past the thresholds set on the radio. Each is off by default. |

## Turning callouts on and off

On the radio, open the WingFlight suite and go to
**Settings → Audio → Events**:

- **State callouts**: armed, flight mode, GPS fix and profile changes.
- **FC status**: the status alerts above.

| FC status switch | Covers | Default |
|---|---|---|
| Backup receiver | Backup receiver active / main restored, backup lost / OK | On |
| Gyro overflow | Gyro overflow | On |
| GPS not responding | GPS not responding | On |
| Blackbox full | Blackbox full | On |
| Trim capture | Trim captured / saved / not captured / not saved / capture unavailable | On |
| Control limit | Control limit | Off |

The switches only control the callouts. The alert toasts and banners always
show.
