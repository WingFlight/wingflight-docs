# Passthrough and Manual

Two modes turn the stabilization off. They do different things, and only
one of them is the right place to set up your surface throws.

| Mode | Stick to surface | Full stick gives |
|---|---|---|
| **PASSTHROUGH** | Raw stick, no rates, no expo, no gyro | Full servo travel |
| **MANUAL** | Your throw and shared expo, no gyro | The axis throw, as a percentage of full travel |

Both are assigned to a switch on the [Modes](../configurator/tabs/auxiliary.md)
tab. If both are on, PASSTHROUGH wins. If failsafe starts, it takes over from
both, whatever the switches say.

Firmware up to 0.0.32 called them SETUP and GYRO OFF. The box IDs are the
same, so existing switch assignments keep working. SETUP now names the
[setup state](#the-setup-state) instead.

## PASSTHROUGH: set your throws here

In PASSTHROUGH, full stick is full servo travel. That is the same limit
every other mode is held to: the stabilized modes can use up to this much
deflection and never more. So when a setup guide says "elevator 38° each
way", this is the mode to measure it in.

1. Remove the propeller, arm or enable servo output as you normally would on
   the bench, and switch to PASSTHROUGH.
2. Move each stick to full deflection and measure the surface.
3. Adjust the servo's **Scale Neg** / **Scale Pos** on the
   [Servos](../configurator/tabs/servos.md) tab until full stick gives the
   throw you want. Use **Min** / **Max** only to keep the servo off a
   mechanical stop.

The Configurator's setup wizard switches PASSTHROUGH on by itself for the
steps that measure throws, so you don't need a switch for it there.

PASSTHROUGH also works in flight as a raw bail-out: the sticks drive the
surfaces directly, with nothing from the flight controller in between.

PASSTHROUGH and MANUAL also skip the limits on the stabilized roll, pitch
and yaw mixer inputs (the min and max set with the CLI `mixer input`
command). That is deliberate, so a bail-out always has the full throw. If you
tightened one of those limits, it only applies in the stabilized modes. Servo
**Min** / **Max** still apply in every mode.

## MANUAL: stabilization off, same stick path

MANUAL uses the same stick path as DAMPED with the gyro correction removed:
full stick moves the surface by the axis **throw**, shaped by the shared
axis **Expo**.

- The throw is a percentage of the PASSTHROUGH travel. The defaults are 41%
  roll, 33% pitch and 30% yaw, with 30% expo.
- It does not depend on F, the rates, the master gain or an in-flight
  adjustment.
- Throttle and GPS speed attenuation do not reduce it.
- Set the throws on the [Rates tab](../configurator/tabs/rates.md#throws) or
  the Ethos **Throws** page, and the expo on the rate and expo table or the
  Ethos **Rates** page. Because throw is its own setting, set each servo's
  travel in PASSTHROUGH first, then choose how much of it each axis should
  use in DAMPED and MANUAL.

### MANUAL and DAMPED on the bench

DAMPED and MANUAL use the same stick path. DAMPED adds the gyro's damping,
which only reacts when the model moves and is capped by the axis gyro
authority; on a stationary bench the two look the same. In flight DAMPED can
add surface deflection to stop rotation, up to the gyro authority. If DAMPED
is not holding the rotation you want, check the [throws](base-mode.md#damped)
before changing PID gains: the gains do not change the stick's travel in
DAMPED. See [DAMPED and RATE](base-mode.md).

The I-term is not built up while PASSTHROUGH or MANUAL is active, so
switching back to a stabilized mode doesn't kick the aircraft.

## The setup state

SETUP is not a mode you put on a switch. It is the state the flight
controller is in while a setup tool is holding the model on the bench: the
Configurator's setup wizard (for as long as it is open), or a servo, mixer
or motor test override. While it lasts:

- Arming is blocked. The Status tab and CLI `status` show the **SETUP**
  arming-disable flag.
- The radio shows **SETUP** as the flight mode and says "Setup" once. It
  doesn't call out the modes the tool switches on, such as PASSTHROUGH for
  throws or ANGLE for the gyro check. See
  [Radio Alerts](../reference/radio-alerts.md).
- Nothing the tool holds is saved. If the Configurator is closed or the
  cable is pulled, the flight controller drops it within a few seconds.
