# Profiles

The Profiles tab manages PID tuning profiles -- the actual stabilization
gains that control how tightly the flight controller holds your commanded
attitude.

![Profiles tab](../../assets/images/configurator-profiles.png)

Multiple profiles can be configured and switched between in flight (via an
[Modes](auxiliary.md) mode mapping), which is useful for having distinct
tunes for, e.g., calm cruising versus aggressive 3D/aerobatic flight on the
same airframe.

## PID Gains

The PID Gains table holds the actual per-axis P, I, D, F (Feedforward), and B
(Boost) terms -- the static tune itself, as distinct from Master Gain below,
which scales it live rather than editing it directly.

In [DAMPED](../../flight-modes/base-mode.md), the base mode, only P and D act,
and only to damp rotation. I acts in the modes that hold or level the model
([Attitude Hold](../../flight-modes/atthold.md),
[Trainer](../../flight-modes/trainer.md) at its limit, ANGLE, failsafe and the
GPS modes), and F and B only in those that level it.

Most people tune by feel in the air, not by reasoning about control theory,
so here's what each one is actually doing to the way the plane flies rather
than a textbook definition:

- **P** is how locked-in the plane feels to your stick and to gusts. Too
  little and it's floppy/mushy -- slow to respond, wanders off your line.
  Too much and it gets nervous: a fast buzz or bounce-back right after a
  sharp input.
- **I** is what holds a turn, a knife-edge, or a heading exactly, rather than
  approximately. Too little and it slowly bleeds off the line in wind or if
  the CG's slightly off. Too much and it wallows -- a slow wandering
  oscillation, or the plane keeps rotating a beat after you've already
  centered the stick.
- **D** is the shock absorber: it stops P's correction from overshooting and
  soaks up a gust before it upsets the plane. Too little and inputs
  overshoot, and gusts knock the plane around more than they should. Too
  much and servos start to growl, buzz, or run hot -- D is by far the most
  noise-sensitive term, so if you're chasing heat/buzzing here, check
  [Gyro](gyro.md) filtering first.
