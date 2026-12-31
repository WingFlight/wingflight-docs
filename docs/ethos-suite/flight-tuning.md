# Flight Tuning

**Flight Tuning** holds the settings you change most at the field: PIDs,
throws and how the model feels. The pages are the same settings as the
Configurator's, so each section below links to the Configurator page that
explains them.

![The Flight Tuning menu](../assets/images/ethos-suite/flight-tuning-menu.png)

The menu scrolls: below **Advanced** there is a third row with **Thrust
Vector**.

![The Flight Tuning menu, scrolled down to Thrust Vector](../assets/images/ethos-suite/flight-tuning-menu-2.png)

Most of these pages belong to a PID profile, shown in the title as
*PIDs #1* and so on. To work on another profile, switch to it (from the radio,
or with [Select Profile](tools-and-logs.md#select-profile)) and the page
follows.

## PIDs

P, I, D, F and B for roll, pitch and yaw.

![PIDs page](../assets/images/ethos-suite/pids.png)

See [Profiles: PID Gains](../configurator/tabs/profiles.md#pid-gains).

## Rates

Throw and Expo for each axis, for the active rate profile (the title shows its
number). On firmware older than MSP API 22.17 the page shows Rate instead of
Throw.

![Rates page](../assets/images/ethos-suite/rates.png)

See [Rates: Throws](../configurator/tabs/rates.md#throws).

## Flight Feel

Two pages, matching the Configurator's Flight Feel and Axis feel sections of
its Profiles tab.

### Gains

Gain, Decay and Relax per axis, plus the overall Throttle and Speed gains.

![Flight Feel page](../assets/images/ethos-suite/master_gains.png)

See [Profiles: Flight Feel](../configurator/tabs/profiles.md#flight-feel).

### Axis Feel

The per-axis gyro authority (how freely the model rotates in DAMPED) and
I-term stick limit (when I stops building against the stick in ATT HOLD and
TRAINER) for the active PID profile (the title shows its number). Needs firmware with MSP API 22.17.
Earlier Lua suite versions called this page **Base Mode**.

The **DAMPED lock** group edits only Strength for the
[DAMPED lock](../flight-modes/base-mode.md#damped-lock). It is greyed out on
firmware without the lock. The **DAMPED Lock** adjustment (126) can be
assigned on the Adjustments page. Set Deadband, Leak and Relax in Configurator.

**Lock in force** is read only: the strength the flight controller is using
now, and the channel of the lock knob if there is one, for example
*40% (CH 8)*. It updates every 2 seconds. A knob replaces the saved strength,
so the two can differ. Older firmware shows "-". The row needs a suite version newer than 0.0.47.

See [Profiles: Axis feel](../configurator/tabs/profiles.md#axis-feel) and
[DAMPED](../flight-modes/base-mode.md).

## Trim Capture

The saved Trim Capture trim and which trim is in use, with a Tool button to
save the radio trims on the ground or clear the saved trim. Needs firmware with
the Trim Capture ground save.

See [Trim Capture](../flight-modes/trim-capture.md).

## Filters

The gyro lowpass filters (type, cutoff, and dynamic range) and the notch
filters. The page scrolls.

![Filters page](../assets/images/ethos-suite/filters.png)

See [Gyro](../configurator/tabs/gyro.md).

## PID Controller

How the PID loop handles error: in-flight error decay, error limits, I-term
relax, and the [Cross-Axis Relax](../flight-modes/cross-axis-relax.md) and
[Snap Relax](../flight-modes/snap-relax.md) settings. The page scrolls.

![PID Controller page](../assets/images/ethos-suite/pid_controller.png)

See also [Profiles: I-Term Relax](../configurator/tabs/profiles.md#i-term-relax).

## PID Bandwidth

Cutoff frequencies for the gyro, D-term and B-term, per axis.

![PID Bandwidth page](../assets/images/ethos-suite/pid_bandwidth.png)

## Gain Curves

A gain curve for roll, pitch, yaw, throttle and speed, and the speed range
the speed curve covers.

![Gain Curves page](../assets/images/ethos-suite/gain_curves.png)

See [Profiles: Gain Curves](../configurator/tabs/profiles.md#gain-curves).

## Rate Response

How quickly the model follows the sticks: response time, acceleration limit,
setpoint boost and its cutoff for each axis, and the dynamic ceiling gain.

![Rate Response page](../assets/images/ethos-suite/rates_advanced.png)

See [Rates: Dynamics](../configurator/tabs/rates.md#dynamics-expert-mode).

## Flight Modes

The self-levelling modes, one page each.

![Flight Modes menu](../assets/images/ethos-suite/autolevel_menu.png)

| Page | Settings | More |
| --- | --- | --- |
| Acro Trainer | Gain, and the bank and pitch limits | [Trainer Mode](../flight-modes/trainer.md) |
| Angle Mode | Gain, damping, and the bank and pitch limits | [Profiles: Flight-mode settings](../configurator/tabs/profiles.md#flight-mode-settings) |
| Att Hold | Gain, deadband and rate | [Attitude Hold](../flight-modes/atthold.md) |

![Angle Mode page](../assets/images/ethos-suite/autolevel_angle.png)

## Thrust Vector

For models with thrust vectoring: the same tuning pages again, for the thrust
vector profile, plus **Att/Hdg Hold**.

![Thrust Vector menu](../assets/images/ethos-suite/thrust_vector_menu.png)

![Thrust Vector Att/Hdg Hold page](../assets/images/ethos-suite/thrust_vector_hold.png)

See [Thrust Vector](../configurator/tabs/thrust-vector.md) and
[Thrust Vector Attitude Hold](../flight-modes/tv-hold.md).

## Tune Advisor

Measures how the gyro damps the model while you fly in DAMPED, and suggests what
to change. See [Tune Advisor](tune-advisor.md).
