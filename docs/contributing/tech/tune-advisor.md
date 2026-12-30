# Tune Advisor Internals

How the Tune Advisor works: what the flight controller measures in DAMPED, how
the radio combines it, the rules that produce the advice, and what **Save**
writes. For using it, see [Tune Advisor](../../ethos-suite/tune-advisor.md).

| Side | Does | Source |
| --- | --- | --- |
| Flight controller | Measures and reports over MSP. Gives no advice and changes no settings. | `src/main/flight/tune_advisor.c`, `MSP2_WING_TUNE_ADVISOR` in `src/main/msp/msp.c` |
| Radio, Ethos | Saves each flight, keeps the last 5, works out the advice and writes it on **Save**. | `tasks/tune_history.lua`, `lib/tune_history.lua`, `lib/msp_tune_advisor.lua`, `app/pages/tune_advisor.lua` |
| Radio, EdgeTX | Shows advice from the flight controller's statistics; keeps no history. | `MSP/mspTuneAdvisor.lua`, `PAGES/tune_advisor.lua` |

The rules live on the radio so they can change without a flash.

!!! note "Thresholds"

    The thresholds were chosen on simulated signals and have not been checked
    against flight logs yet.

## What is measured

Built when `USE_TUNE_ADVISOR` is defined, which `common_pre.h` does on boards
with more than 128 KB of flash. `tuneAdvisorUpdate()` averages the PID loops into
one **sample every 10 ms**. Per axis a sample holds the stick after expo (-1 to 1),
the gyro (deg/s), P + D and the stick's surface command (1 = full travel), and
whether P + D reached the `gyro_authority` cap or the mixer saturated the axis.

### Which samples count

The model is armed, airborne and in plain DAMPED in every loop of the sample:
not ANGLE, ATT HOLD, TRAINER, GPS rescue, LOITER, RTH, failsafe, PASSTHROUGH,
MANUAL, reversed (4D) flight or `pid_mode` 0. The body must also have rotated:
|roll| + |pitch| of at least 40 deg/s within the last 2 s for stops and turns,
and within the last 30 s for wobble. That keeps armed stick checks on the ground
out. Yaw is left out of it so taxi turns do not count.

### Wobble

Counted while the stick stays within 3% of where it is held, from 0.5 s after it
last moved. The rate is taken around its slow average (0.5 s). Each time it
crosses that, the half swing that ended counts if it:

- lasted 40-250 ms (2-12.5 Hz),
- peaked at 10 deg/s or more, with P + D at 0.5% of travel or more, and
- is even with the one before: a peak of at least 60% of it, and a length within
  a factor of 2.

From **6** such half swings in a row, their samples count as wobble. A gust is not
regular and a bounce dies out, so neither adds up to six. The steady and the
wobble samples are kept by throttle: below 30%, 30-60%, and 60% and above.

### Stops

An input starts when the stick leaves the centre (3%) and ends when it returns.
For the next 0.8 s the largest rate the other way is the **rebound**, and the
largest P + D against the turn is the **counter**. The stop counts if the stick
reached 15% and the model 60 deg/s, and the stick stayed centred for 0.15 s. The
rebound is given as a share of the peak rate.

A stop with P + D at the `gyro_authority` cap for 3 samples or more is also a
**capped stop**: more P would do nothing for it.

### Turn

In DAMPED the gyro damps the turn the stick asks for too, unless
`damped_stick_rate` tells it how fast the model turns. The match compares the
stick, delayed by 0 to 250 ms, with the gyro, using samples with the stick at 15%
or more and the axis not saturated. For each delay:

- **rate** = Σ stick·gyro / Σ stick², the turn rate at full stick
- **correlation** = Σ stick·gyro / √(Σ stick² · Σ gyro²)

The delay with the highest correlation is reported. **Stick loss** is Σ of P + D
against the turn / Σ |stick's surface command|, over samples where the model turns
the way the stick asks.

### Tunes and resets

Statistics never mix two tunes. The firmware hashes every setting that acts on
the result: P, D, `gyro_authority`, `damped_stick_rate`, Master Gain, gain curve
and gyro cutoff per axis, the PID mode, throttle and speed attenuation, the DAMPED
lock, and the rate profile's throw and expo. The hash is checked when arming, and
in flight after a profile switch, an adjustment or an MSP write.

There are two sets of statistics. Switching profile keeps the set of the profile
left, so a flight that lands on another profile is still there; a third profile
replaces the set with less data. Editing a profile drops what was measured on its
old values. The set with more data from the last flight is reported.

Everything is held in RAM and adds up across flights until
`MSP2_WING_TUNE_ADVISOR_CLEAR` or power-off.

## MSP interface

| Command | ID | Payload |
| --- | --- | --- |
| `MSP2_WING_TUNE_ADVISOR` | `0x5F18` | Request `U8` axis: 0 roll, 1 pitch, 2 yaw, 3 the profiles flown. Anything else is an error. |
| `MSP2_WING_TUNE_ADVISOR_CLEAR` | `0x5F19` | Empty. Resets all statistics. |

Reply for an axis, payload version 3, 41 bytes (one CRSF frame). Values are
little-endian; counts saturate at 65535, scaled values at their byte's range.

