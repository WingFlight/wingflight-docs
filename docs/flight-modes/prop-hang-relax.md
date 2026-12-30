# Prop-Hang Relax

In a prop hang the propeller's torque tries to roll the aircraft the opposite
way to the prop. On a 3D model that torque roll is part of the flying. The
[DAMPED lock](base-mode.md#damped-lock) sees it as an unwanted roll and pushes
against it with the ailerons.

Prop-Hang Relax spots a prop hang and lets go of the lock on roll, so the
torque can roll the model again. It is on by default. Without the DAMPED lock
there is nothing to let go of: plain DAMPED only damps the roll.

## How it works

- **Detection.** A hang is all of these at once, for half a second:
  - the nose within the **Angle** of straight up,
  - the model neither climbing nor sinking faster than 2 m/s (vertical speed
    is smoothed over about a second first, so a barometer's short swings do
    not hide the hang), which is what tells a hang from a vertical up-line,
  - DAMPED: not Angle mode, Attitude Hold, Trainer, GPS Rescue, RTH, Loiter
    or failsafe, which all need roll control to hold their target.
- **While hanging.** The lock lets go of roll and keeps holding pitch and yaw.
  The gyro's damping and the stick still work: you can stop or steer the
  torque roll, and a gust is still damped.
- **Exit.** When the hang ends, the lock comes back on roll over the
  **Fade-out** time. If you switch from a hang to a mode with an I-term, such
  as Attitude Hold, roll I builds up over the same time.

It needs an altitude estimate, which on most flight controllers means a
barometer. Without one an up-line can't be told from a hang, so nothing is
relaxed.

It works in DAMPED and needs no switch.

## Settings

Per PID profile. In the Configurator they are in
[Profiles](../configurator/tabs/profiles.md) → PID Settings (Expert Mode).
On the radio they are on PID Controller (Ethos) and Profile - Various
(EdgeTX).

| Setting | CLI | Range | Default |
|---|---|---|---|
| Strength | `prop_hang_strength` | 0-100 % | 100 |
| Angle | `prop_hang_angle` | 5-45° | 20 |
| Fade-out | `prop_hang_fade` | 0-2000 ms | 500 |

Strength 0 turns it off. Lower values only partly let go of the lock, for a
slower torque roll.

## Tuning

- **The model still won't torque roll**: check the hang is being detected
  (see below). If it is, raise Strength towards 100.
- **It torque rolls in vertical up-lines or slow climbs**: lower the Angle,
  so only a hang close to vertical counts.
- **The roll lock snaps back when you fly out of the hang**: lengthen the
  fade-out.
- **You want the lock to stay on roll in the hang**: set Strength to 0.

To see it working, log with `debug_mode = PROP_HANG` (see the
[CLI reference](../reference/cli-reference.md)).
