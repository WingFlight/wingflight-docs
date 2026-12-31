# CLI Command Reference

The CLI provides direct, text-based access to the flight controller,
available from the [CLI tab](../configurator/tabs/cli.md) in the
Configurator, or over any serial terminal at the configured baud rate.

## Common commands

| Command | Description |
|---|---|
| `help` | List available commands |
| `status` | Show system status |
| `version` | Show firmware version info |
| `dump` | Print the full configuration (including defaults) |
| `dump all` | Print the full configuration for all profiles |
| `diff` | Print only settings that differ from defaults |
| `diff all` | Print changed settings across all profiles |
| `save` | Save changes and reboot |
| `exit` | Exit the CLI (without saving) |
| `defaults` | Reset to firmware defaults |

## Backup and restore

`diff all` is the preferred backup format for day-to-day use -- compact, and
easy to review. Paste the saved output back into the CLI and run `save` to
restore it. See [Backup & Restore](../getting-started/backup-and-restore.md)
for the full workflow.

## Serial port diagnostics

`serialdebug` helps when a device on a serial port (GPS, receiver,
telemetry, ESC sensor) isn't working. It shows how each port is set up,
what the function on a port reports, and the raw data a port receives.

| Command | Description |
|---|---|
| `serialdebug` | Show every port |
| `serialdebug <port>` | One port in detail, with what its function reports |
| `serialdebug monitor <port> [<baud>] [<seconds>] [inverted]` | Print what a port receives |
| `serialdebug scan <port> [inverted]` | Try common baud rates and look for known protocols |

`<port>` is the port number used by the `serial` command (UART1 is 0,
UART7 is 6, UART10 is 9) or its name, such as `UART7`. `serialdebug` with
no arguments lists the numbers, and `serialdebug help` prints the usage.

### All ports

```
# serialdebug
port     id  rx   tx   functions         open  baud
VCP      20  -    -    MSP               yes
UART1     0  -    -    -                 no pins
...
UART3     2  D09  D08  RX_SERIAL         yes   460800 (irq rx)
UART7     6  E07  E08  GPS               yes   57600
UART10    9  E02  E03  -                 no
...
```

- **rx / tx**: the pins assigned with `resource SERIAL_RX` / `SERIAL_TX`.
- **open**: whether the port is running. `NO` (in capitals) means it has a
  function but did not open. `no pins` means no pins are assigned, so the
  port can't be used. `PIN CONFLICT` means one of its pins is also used by
  something else, such as a servo or LED; see `resource show`.
- **(irq rx)**: the port's owner reads incoming bytes as they arrive (for
  example a serial receiver); `monitor` still works on it.

Lines starting with `#` point out setup problems: a port whose function did
not open, a pin conflict, or a `gps_provider` with no matching port (for
example `UBLOX` with no port set to GPS, so GPS is off).

### One port

`serialdebug 6` shows UART7 in detail: its pins and functions, the baud
rates configured for each function type, and if it is open, the live baud
rate, direction, inversion, half duplex and how many bytes are waiting to
be read. Then each function on the port that can report its state adds a
block. GPS reports:

```
GPS: provider UBLOX, active yes
GPS: state RECEIVING_DATA, last valid message 85ms ago, at 57600 baud
GPS: bytes 91230, packets 1520, errors 0, timeouts 0, sats 11, fix yes
```

- **active**: whether GPS was started at the last boot. GPS starts only
  when `gps_provider` matches a port (see the
  [GPS tab](../configurator/tabs/gps.md)). `setup changed: save and reboot`
  means the port or provider changed since the last boot.
- **state**: `INITIALIZING` or `LOST_COMMUNICATION` means no valid messages
  are arriving. `RECEIVING_DATA` means the module is talking.
- **bytes / packets / errors / timeouts**: everything received, valid
  messages, bad messages (wrong checksum, usually noise or a wrong baud
  rate) and times the module went silent.

The hints tell the cases apart: no bytes at all points at wiring or power,
bytes without packets at the baud rate or protocol, and GPS set on more
than one port means only the first one is used.

### Watching a port