| Offset | Type | Field |
| --- | --- | --- |
| 0 | U8 | Payload version (3) |
| 1 | U8 | Flags: bits 0-1 axis, bit 2 collecting now |
| 2 | U16 | Seconds of valid flight |
| 4 | U16 | Tune hash of the axis |
| 6 | U16 | P |
| 8 | U16 | D |
| 10 | U8 | `gyro_authority` |
| 11 | U16 | `damped_stick_rate` |
| 13 | U16 | `turnCount`, samples |
| 15 | U16 | `turnRate`, deg/s at full stick |
| 17 | S8 | `turnCorr` × 100 |
| 18 | U8 | `turnLagMs` |
| 19 | U8 | `stickLoss` × 100 |
| 20 | U16 | `releases` |
| 22 | U16 | `bigRebounds`: 15% of the peak rate or more |
| 24 | U16 | `cappedStops` |
| 26 | U8 | `meanRebound` × 100 |
| 27 | U8 | `meanCounter` × 100 |
| 28 | 3 × (U16, U16) | Steady and wobble samples, by throttle |
| 40 | U8 | `wobbleHz` × 10 |

The tune values belong to the set reported, which need not be the active tune.
Once cleared, the reply holds the active tune's.

Reply for axis 3, 6 bytes: U8 version, U8 flags (axis bits 3), U16 seconds, U8 PID
profile and U8 rate profile, both from 1.

Versions 1 and 2 measured RATE. The radio refuses them, and any other length,
rather than guess. Firmware without the feature answers with an error.

## Ethos: saving each flight

The background task saves every flight, whether or not the page is open. From
5 s after a disarm it reads the three axes and the profiles flown, 2 s apart so
telemetry keeps updating, saves them as one flight, then sends the clear. A read
that fails is retried after 5 s; after 3 link errors it waits for the next disarm.
Arming abandons it, and the flight controller keeps the numbers.

A flight with no valid time is not saved. If the clear did not arrive, the next
reading holds the earlier flight too. When it has the same tune, more seconds and
no count smaller, it is saved with a line naming the flight it holds, which is
then left out.

Files are under `LOGS:/wfsuite/tune/<mcuId>/`:

| File | Contents |
| --- | --- |
| `history.csv` | One row per axis per flight, last 5 flights. |
| `changes.csv` | Every value **Save** wrote: `date,axis,setting,from,to`. |
| `logs.ini` | The model name. |

For each axis the page goes back from the newest flight to the first whose
profiles, tune hash, P, D, gyro authority or stick rate differ. Counts are added;
means are weighted by the count they come from.

## The advice rules

| Name | Value |
| --- | --- |
| Steady flight needed | 1000 samples (10 s) |
| Wobbling | 5% of the steady samples |
| Mostly at high throttle | the 60%+ share is twice the whole share |
| Stops needed | 10 |
| Bounce too big | `meanRebound` ≥ 0.12 |
| Gyro at its limit | `cappedStops` ≥ 50% of `releases` |
| Turn data needed | 1000 samples (10 s) |
| Consistent enough | `turnCorr` ≥ 0.85 |
| Gyro takes too much | `stickLoss` ≥ 0.10 |

1. **Wobbling**: P × 0.8 and D × 0.8, unless P would go below half the pilot's own.
2. **Else, bounce too big**:
    - gyro at its limit: gyro authority × 1.25, to at most 1.5 × the pilot's own;
    - P was last lowered by the page: no change, "check the mechanics";
    - else P × 1.2, to at most 1.5 × the pilot's own.
3. **And, gyro takes too much** of a consistent turn: `damped_stick_rate` =
   half of `turnRate`, or all of it once 85% of that half is set. Rounded to
   10 deg/s; left alone from 85% of `turnRate`. No page shows the number: pilots are not asked to think in deg/s.

The pilot's own value is the current one followed back through `changes.csv` as
long as each change there ends where the next one starts; a value set by hand
breaks the chain. A value outside what the firmware accepts is not suggested, and
never clamped.

EdgeTX uses the same thresholds and steps. It keeps no record of changes, so it
does not apply the limits around the pilot's own values.

## What Save writes

Only for the axis on screen, and only these:

| Setting | CLI parameter | MSP message |
| --- | --- | --- |
| P, D | `<axis>_p_gain`, `<axis>_d_gain` | `MSP_SET_PID_TUNING` (202) |
| Gyro authority, stick rate | `gyro_authority`, `damped_stick_rate` | `MSP2_WING_SET_BASE_MODE_CONFIG` (0x5F3F) |

1. Read `MSP_PID_TUNING` and `MSP2_WING_BASE_MODE_CONFIG`, and the axis's tune hash
   with `MSP2_WING_TUNE_ADVISOR`. A failed or short read stops here.
2. Stop, with nothing changed, unless the model is disarmed, the profiles are the
   ones flown, and the hash and the settings are the newest flight's.
3. Write only the messages with a change, every other field as it was read. The
   active profile is checked before each write.
4. `MSP_EEPROM_WRITE`, then read back and compare.
5. Append to `changes.csv`.

On EdgeTX only **[Match gyro to stick]** writes. It checks the profiles, the gyro
authority and the stick rate first.
