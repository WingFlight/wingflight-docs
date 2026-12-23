# Flight Modes & Features

WingFlight's flight modes are built around fixed-wing flight characteristics
-- most were designed or adapted specifically for aircraft with fixed
control surfaces, rather than inherited unchanged from Rotorflight's
helicopter-focused mode set.

| Mode / Feature | Summary |
|---|---|
| [Attitude Hold](atthold.md) | Holds commanded attitude per axis when that stick is released |
| [Adaptive Attitude Lock](aal.md) | The stick moves a reference attitude and a bounded spring holds the aircraft to it, at any orientation; flies on RATE |
| [Thrust Vector Attitude Hold](tv-hold.md) | Independent attitude/heading hold on the Thrust Vector loop only, decoupled from the main surfaces |
| [Trim Capture](trim-capture.md) | Captures the radio trim in flight in MANUAL or DAMPED and keeps it in RAM until restart |
| [Trainer Mode](trainer.md) | Rate control with pitch/bank limits, without self-leveling |
| [DAMPED and RATE](base-mode.md) | The base mode: DAMPED (default) moves the surfaces through the throws with the gyro only damping, and RATE commands a rotation rate |
| [Passthrough and Manual](setup-gyro-off.md) | PASSTHROUGH sends raw stick to the surfaces at full travel, for setting servo travel; MANUAL keeps your throw and shared expo with stabilization off |
| [Ready-to-Arm Wiggle](ready-to-arm-wiggle.md) | Visual servo-wiggle confirmation before arming |
| [Cross-Axis Relax](cross-axis-relax.md) | Reduces unwanted coupling between control axes |
| [Snap Relax](snap-relax.md) | Stops the gyro fighting pop tops, pinwheels and snaps |
| [Prop-Hang Relax](prop-hang-relax.md) | Lets the prop torque roll the model in a prop hang |
| [GPS RTH and Loiter](gps-rth.md) | Experimental fixed-wing return-to-home and orbit, by banking and pitching under Angle-mode leveling; also reachable as a [Failsafe Stage 2 procedure](../configurator/tabs/failsafe.md) |
| [Governor](governor.md) | Idle-hold or RPM governing of motor throttle response, from Off through fixed idle to full RPM Range control |
| [Backup RX Input](backup-rx-input.md) | Instant backup receiver takeover from a second RX port if the main RF link is lost |

Most modes are enabled and mapped to a transmitter switch from the
[Modes](../configurator/tabs/auxiliary.md) tab. Backup RX Input
is the exception -- it's enabled by assigning a serial port's
function, not an aux switch; see its own page for setup.

## Flight detection

While armed with a live receiver signal, the detector requires at least 10%
roll or pitch stick input and a gyro
response of at least 15°/s in the same direction, continuously for 250 ms on
one axis. Yaw steering, throttle, static tilt and arming alone do not qualify.
The existing armed GPS-rescue/failsafe override remains.

Once flight is detected it remains latched until disarm. Releasing the sticks,
gliding at idle or losing receiver input does not reduce attitude correction.
Disarm after landing to restore ground behavior; landing while still armed
does not automatically clear the flight state.

This changes the flight evidence, not the controllers: ANGLE, Attitude
Hold, Adaptive Attitude Lock and TV hold retain their existing 25% correction before flight is
detected. DAMPED and RATE control and MANUAL do not use this state.
DAMPED and RATE stabilization is available before flight detection.

The thresholds need bench and flight validation. Hand movement following a
stick command can imitate flight, while a launch without a qualifying command
and response can remain undetected. Do not rely on this as a ground safety
interlock.