`serialdebug monitor 6` prints what UART7 receives for 5 seconds. Readable
text is shown as is, other bytes as `<hex>`. A working NMEA GPS shows lines
like `$GNGGA,...`, a u-blox in binary mode shows `<B5>b...`, a CRSF
receiver shows `<C8><18><16>...`. If nothing arrives, check that the
device's TX goes to the flight controller's RX pin, and check power and
ground.

The baud rate defaults to the port's current rate (or its GPS baud rate if
the port is closed). Give one to try another, for example
`serialdebug monitor 6 9600 10` listens at 9600 baud for 10 seconds (up to
60). Add `inverted` for a signal that is inverted, such as S.Bus; a port
that is already open keeps its own setting.

### Finding the baud rate and protocol

`serialdebug scan 6` listens for 1.5 seconds at each of 9600, 19200,
38400, 57600, 100000, 115200, 230400, 400000, 416666, 420000 and 460800
baud, and counts the NMEA, UBX, CRSF and FBUS frames it recognises at each:

```
   9600:   960 bytes, 100% text, 16 NMEA
  19200:   480 bytes,  41% text
...
# looks like NMEA at 9600 baud
```

Set the port's baud rate (or for GPS, turn on `gps_auto_baud`) to match.
S.Bus is not recognised; use `monitor` with `inverted` for it.

!!! note
    While `monitor` or `scan` runs the flight controller does nothing
    else, so only use them on the bench. Press any key to stop early. A
    port already in use (such as the GPS port) is borrowed and set back
    afterwards.

## Settings added in recent snapshots

These settings are per-profile (set them after selecting the profile you
want to change):