- **F** is the feedforward match. In ANGLE it makes stick input feel instant
  instead of rubbery -- it pushes toward where you're asking the plane to go
  the moment you move the stick, rather than waiting for it to fall behind
  first. See [F and the base mode](#f-and-the-base-mode). Too little feels
  delayed, and the plane keeps rotating briefly after you let go of the
  stick. Too much snaps past where you wanted and kicks back
  ("strikeback") as the stick returns to center.
- **B** is a finishing touch on top of F, reacting to how *fast* you move
  the stick rather than how far. Too little and quick flicks feel
  soft/rounded; too much and quick flicks get twitchy, sharing D's noise
  sensitivity. B acts in ANGLE only, on roll and pitch.

### F and the base mode

F now means the feedforward match in percent, from **0 to 200%** (default
**65**). Stored F values are kept and read as percent; a value above 200 is
clamped when the flight controller starts. The range applies in the
Configurator, the CLI, the Lua scripts and in-flight adjustments. Thrust
Vector F gains have their own range and meaning.

F acts on roll and pitch in **ANGLE** and the modes that level with it
(failsafe and the GPS modes): at F = 100 the feedforward alone gives the throw
when the model is asked to turn as fast as these modes allow, and P and I only
correct what is left. This is why the 0% minimum is safe: in DAMPED and MANUAL the stick
reaches the surface through the **throw**, not through F.

In **DAMPED** (the base mode) and **MANUAL**, the stick moves the
surface through the per-axis throw and the shared axis expo on the
[Rates](rates.md) tab. P, D, F, the master gain and gain curves do not change
that travel. DAMPED adds the gyro's damping (P on the
gyro plus D, capped by [gyro authority](#axis-feel)) and has no I; MANUAL is
the same stick path with no gyro at all. See
[DAMPED](../../flight-modes/base-mode.md) and
[Passthrough and Manual](../../flight-modes/setup-gyro-off.md). Set each
servo's full travel in
[PASSTHROUGH](../../flight-modes/setup-gyro-off.md#passthrough-set-your-throws-here)
first, then choose the axis throws.

### Quick troubleshooting

| What you're seeing in the air | Try |
|---|---|
| Floaty/mushy, wanders off your line | Raise P |
| Bounces or buzzes right after a sharp stick input | Lower P (or raise D) |
| Overshoots a gust or fast input before settling | Raise D |
| Servos growl, buzz, or run hot | Lower D, check [Gyro](gyro.md) filtering |
| Stick input feels laggy or rubbery | Check the [throws](rates.md#throws) in DAMPED/MANUAL; raise F in ANGLE |
| Keeps drifting/rotating a moment after you center the stick | Lower I; if it's only on quick inputs, raise F instead |
| Feels too locked in, pushes back after a manoeuvre (3D) | Shorten [I-Term Decay](#i-term-decay) |
| Wanders with gusts, doesn't feel pinned | Lengthen [I-Term Decay](#i-term-decay) |
| Heading wanders in knife-edge or hover | Lengthen yaw [I-Term Decay](#i-term-decay) only |
| Bounces back at the end of a roll or loop | Raise [I-Term Relax](#i-term-relax) on that axis |
| Sustained rolls or loops lose rate or drift off line | Lower [I-Term Relax](#i-term-relax) on that axis |
| Snaps past the input and kicks back as you release the stick | Lower F |
| Quick flicks feel twitchy/nervous | Lower B |
| Quick flicks feel soft, no snap | Raise B |

Master Gain and its curve (below) scale P, I, and D together as one
percentage -- F (Feedforward) and Boost are tuned independently per-axis
and aren't affected by Gain.

### Why these defaults

Out of the box:

| | P | I | D | F | B |
|---|---|---|---|---|---|
| Roll | 105 | 45 | 0 | 65 | 35 |
| Pitch | 105 | 45 | 0 | 65 | 35 |
| Yaw | 190 | 45 | 0 | 65 | 35 |

The standout choice is **D = 0 on every axis**. A fixed-wing control
surface doesn't live in a particularly noisy, high-vibration environment,
so the default tune leans on Feedforward (F = 65 and B = 35 out of the
box) for a responsive, instant-feeling stick rather than
D-driven damping. Add D deliberately if a specific airframe overshoots or
wallows in gusts -- and check [Gyro](gyro.md) filtering first, since D is
the term most likely to expose noise once it's non-zero.

I is also deliberately kept below P (45 vs. 105-190) -- don't
read that gap as I being "weak." I isn't left to accumulate freely the way
a raw integrator would: [I-Term Decay](#i-term-decay) (0.60 s by default) continuously
bleeds accumulated I-term error back off, capped by an I-Term Decay Max
Rate (35°/s), and [I-Term Relax](#i-term-relax) (5, level 22°/s by default)
specifically suppresses I buildup while the stick is moving quickly, to
avoid bounce-back at the end of a roll or other fast maneuver. Because
something else is actively managing decay, a small I gain is enough to
hold a steady bias (wind, a CG offset) -- pushing I up to "match" P instead
just reintroduces the slow wallowing oscillation the I-Term Decay and Relax defaults
are there to avoid.

Yaw runs a bit hotter than Roll/Pitch (P 190 vs. 105) since
rudder authority and yaw stability vary more from airframe to airframe than
aileron/elevator response typically does.

F and B are split 65 / 35 to cut bounce-back at the end of a roll or loop.
They act in ANGLE and the modes that level with it: F gives the steady part of
the surface movement, while B only acts while the stick is
moving. B kicks the surface when the stick starts to move and kicks it the
other way when the stick comes back to centre, which stops the rotation
crisply. If the stick feels sluggish in ANGLE, raise F; if starts and stops
feel too sharp, lower B.

In DAMPED and MANUAL, F does not set the stick's travel: the throws on the
[Rates](rates.md#throws) tab do. See [F and the base mode](#f-and-the-base-mode).

Flight Feel's Gain defaults to 100% (no scaling) with no curve on every axis,
and the Throttle and Speed rows likewise default to 100% with no curve -- so the PID
Gains table above is exactly what flies until you deliberately assign a
curve or an Adjustments knob.

## Flight Feel

Flight Feel is where to start tuning. The columns use their real names, one
value per axis, and the guide to the right of the table says in plain
language what each one does and which way to turn it:

| Column | What it changes | Raise it if... | Lower it if... |
|---|---|---|---|
| **Master Gain** [%] | How hard the axis pushes back against a disturbance | It feels soft or wanders | It oscillates or buzzes |
| **I-Term Decay** [s] | How long the axis holds on to a correction after a gust | It doesn't feel pinned | It feels too locked in or pushes back after a manoeuvre |
| **I-Term Relax** (1-10) | How strongly a fast roll or loop is stopped from bouncing back | It bounces back when you centre the stick | Long, sustained rolls or loops lose rate |
| **DAMPED Lock** [%] (one value, see [DAMPED Lock](#damped-lock)) | How firmly DAMPED holds the attitude against gusts | Gusts still move the model | It feels stiff |

The PID Gains table above is for detailed tuning; most pilots only need
Flight Feel. Every column is also an [Adjustments](adjustments.md) function,
so you can sweep it on a knob in the air -- a column under live adjustment
shows the value being commanded.

### Master Gain

Master Gain sets one overall gain per axis (Roll, Pitch, Yaw) that scales the P, I
and D terms of that axis together -- F (Feedforward) and Boost stay at their
configured values. It runs from 0% to 300% (default 100%); 0% turns the
stabilizer off on that axis. Snapshots up to 0.0.46 stopped at 200%, and
earlier firmware allowed up to 1000%: a value above 300% is brought down to
300% on update. A gain knob from the Setup Wizard covers 0-180%, centre 90%
(0-150%, centre 75% before 0.0.47; a knob set up then keeps that range until
you run the Gain and lock step again or change it on the
[Adjustments](adjustments.md) tab). A gain curve can optionally shape it by stick position,
so gain tapers in or out as the stick moves away from centre -- see
[Gain Curves](#gain-curves). A **CURVE** badge on Master Gain shows when one is
shaping that axis.

The **Throttle** row scales all three axes' P, D, F and Boost with throttle
instead: surfaces in prop wash gain authority as throttle rises, so it is
usually used to reduce gain at high throttle. Because F is included, it also
keeps the roll and pitch rate you get for a given stick the same at any
throttle, not just the damping. Its gain curve, if any, is evaluated on
throttle.

To tune it, first set F so the model rolls at the commanded rate at low
throttle. Then log a few rolls at high throttle and set the curve's
high-throttle point to low-throttle rate ÷ high-throttle rate. For example,
if the model rolls 1.7× faster at full throttle, set about 60%.

Throttle and Speed together never scale the gains below 25%, so no curve can
leave the surfaces without throw. MANUAL mode is not attenuated.

### Speed (GPS speed attenuation)

The **Speed** row scales P, D, F and Boost on all three axes with GPS speed, on top of
the Throttle row. Control surfaces get more effective as speed rises, so a
tune that is right at cruise can wobble in a fast dive -- often with the
throttle closed, where the Throttle row can't help. Speed reduces gain as
the model goes faster.

It needs a GPS with a fix, and it does nothing until a **Speed** curve is
assigned in [Gain Curves](#gain-curves). The row, and the Speed curve and
range in Gain Curves, only appear when GPS is active (see
[When GPS is active](gps.md#when-gps-is-active)) and with firmware that
supports it (MSP API 22.10 or later).

- **Gain** (25-200%, default 100%) scales the whole curve.
- The curve's X axis runs from 0 to the **speed curve range** (10-600 km/h,
  default 150), the km/h value beside the Speed curve in the Gain Curves
  panel. Faster than that uses the curve's last point.
- Speed is 3D speed when the GPS reports it (u-blox), so vertical dives
  count; otherwise ground speed. It is smoothed, so gain follows speed with
  a short delay rather than in steps.
- If the GPS fix is lost, gain holds for 3 seconds, then eases back to 100%
  over a couple of seconds. When Speed engages (first fix, fix regained,
  profile change) it also eases in rather than jumping.

GPS speed is speed over the ground, not airspeed: flying into a strong wind
reads slower than the air speed over the surfaces, and downwind reads
faster. Leave some margin in the curve.

A typical start: a curve that stays at 100% up to your cruise speed and
falls to 60-70% at your fastest dive speed, with the speed curve range set a
little above that dive speed. The Effective PID Gains preview shows the
current Throttle and Speed attenuation on the bench; to see it in flight,
log `debug_mode = GAIN_ATTEN` with [Blackbox](blackbox.md).

### DAMPED Lock

The **DAMPED Lock [%]** row, under the Throttle and Speed rows, holds the
attitude in DAMPED, so a gust is pushed back instead of only damped, while
the radio trim still sets where the model flies hands-off. 0 is off, plain
DAMPED; higher holds the attitude harder. Raise it if gusts still move the
model; lower it if the model feels stiff. See
[DAMPED lock](../../flight-modes/base-mode.md#damped-lock) for how it works
and how to tune it. The row is shown only with firmware that has the lock.

In Expert Mode three more rows sit below it:

| Row | Range | Default | What it does |
|---|---|---|---|
| **DAMPED Lock [%]** | 0-100 | 0 | Lock strength |
| **Leak time** | 0.5-25 s | 3 s | How fast the held attitude lets go towards the model. Shorter lets the radio trim take over sooner |
| **Deadband** | 0-100 % | 5 | Stick deflection inside which the lock has full strength |
| **Relax time** | 10-2500 ms | 200 ms | How fast existing error clears at full stick |

DAMPED Lock belongs to the active PID profile and cannot be saved while the
model is armed. The **DAMPED Lock** adjustment (function 126, in the Stability
group on the [Adjustments](adjustments.md) tab) changes the live strength without editing
the profile. A mapped knob sets strength directly from 0% to 100%,
even when this setting is zero. On [firmware 0.0.47](../../flight-modes/base-mode.md#damped-lock), centre selects the saved strength. **Live** reports the effective percentage before ground scaling.
Master Gain does not affect the lock.

### Gain Curves

Gain curves are an advanced shaping tool, so they are assigned in the
**Gain Curves** panel, which appears in Expert Mode, rather than in Flight
Feel. Pick a curve slot for Roll, Pitch, Yaw, Throttle and Speed; the Speed
line also holds the curve's range in km/h, and hovering it explains both. The shapes
themselves are edited on the [Curves](curves.md) tab. "-" means no curve,
so Master Gain applies as set. Whenever a curve is assigned, the Master Gain cell in
Flight Feel shows a **CURVE** badge, with the curve number in its tooltip,
so the shaping is visible even outside Expert Mode.

### I-Term Decay

I-Term Decay is the other half of how "locked" each axis feels. Master Gain
sets how hard the axis pushes back against a disturbance; I-Term Decay sets
how long it holds on to that correction before letting it go.

Anything faster than the I-Term Decay time (a gust, a bump, a wobble) is fully
corrected, and the model returns to where it was. Anything slower (a slow
drift, a trim offset, the attitude you've just flown into) is let go, so the
model never pulls you back towards where you were a few seconds ago.

| I-Term Decay | Feel |
|---|---|
| 0.10-0.30 s | Free. Close to a plain rate gyro; suits 3D flying. |
| 0.40-0.60 s | Locked but flyable. 0.60 s is the default. |
| 0.70-1.00 s | Very locked. Starts to hold trim errors and can push back at the end of a manoeuvre. |

The range is 0.01-1.00 s in 0.01 s steps. Longer than that would feel like
attitude hold, which is what [Attitude Hold](../../flight-modes/atthold.md)
is for. Axes don't have to match. Yaw is the one most worth setting apart:
a longer yaw I-Term Decay holds rudder lock in knife-edge and hover, while a shorter
roll I-Term Decay keeps rolls free.

I-Term Decay and I gain overlap: under a steady load, a longer I-Term Decay holds more I,
much as a higher I gain would. Set I gain for how firmly a gust is
corrected, then use I-Term Decay for how long the correction lasts. The ANGLE
and ATT HOLD modes manage this themselves while they are
holding, and DAMPED has no I-term, so I-Term Decay has no effect there.

In the CLI this is `iterm_decay_time`.
Its maximum bleed rate, I-Term Decay Max Rate (35°/s), stays under PID
Settings in Expert Mode; leave it at the default.

### I-Term Relax

While the stick is moving quickly, I-Term Relax stops the I-term
building up from your own input, so the model doesn't bounce back at the end
of a roll, loop or snap. I-Term Decay deals with what the model remembers after a
manoeuvre; I-Term Relax stops it collecting the manoeuvre in the
first place.

It is a score from 1 to 10, default 5. **Higher means more relax, so less bounce-back**;
lower keeps more hold through long, sustained rolls and loops. Most
airframes end up between 5 and 9. If the model bounces back at the end of a
manoeuvre, raise it on that axis a step at a time.

It is always on for roll, pitch and yaw. Technically it sets the I-term
relax filter cutoff (`bounceback` in the CLI), from 50 Hz at 1 to 3 Hz at 10,
with 5 = 10 Hz. The relax **level** (default 22°/s, lower = stronger) is
under PID Settings in Expert Mode; leave it at the default unless
I-Term Relax alone doesn't remove the bounce-back.

## Axis feel

Axis feel holds the per-axis damping and I-term limits for the active PID
profile. It needs firmware with MSP API 22.17. See
[DAMPED](../../flight-modes/base-mode.md) for how the base mode uses
them.

| Column | Range | Default | What it does |
|---|---|---|---|
| **Gyro authority [%]** | 5-100 | 40 | Cap on the P and D terms in DAMPED, as a percentage of full surface travel. 100 leaves them uncapped; lower values let the aircraft rotate more freely with the gyro only damping. |
| **DAMPED stick rate [°/s]** | 0-2000 | 0 | How fast this axis turns at full stick in DAMPED. The gyro and the DAMPED lock leave a steady rotation with the stick alone up to this rate. 0 is off: all rotation is damped. Shown on firmware that has it. See [DAMPED stick rate](../../flight-modes/base-mode.md#damped-stick-rate) for how to set it. |
| **I-term stick limit [%]** | 0-100 | 0 | Stick deflection beyond which I stops building. DAMPED has no I, so it only matters while ATT HOLD holds or TRAINER limits the axis. Accumulation fades out from half the limit and stops at the limit; 0 turns it off. I already held stays and decays normally. Ignored on roll and pitch while a leveling mode shapes the axis. |

Axis feel belongs to the active PID profile. Saving changes here is refused
while the model is armed, like the base mode settings.

## Trainer (angle limits)

**Trainer (angle limits)** exposes Trainer gain and independent bank/pitch
limits with API 22.4 firmware (bank 10–90°, pitch 10–75°). Older firmware
shows a single shared limit. Save a TRAINER assignment in
[Modes](auxiliary.md) to show this panel. Expert Mode is not required.
See [Trainer Mode](../../flight-modes/trainer.md) for how the limits affect flight.

## Flight-mode settings

ANGLE, TRAINER and ATT HOLD each have their own panel.
These panels are available in both basic and Expert Mode, and appear only for
modes with a saved switch range or linked-mode assignment. Visibility follows
the configuration, not the current position of the transmitter switch.

ANGLE provides leveling gain, damping and independent bank/pitch limits.

- **Angle Mode leveling gain** sets how hard the model is driven toward the
  stick angle: degrees per second of rotation per degree of error, ×10.
- **Angle Mode damping** (0–100%, default 25) takes that percentage of the
  measured roll and pitch rate off the leveling command, so the model settles
  on the target angle with less overshoot. It acts through the rate PID's
  feedforward, so it follows the rest of the tune. Higher values level more
  slowly; 0 turns it off. It needs firmware with MSP API 22.13 or later.

Angle mode limits how fast it turns the model on roll and pitch
(see [the CLI reference](../../reference/cli-reference.md#angle-turn-rate)). When Angle mode, failsafe or a GPS mode takes over, the
target starts at the model's current attitude and moves toward the stick angle
at that same rate, so the model rolls level smoothly instead of snapping.

[Attitude Hold](../../flight-modes/atthold.md) has its own Gain, Deadband and
Max Rate. See each mode's page for what these settings do.
