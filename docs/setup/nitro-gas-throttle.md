# Nitro and Gas Engines

An engine with a throttle servo works with Wingflight, but the defaults are
made for an electric ESC. This guide sets up the throttle servo, reverses it if
needed, and lets you arm without losing your idle trim.

!!! danger "Engine off"
    Do all of this with the engine stopped and the propeller removed. The
    throttle servo moves while you set it up.

## How the throttle output works

Three values on the [Motors](../configurator/tabs/motors.md) tab set the servo
position:

| Setting | When the servo goes there | For an engine |
|---|---|---|
| **Motor Off** | Disarmed, or throttle at 0% | Carburettor fully closed, engine stops |
| **Low Throttle** | Bottom of the throttle range, just above 0% | Carburettor fully closed |
| **High Throttle** | Throttle at 100% | Carburettor fully open |

Set **Motor Off** and **Low Throttle** to the same value, so the servo does not
jump between them. Your transmitter's throttle trim sets the idle, a little
above that point.

!!! warning "Disarming stops the engine"
    When you disarm, the servo goes to **Motor Off** and the engine stops. Keep
    the ARM switch where you can't knock it in flight.

## 1. Transmitter

1. Set up a **throttle cut** on its own switch. It must work whether or not the
   ARM switch is on.
2. Set the cut to send the same value as the throttle stick at the bottom with
   the throttle trim fully down.
3. Use a switch for the `ARM` mode, on the
   [Modes](../configurator/tabs/auxiliary.md) tab. Don't use stick arming: a
   stick command, or five seconds with the throttle cut on (the default), can
   disarm the aircraft and stop the engine.

## 2. Receiver tab

1. Check that the throttle channel value goes **up** as you open the throttle.
   If it goes down, reverse the channel in the transmitter. This is separate
   from the servo direction, which you set in the next section.
2. Set **Throttle Mode** to **Normal** and turn off **Automatic Throttle Range**.
3. Turn on the throttle cut and note the channel value. Set **Min Throttle - 0%**
   10 to 15 μs above it.
4. Turn off the throttle cut, move the stick to the top, and set
   **Max Throttle - 100%** to the value shown.
5. Save.

The flight controller only arms when the throttle channel is below
**Min Throttle - 0%**, which is why the cut has to go lower than that.

## 3. Motors tab

1. Set the protocol to **PWM** and **Update Frequency** to a rate your servo
   supports. 50 Hz suits any servo.
2. Turn off ESC telemetry and the
   [Governor](../flight-modes/governor.md).
3. Set the throttle range for your servo's direction. These are starting points:

    | Setting | Normal servo | Reversed servo |
    |---|---|---|
    | **Motor Off** | 1000 | 2000 |
    | **Low Throttle** | 1000 | 2000 |
    | **High Throttle** | 2000 | 1000 |

4. Save, then adjust the values until the carburettor just closes at **Motor
   Off** and just opens fully at **High Throttle**. The servo must not push
   against a stop or buzz at either end. Disconnect the linkage first if you
   are not sure of the travel.

!!! warning "Reversing the servo: change all three values"
    If you only swap **Low Throttle** and **High Throttle**, **Motor Off** stays
    at the open end. The servo then jumps to full throttle when the stick is at
    the bottom, and whenever the aircraft is disarmed.

In the Setup Wizard, skip the ESC calibration in the Motor step. It drives the
output to full throttle, and a servo doesn't need it.

## 4. Failsafe

With the default settings, losing the radio link closes the throttle and stops
the engine. This happens as soon as the fallback values apply, about 0.4
seconds after the last good signal, so even a short dropout can stop the engine.
The rest of the flight is then a glide.

If you want something else, decide it now: see
[Failsafe](../configurator/tabs/failsafe.md) for the throttle channel's fallback
value and the Stage 2 **Throttle** setting. Keeping an engine running after a
lost link has its own risks, so check your club and national rules first. Then
test it with the engine off.

## 5. Check before starting the engine

With the engine still off, check that:

- Disarmed, the carburettor is fully closed at any stick position.
- With the throttle cut on, the aircraft arms and the carburettor stays closed.
- Armed with the cut off, the stick moves the carburettor smoothly from idle
  to fully open, and back, with no jump at the bottom.
- The throttle cut closes the carburettor.
- Disarming closes the carburettor.
- Turning the transmitter off does what you chose in section 4.

## Starting and stopping

The servo stays closed until you arm, so arm before starting the engine:

1. Restrain the aircraft and keep clear of the propeller.
2. Throttle stick at the bottom, throttle cut **on**.
3. Arm.
4. Throttle cut **off**. The servo moves to your trimmed idle.
5. Start the engine.

The control surfaces are stabilised while you do this, so they may move. To stop
the engine, turn the throttle cut on, then disarm.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| Won't arm, and the [Status](../configurator/tabs/status.md) tab shows `THROTTLE` | The idle trim holds the throttle above **Min Throttle - 0%**. Turn on the throttle cut. If it still shows, raise **Min Throttle - 0%** a little |
| Still won't arm after turning on the cut | The ARM switch was already on. Turn it off, then on again |
| Servo jumps to full throttle at the bottom of the stick, or when disarmed | **Motor Off** is at the open end. Set it to the same value as **Low Throttle** |
| Servo runs backwards | Swap the ends in the **Motors** tab, all three values. Don't reverse the transmitter channel |
| Trim does nothing at the very bottom | The throttle channel is below **Min Throttle - 0%**. This is normal, trim up from there |