| Setting | Range | Default | Description |
|---|---|---|---|
| `angle_level_damping` | 0-100 | 25 | [Angle mode](../configurator/tabs/profiles.md#flight-mode-settings) damping: percent of measured roll/pitch rate taken off the leveling command; 0 = off |
| `atthold_gain` | 0-250 | 40 | [Attitude Hold](../flight-modes/atthold.md) correction strength |
| `atthold_deadband` | 0-100 | 5 | Per-axis stick percent below which that axis is held |
| `atthold_max_rate` | 0-1800 | 300 | Correction rate clamp, deg/s |
| `fw_spa_gain` | 25-200 | 100 | [GPS speed attenuation](../configurator/tabs/profiles.md#speed-gps-speed-attenuation) baseline, percent |
| `fw_spa_curve` | 0-8 | 0 | Gain curve evaluated on GPS speed; 0 = GPS speed attenuation off |
| `fw_spa_speed_max` | 10-600 | 150 | GPS speed at the curve's right edge, km/h |
| `snap_relax_strength` | 0-100 | 100 | [Snap Relax](../flight-modes/snap-relax.md): percent of opposing roll/pitch/yaw feedback removed during a pop top, pinwheel or snap; 0 = off |
| `snap_relax_threshold` | 20-100 | 60 | Stick percent that roll, pitch and yaw must all reach |
| `snap_relax_window` | 0-1000 | 400 | All three sticks must pass the threshold within this many ms of each other |
| `snap_relax_hold` | 0-1000 | 350 | Fade-out back to full feedback, ms |
| `prop_hang_strength` | 0-100 | 100 | [Prop-Hang Relax](../flight-modes/prop-hang-relax.md): percent of the roll I-term held back in a prop hang; 0 = off |
| `prop_hang_angle` | 5-45 | 20 | Degrees from straight up that still count as a hang |
| `prop_hang_fade` | 0-2000 | 500 | Fade-out back to full roll I-term after the hang, ms |

The `autohover_*` settings were removed with the AUTO HOVER mode in MSP API
22.11. Restoring a diff from older firmware reports them as unknown settings;
those lines can be ignored.

The `fw_spa_*` settings need firmware with MSP API 22.10 or later, and are
not present on targets built without GPS.

Stick deadbands are global (not per-profile). `roll_deadband` and
`pitch_deadband` replace the old shared `deadband` setting, which a diff
from older firmware will now reject as an invalid name:

| Setting | Range | Default | Description |
|---|---|---|---|
| `roll_deadband` | 0-100 | 5 | Roll stick deadband around center, µs |
| `pitch_deadband` | 0-100 | 5 | Pitch stick deadband around center, µs |
| `yaw_deadband` | 0-100 | 5 | Yaw stick deadband around center, µs |

### Altitude estimation

Altitude and vario (used by telemetry, Blackbox and GPS RTH/Loiter altitude
hold) come from the accelerometer fused with a measured altitude. The
measurement is the barometer, or GPS altitude on boards without one. The
accelerometer gives a vario that responds straight away; the measurement
keeps the altitude from drifting and corrects the accelerometer's own error
over a few seconds. If the measurement drops out, the estimate carries on
from the accelerometer for 5 seconds, then reports no altitude. Without an
accelerometer, altitude is the filtered measurement on its own.

| Setting | Range | Default | Description |
|---|---|---|---|
| `position_fusion_baro_tc` | 5-100 | 20 | How long the accelerometer is trusted over the barometer, in 0.1 s. Higher is smoother but slower to correct |
| `position_fusion_gps_tc` | 5-200 | 40 | The same over GPS altitude, in 0.1 s. GPS altitude is noisier than a barometer, so the default is longer |
| `position_gps_min_sats` | 0-50 | 6 | Satellites needed before GPS altitude is used. The default was 12, which left most boards without a barometer with no altitude at all; saved configs keep their value, so set it to 6 on those |

A board without a barometer gets its altitude from GPS with the default
`position_alt_source`. Before this, it had none unless the source was set to
GPS only.

### DAMPED base mode (MSP API 22.17)

The DAMPED base mode adds per-rate-profile throws and per-PID-profile axis
settings. See [DAMPED](../flight-modes/base-mode.md).

These are per rate profile (set them after selecting the rate profile; each is
an array of roll, pitch and yaw values):

| Setting | Range | Default | Description |
|---|---|---|---|
| `throw` | 10-100 | 41,33,30 | Full-stick travel in DAMPED and MANUAL, percent of the PASSTHROUGH throw, shaped by the shared axis expo |

The throws use the shared per-axis expo (`roll_expo`, `pitch_expo`, `yaw_expo`, in the rate profile). The separate `throw_expo` setting and the `roll_srate`, `pitch_srate` and `yaw_srate` Shape settings were removed in the rate simplification (MSP API 22.17).

#### ANGLE turn rate

Also per rate profile, one setting per axis:

| Setting | Range | Default | Description |
|---|---|---|---|
| `roll_rc_rate`, `pitch_rc_rate`, `yaw_rc_rate` | 1-200 | 50, 40, 30 | Full-stick rotation rate, percent; 100 is 500 °/s |

It caps how fast ANGLE, and the modes that level with it, turn the model on
roll and pitch, and scales the stick for a
[thrust vector](../configurator/tabs/thrust-vector.md) gimbal. It does not
change the surface travel in DAMPED or MANUAL. The defaults are fine for nearly
every model, so the Configurator and the radio scripts do not show it.

#### Axis settings

These are per PID profile (arrays of roll, pitch and yaw values):

| Setting | Range | Default | Description |
|---|---|---|---|
| `gyro_authority` | 5-100 | 40,40,40 | Cap on the P and D terms in DAMPED, percent of full surface travel; 100 leaves them uncapped |
| `damped_stick_rate` | 0-2000 | 0,0,0 | How fast the model turns at full stick in DAMPED, °/s; steady rotation with the stick up to this rate is not damped. 0 is off. Firmware newer than 0.0.47. See [DAMPED stick rate](../flight-modes/base-mode.md#damped-stick-rate) |
| `iterm_stick_limit` | 0-100 | 0,0,0 | Stick deflection beyond which I stops building, fading out from half the limit; 0 is off. DAMPED has no I, so it only matters while ATT HOLD holds or TRAINER limits the axis |

[DAMPED lock](../flight-modes/base-mode.md#damped-lock) settings, per PID
profile (single values):

| Setting | Range | Default | Description |
|---|---|---|---|
| `damped_lock` | 0-100 | 0 | Lock strength; 0 is off (plain DAMPED). 100 gives 0.0028 of surface travel per degree, easing into 2.1 % travel (firmware 0.0.47: 0.04 and 30 %) |
| `damped_lock_leak_time` | 5-250 | 30 | Time constant over which the held attitude lets go, 0.1 s (30 = 3 s) |
| `damped_lock_deadband` | 0-100 | 5 | Stick percent inside which the lock has full strength |
| `damped_lock_relax_time` | 1-250 | 20 | Time constant for releasing existing error at full stick, 10 ms (20 = 0.2 s) |

`roll_rate_mode`, `pitch_rate_mode`, `yaw_rate_mode` and `rate_default` were
removed with RATE mode and now give an error. The Configurator strips them from
an older backup when it restores it.

[Trim Capture](../flight-modes/trim-capture.md) is current again. Its saved
trim is per board, not per profile, in µs from the stick centre (clamped to the
range below); zero is no trim:

| Setting | Range | Default | Description |
|---|---|---|---|
| `trim_capture_roll`, `trim_capture_pitch`, `trim_capture_yaw` | -250..250 | 0,0,0 | Saved Trim Capture offset in µs from the stick centre. Written by a ground save (switch or Ethos page); a trim saved by older firmware resets |

The F gains (`roll_f_gain`, `pitch_f_gain`, `yaw_f_gain`) are now 0-200 and
read as the feed-forward match in percent; saved values above 200 are clamped
on load. **TRADITIONAL** (box 65) is retired and **RATE** (box 66) is removed;
**TRIM CAPTURE** (box 60) is current. Leftover switch assignments, and
conditions linked to TRADITIONAL or RATE, are cleared when the configuration
loads, and an `aux` line that names one of those modes or is linked to one
clears its slot and reports `UNKNOWN MODE`. A backup made before MSP API 22.17
does not contain these settings; they take their defaults.

### Bidirectional (4D) throttle

Global settings (not per profile) for
[bidirectional (4D) throttle](../flight-modes/reverse-flight.md). With the
default `throttle_mode = NORMAL` the others have no effect, except
`esc_neutral`.

| Setting | Range | Default | Description |
|---|---|---|---|
| `throttle_mode` | `NORMAL`, `BIDIRECTIONAL` | `NORMAL` | `BIDIRECTIONAL`: zero thrust at mid stick, forward above, reverse below |
| `throttle_deadband` | 0-200 | 40 | Motor stopped this far either side of mid stick, µs |
| `throttle_reverse_hysteresis` | 0-200 | 50 | How far past the deadband the stick must go to change direction, percent of the deadband |
| `throttle_reverse_limit` | 10-100 | 100 | Largest reverse thrust, percent |
| `reverse_motor_time` | 10-1000 | 80 | Time the ESC, motor and prop take to reverse, ms |
| `reverse_time_constant` | 50-5000 | 400 | Time the model's speed takes to follow the thrust, ms |
| `reverse_fade` | 1-50 | 15 | Thrust or speed over which a gyro correction fades in, percent |
| `reverse_motor_dwell` | 0-250 | 0 | Rest at zero before the motor may reverse, ms |
| `reverse_roll_gyro`, `reverse_pitch_gyro`, `reverse_yaw_gyro` | `MOTION`, `THRUST`, `NONE` | `MOTION` | What that axis' gyro reverses with |
| `reverse_roll_stick`, `reverse_pitch_stick`, `reverse_yaw_stick` | `OFF`, `ON` | `OFF` | `ON`: the stick reverses with that axis' gyro |
| `reverse_vario_crossover` | 0-200 | 30 | Nose-first sink rate where the surfaces reverse in a vertical line, 0.1 m/s; 0 is off |
| `reverse_vario_fade` | 1-100 | 15 | Fade either side of the crossover, 0.1 m/s |
| `esc_neutral` | 0-2000 | 0 | Zero-thrust pulse of a bidirectional PWM or OneShot ESC, µs; 0 is the middle of `min_throttle` to `max_throttle`. Used in any throttle mode |

## Debug modes

`debug_mode` modes that no longer record anything are named `UNUSED_<n>`,
where `<n>` is the mode's number. The numbers are unchanged, so older logs
still decode, but a diff from older firmware that sets one of the old names
is rejected as an invalid value. Set `debug_mode = NONE` instead.

| Number | Old name |
|---|---|
| 8 | `RC_SETPOINT` |
| 25-27 | `RANGEFINDER`, `RANGEFINDER_QUALITY`, `LIDAR_TF` |
| 29 | `GOVERNOR` |
| 30 | `SDIO` |
| 33 | `SMARTAUDIO` |
| 46 | `TTA` |
| 56-57 | `FEEDFORWARD_LIMIT`, `FEEDFORWARD` |
| 61-62 | `D_LPF`, `VTX_TRAMP` |
| 69-77 | `PITCH_PRECOMP`, `YAW_PRECOMP`, `RESCUE`, `RESCUE_ALTHOLD`, `CROSS_COUPLING`, `ERROR_DECAY`, `HS_OFFSET`, `HS_BLEED`, `GOV_MOTOR` |
| 79 | `AUTOHOVER` (removed with the mode in API 22.11) |

For Wingflight's own diagnostics use `ATTHOLD`, `TVHOLD`, `DAMPED_LOCK`,
`AIRBORNE`, `ALTITUDE`, `GAIN_ATTEN`, `SNAP_RELAX`, `PROP_HANG` or `REVERSE_FLIGHT`
([fields](../flight-modes/reverse-flight.md#logs)). The first three log one axis at a
time, picked with `debug_axis`. With MSP API 22.17, `ITERM_RELAX` field 7 is
P's share of the setpoint in use (x1000), and `SETPOINT` field 6 is the throw
setpoint.

`GAIN_ATTEN` shows the throttle (TPA) and GPS speed (SPA) gain attenuation
that scales P, D, F and B (their product is floored at 25%):

| Field | Value |
|---|---|
| 0 | Throttle attenuation, x1000 (1000 = 100%) |
| 1 | GPS speed attenuation, x1000 |
| 2 | Filtered GPS speed used by the curve, 0.1 km/h |
| 3 | Raw GPS speed, cm/s |
| 4 | GPS fix (1 = fix) |

`SNAP_RELAX` shows [Snap Relax](../flight-modes/snap-relax.md) detection:

| Field | Value |
|---|---|
| 0 | Relax amount, x1000 (1000 = 100%) |
| 1 | Snap active (1 = all three sticks past the threshold) |
| 2 | Time between the first and last stick crossing the threshold, ms |
| 3-5 | Roll, pitch and yaw stick deflection, x1000 |

`PROP_HANG` shows [Prop-Hang Relax](../flight-modes/prop-hang-relax.md) detection:

| Field | Value |
|---|---|
| 0 | Roll I-term relax, x1000 (1000 = 100%) |
| 1 | Nose-up component, x1000 (1000 = pointing straight up) |
| 2 | Smoothed vertical speed, cm/s |
| 3 | Time the hang conditions have held, ms (detected at 500) |
| 4 | Altitude estimate available (1 = yes) |
| 5 | Plain rate flight (1 = no leveling or hold mode active) |
| 6 | Yaw I-term relax during a fast torque roll, x1000 |

`DAMPED_LOCK` shows the [DAMPED lock](../flight-modes/base-mode.md#damped-lock)
for the `debug_axis` axis:

| Field | Value |
|---|---|
| 0 | Lock surface correction, x1000 (1000 = full travel) |
| 1 | Attitude error, degrees x10 |
| 2 | Lock authority (stick fade times the DAMPED share of the axis), x1000 |
| 3 | Let-go rate of the held attitude, 1/s x100 |
| 4 | Flags: 1 error clamped, 2 mixer saturated, 4 on the ground |
| 5 | Lock strength after ground scaling, percent |

Enable `blackbox_log_lock` for all three axes (field mask bit 22, default off).
`lockU`, `lockErr`, `lockAuth` and `lockK` use the units of rows 0 through 3.
`lockStr` is the ground-scaled fraction times 1000. In `lockFlags`, bit 0
means clamped, bits 1 through 3 mean roll, pitch and yaw saturation, bit 4
means on the ground and bit 5 means holding.

`ALTITUDE` shows the [altitude estimate](#altitude-estimation) next to its
sources, to check the fusion against the raw readings:

| Field | Value |
|---|---|
| 0 | Altitude, cm (what telemetry and navigation use) |
| 1 | Vario, cm/s |
| 2 | Measured altitude before fusion, cm |
| 3 | Measured vario (derivative of the measured altitude), cm/s |
| 4 | Barometer altitude, cm |
| 5 | GPS altitude, cm |
| 6 | Vertical acceleration, gravity removed, cm/s² |
| 7 | Learned accelerometer error, cm/s² |

## Bus servo output

| Setting | Values | Default | Description |
|---|---|---|---|
| `fbus_master_channels` | `8`, `12`, `16`, `24` | `24` | Channels F.Bus output sends. 8 uses the 8-channel frame, 12 and 16 the 16-channel frame, 24 the 24-channel frame |
| `fbus_master_baud_fast` | `OFF`, `ON` | `ON` | F.Bus output speed. ON runs at 460800 baud, OFF at 115200 for receivers set to F.Port2 speed; at 115200 the frame rate is capped at 150 Hz. CLI only |
| `sbus_out_channels` | `8`, `12`, `16` | `16` | Channels SBUS output sends, always in the 16-channel frame |

Channels past the count are sent at center. Also on the Servos tab; see
[Servos → Bus output channel count](../configurator/tabs/servos.md#bus-output-channel-count).

## Servos

There are 24 servos. Servo N is sent on PWM output N, where the board has
one, and on bus channel N. The `servo` command lists the servos in use and
sets one:

```
servo <index> <mid> <min> <max> <rneg> <rpos> <speed> <flags>
```

| Argument | Range | Default | Meaning |
|---|---|---|---|
| `<index>` | 1 to 24 | | The servo |
| `<mid>` | 1000 to 2000 | 1500 | Center, µs |
| `<min>` | -1000 to 0 | -600 | Lower travel limit, µs from center |
| `<max>` | 0 to 1000 | 600 | Upper travel limit, µs from center |
| `<rneg>`, `<rpos>` | 50 to 1000 | 500 | Scale on the negative and positive side, µs |
| `<speed>` | | 0 | Speed limit, ms per 60°; 0 is no limit |
| `<flags>` | | 0 | Bit 0 reverse, bit 1 geometry correction |

The signal sent to a servo stays within 880-2159 µs. `servo status`,
`servo override` and `servo name` use the same index.

`servo name` lists the servos that have a name, `servo name <index> <name>`
sets one and `servo name <index>` clears it. A name is up to 8 printable
characters and may contain spaces:

```
servo name 1 L AIL
servo name 3 ELEV
```

Names are labels only; nothing in flight reads them. `diff` and `dump`
include them.

| Setting | Values | Default | Description |
|---|---|---|---|
| `servo_pwm_rate` | 25-333 | `50` | Update rate of every PWM servo output, Hz. Takes effect at boot. 50 suits any servo; a higher rate is for digital servos only |

!!! note "Backups from before MSP API 22.16"
    The `servo` line had a ninth value, a rate per servo, between `<rpos>`
    and `<speed>`. Such a line is still accepted and its rate is ignored.
    `bus_servo_clone_pwm` no longer exists. A `servo` or `mixer rule` line
    that names servo 9 or above meant a bus channel 8 lower than it does
    now, so don't paste those lines back as they are.

## Mixer rules

The `mixer rule` command takes an optional last argument, the rule's
[role](../configurator/tabs/mixer.md#rule-roles): `0` for none (the default
when omitted), `1` for Flap Compensation, `2` for Differential Thrust Yaw.
The full argument order is:

```
mixer rule <index> <operator> <input> <output> <weight> <offset> <weight-neg> <speed> <curve> <condition> <role>
```

Everything after `<offset>` is optional: `<weight-neg>` defaults to the
symmetric value, and the rest default to off. `dump` and `diff` print rules
in this form.

`<output>` is a number:

| Output | Meaning |
|---|---|
| 0 | None |
| 1-24 | Servos 1-24 (S1-S24) |
| 25-26 | Reserved |
| 27-30 | Motors 1-4 (M1-M4) |

`<input>` is a number too. RC channels 19-24 were added after the
thrust-vector inputs, so they are 30-35 rather than following CH18 (26):

| Input | Meaning |
|---|---|
| 13-26 | RC channels 5-18 |
| 27-29 | Thrust-vector roll, pitch, yaw |
| 30-35 | RC channels 19-24 |

!!! note
    This page covers general CLI usage. A full per-command and per-setting
    reference is planned as the project stabilizes -- contributions welcome,
    see [Contributing](../contributing/index.md).
