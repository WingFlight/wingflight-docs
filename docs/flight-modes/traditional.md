# Traditional and RATE

Traditional is the default feel of the rate PID. It keeps the same
stabilization as before -- same P/D/F/B gains, same profile -- but forces the
I-term's contribution to zero. Instead of the small, deliberately-managed
I-term described in [Profiles](../configurator/tabs/profiles.md#why-these-defaults)
gradually correcting a steady bias, there's no integral correction at all:
the servo snaps back to center the instant you release the stick, rather than
holding against any accumulated error. It's a more traditional RC-gyro feel,
closer to a simple rate gyro than a stabilization system that leans toward
holding attitude.

Traditional is automatic in plain rate flight and needs no switch. The
underlying I accumulator keeps running, relaxing and decaying normally while
its output is masked, so the accumulator is not reset when RATE mode or a
leveling or hold mode turns I back on. The output is switched back on rather
than ramped, so any I-term still in the accumulator at that moment comes back
straight away.

## Where it applies

Traditional turns off automatically whenever
[Angle](../configurator/tabs/auxiliary.md), [Attitude Hold](atthold.md),
[Trainer](trainer.md), GPS Loiter/RTH, GPS Rescue or failsafe is active.
Those modes shape the setpoint and need a sustained I-term to hold their
target, so they keep I. When that mode is switched off, plain rate flight
returns to Traditional, or to RATE if the RATE switch is on.

The old **TRADITIONAL** mode box is retired. It no longer appears on the
[Modes](../configurator/tabs/auxiliary.md) tab, any switch mapping left over
from an older configuration is cleared when the flight controller loads the
configuration, and its permanent box id (65) stays reserved.

## RATE mode

To get the I-term back in plain rate flight, assign the **RATE** mode box
(permanent box id 66) to a switch on the
[Modes](../configurator/tabs/auxiliary.md) tab. With it on, the rate PID
behaves as it always did: the I-term corrects steady trim and disturbance
errors and holds a correction after the stick returns to center. RATE is
suppressed by the same leveling, hold, trainer, GPS and failsafe modes as
Traditional, so they never have to be switched off first.

Features that need the I-term in plain rate flight only work in RATE:

- the [out-of-trim alert](../reference/radio-alerts.md#out-of-trim) and the
  trim monitor;
- [Tune Advisor](../ethos-suite/tune-advisor.md) flight collection;
- [Prop-Hang Relax](prop-hang-relax.md): in Traditional the roll I-term
  output is already zero, so the torque roll is free without it. Select RATE
  when you want Prop-Hang Relax to hold the roll I back.
