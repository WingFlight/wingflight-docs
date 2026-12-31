# MSP Overview

MSP (MultiWii Serial Protocol) is the binary protocol the Configurator uses
to talk to WingFlight firmware over serial -- reading sensor data, reading
and writing configuration, and issuing commands.

On connection, the Configurator queries the firmware's API version, variant
identifier, and build/firmware version to confirm compatibility before
proceeding to the full configuration UI. If a connected firmware doesn't
identify as WingFlight, or reports a version outside the range this
Configurator build supports, the Configurator falls back to
[CLI-only mode](../getting-started/first-connection.md) rather than assuming
MSP compatibility it can't verify.

## Version compatibility

Additive changes, such as a new read-only command or an optional field at
the end of a reply, don't change the API version: firmware that lacks a
command answers it as unsupported, which is how the Configurator tells, and
a client reads an appended field only when the reply is long enough to
carry it.

Changes to an existing message's layout are different, because an old client
would misparse the reply, or write shifted bytes into a profile. Those bump
the API version and the client picks the layout from it. Snapshot **0.0.25**
moved the API to **22.3**: the always-zero placeholder bytes inherited from
Rotorflight's helicopter code were removed from `MSP_RC_TUNING`,
`MSP_PID_PROFILE`, `MSP_PID_TUNING`, `MSP_SETPOINT`, `MSP_TELEMETRY_CONFIG`,
`MSP_ESC_SENSOR_CONFIG`, `MSP_RC_CONFIG` and `MSP_SENSOR_CONFIG`. Use the
Configurator and Lua suites from the same snapshot as the firmware. An older
client that doesn't know 22.3 falls back to CLI-only mode.

MSP API **22.17** adds `MSP2_WING_BASE_MODE_CONFIG` (0x5F3E, read the base
mode settings and status) and `MSP2_WING_SET_BASE_MODE_CONFIG` (0x5F3F,
write them; refused while armed), retires the TRADITIONAL mode, and changes
the F gain to 0–200%. See [DAMPED](../flight-modes/base-mode.md).

Base-mode payload version 5 appends the
[DAMPED lock](../flight-modes/base-mode.md#damped-lock) settings (U8 strength,
leak time, deadband, relax time) after the status byte.
`MSP2_WING_SET_BASE_MODE_CONFIG` takes 9 bytes as before, or 13 with the lock.
Payload version 4 of `MSP2_WING_EFFECTIVE_PID_GAINS` appends one U8 after
the speed attenuation fields. This is live lock strength in percent before
ground scaling. The profile read still returns the stored strength.

Firmware newer than 0.0.47 has no RATE mode, at an unchanged API version, so a
client tells by the offered modes: box 66 is missing from `MSP_BOXIDS` and
`MSP_BOXNAMES`. Trim Capture (box 60) is current again:

- `MSP2_WING_BASE_MODE_CONFIG` keeps its version and length. Its status and
  per-axis RATE bytes are always 0, and the set message ignores the RATE byte.
- `MSP2_WING_TRIM_CAPTURE` (0x5F40) reads the
  [Trim Capture](../flight-modes/trim-capture.md) state, the saved trim, the
  trim in use and (from payload version 2) why the last request was refused or
  ended without a trim. `MSP2_WING_SET_TRIM_CAPTURE` (0x5F41) starts a ground
  save (action 1) or clears the saved trim (action 2); both are refused while
  armed. They are additive, so the API version is unchanged. Payload version 2
  appends one reason byte (1 sticks not still, 2 too far, 3 switch released,
  4 armed, 5 disarmed, 6 not airborne, 7 no link, 8 failsafe, 9 mode, 10 CLI,
  11 configurator, 12 not flying forward, 13 model moving).
- `MSP2_WING_TUNE_ADVISOR` (0x5F18) replies with payload version 3, measured in
  DAMPED. See [Tune Advisor Internals](../contributing/tech/tune-advisor.md#msp-interface).
- `MSP_SET_MODE_RANGE` refuses the RATE mode (box 66), and a condition linked
  to it.

[Bidirectional (4D) throttle](../flight-modes/reverse-flight.md) adds
`MSP2_WING_REVERSE_FLIGHT_CONFIG` (0x5F42, read the settings),
`MSP2_WING_SET_REVERSE_FLIGHT_CONFIG` (0x5F43, write them; refused while
armed) and `MSP2_WING_REVERSE_FLIGHT_STATUS` (0x5F44, the live direction,
thrust and gyro factors). `MSP2_WING_BASE_MODE_CONFIG` gets one byte appended
after the DAMPED lock for the per-axis RATE switch (now unused, see above),
still as payload version 5, which the set message takes as an optional 14th byte. Firmware newer than 0.0.47
then appends three U16, the
[DAMPED stick rate](../flight-modes/base-mode.md#damped-stick-rate) of roll, pitch
and yaw in °/s, also as version 5, and the set message takes 20 bytes with them.
Arming disable flag 14 is now `NO_ARM_SWITCH`.

Commands for features that were removed (VTX, camera control, the
rangefinder and the servo trims) are gone too, so `MSP_SONAR_ALTITUDE`,
`MSP_SERVO_TRIM` and the others now answer as unsupported instead of
returning a constant. Their command IDs are not reused.

Firmware newer than 0.0.47 also drops the per-servo balance curves:
`MSP_SERVO_CURVES` (231) and `MSP_SET_SERVO_CURVE` (232) answer as
unsupported, and their IDs are not reused.

!!! note
    A full MSP command reference is planned as the project stabilizes --
    contributions welcome, see [Contributing](../contributing/index.md).
