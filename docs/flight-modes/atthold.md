# Attitude Hold

Attitude Hold (ATTHOLD) holds the aircraft's commanded attitude when you
release the sticks, rather than the aircraft continuing to fly whatever
attitude it was last commanded (typical for a fixed-wing aircraft with no
self-leveling). This gives a self-leveling-like behavior on demand,
independent of full autopilot features.

Attitude Hold doesn't bound stick
authority to any particular orientation -- it freezes and holds whatever
attitude the aircraft happens to be in, at any orientation, not just
vertical or level.

## Each axis holds independently

Roll, pitch and yaw each track or freeze based on **their own** stick. An
axis whose stick is inside **Deadband** (percent stick deflection) is held
at the attitude it was in when the stick centered; an axis whose stick is
outside the deadband gets full unmodified authority and continuously
re-captures its target, so the next freeze is seamless whenever that stick
settles again.

That means you can fly one axis while the others stay held:

- Work the ailerons alone for a clean axial or rifle roll while pitch and
  yaw stay locked.
- Ride the elevator through a high-alpha attitude while roll and yaw stay
  held, so torque roll can't creep in while you're not touching the
  ailerons.

## Radio trim can stop an axis from holding

!!! warning "Keep the radio trims small"
    The radio trim counts as stick. If it is larger than **Deadband** (5% by
    default), that axis never holds, even with your hands off the sticks. It
    flies as in [DAMPED](base-mode.md) while Attitude Hold still shows as
    active, and nothing tells you.

Once the model flies straight, move a large trim into the linkage or the
[servo center](../configurator/tabs/servos.md), then zero the radio trim.
[Trim Capture](trim-capture.md) also records the radio trim as a surface
offset, so the hold sees the stick centred; capture after trimming.

A trim smaller than the deadband doesn't stop the hold, but its surface offset
drops out while the axis holds. The attitude can sag slightly until the I-term
has built up to replace it.

## Tuning

**Gain** sets how aggressively it corrects back to the held attitude,
**Deadband** is the stick threshold above, and **Max Rate** caps how fast
it's allowed to rotate the aircraft while doing so. These are on the
[Profiles](../configurator/tabs/profiles.md) tab.

Attitude Hold works at reduced strength (about a quarter) before the
aircraft is airborne, so you can tilt the airframe by hand on the bench and
see a real, gentler correction. See [On the bench](#on-the-bench).

## On the bench

Attitude Hold still works at reduced strength before the aircraft is
airborne -- roughly a quarter of its in-flight authority, the same as Angle
mode -- so tilting the airframe by hand shows a real, gentler
correction. It's not fully live until liftoff.

If a safety mode (Failsafe, GPS Rescue, RTH, Loiter or Angle) takes over
and later releases, Attitude Hold captures a fresh target from the
aircraft's current attitude instead of resuming a stale one.

## Letting go of a stick

An axis does not freeze the instant its stick returns to center. It keeps
tracking until it has actually stopped rotating (under about 15 deg/s), or
0.4 seconds have passed, whichever comes first, and only then freezes. If it
froze at the instant of release, it would pin the target to an attitude the
aircraft was still rotating through, and the hold would pull it back past
where you stopped. The 0.4 second cap stops a constant disturbance, such as
torque roll, from keeping an axis in tracking forever. An axis that has just
given up a lost target (below) waits for the rotation to actually stop
instead.

## I-term while holding

An axis that is holding a frozen target still lets its accumulated I-term
drain, but slowly -- at about a tenth of the normal rate, a time constant of
roughly 6 seconds at the default I-term decay time. That is slow enough that
a real steady disturbance, such as torque roll, is still held (the hold
simply re-grows the I-term it needs), but not zero, so stale I-term doesn't
keep the surfaces parked off-center when there is no error and no motion. An
axis that is tracking or settling flies as in [DAMPED](base-mode.md), without
an I-term.

## When a hold gives up

If a frozen axis has more than about 5° of error and has hardly moved
(under 5 deg/s) for 3 seconds, the correction is not achieving anything --
the aircraft is pinned on the bench, or the surface has no authority. The
axis then gives up and re-captures its target at the current attitude, so the
surfaces do not stay pegged. There is no beep or indication when it happens.

The surface then returns to center over a few seconds, because any build-up
of I-term is drained at the normal fast rate for 3 seconds after the
re-capture. A small steady error, under about 5°, never triggers this, so a
hold that is sagging slightly against a steady disturbance keeps holding.

If the held target ends up more than about 90° away, the correction cannot
stop the rotation -- for example a fast torque roll in a prop hang with no
airflow over the surfaces. The hold then gives up instead of letting the
error reach 180°, where the correction would snap from full one way to full
the other once per turn. The frozen axes go back to tracking and stay there
until the rotation has actually stopped, and the old correction fades out
over about 0.3 seconds. Moving that axis's stick ends the fade at once, so
it does not fight you. This also counts as a re-capture in the Blackbox
debug fields.

## Known limitation: hands-off flight counts as "landed"

The firmware decides whether the aircraft is airborne from stick activity and
tilt, not from throttle or airspeed. With the sticks centered and the
aircraft within about 26° of level, it is treated as **landed**, and the
correction is cut to about a quarter (see
[On the bench](#on-the-bench)). A level, hands-off aircraft in
Attitude Hold, or in Angle mode, therefore holds with much less authority
than one being flown. It returns to full authority as soon as you move a
stick, or the tilt passes about 37°. Keep this in mind when you tune the
Gain: judge it with a stick touched, not with hands off. The same applies
to Angle mode.
