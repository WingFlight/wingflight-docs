# Upgrading to DAMPED (snapshot 0.0.47)

Snapshot **0.0.47** (MSP API **22.17**) changes how the model flies and how
it is trimmed. If your model was set up on snapshot **0.0.46 or earlier**,
read this page before you flash, and **change your radio before you fly**.

## RATE mode removed

!!! warning "Do you fly RATE? Read this before you update"

    Firmware newer than 0.0.47 has no RATE mode. **A model that was flown in
    RATE flies DAMPED after the update**: the stick moves the surfaces through
    the throws, and the gyro only damps.

- **The RATE switch is cleared**, and so are mode conditions linked to it.
  Other modes keep their switches.
- **Set the throws before you fly.** On the
  [Rates](../configurator/tabs/rates.md#throws) tab, the **Throw** now decides
  how far full stick moves each surface. A 3D model usually needs more than the
  defaults.
- **Trim Capture is still available.** The radio's trims still move the
  surfaces in DAMPED and MANUAL, but ANGLE, ATT HOLD and the thrust vector loop
  read an offset trim as stick input. Trim the model mechanically where you
  can, or use [Trim Capture](../flight-modes/trim-capture.md) to record the
  radio trim as a surface offset. Don't widen the stick deadbands instead:
  they would also remove the trim in DAMPED and MANUAL.
- **For more hold than DAMPED gives**, consider the
  [DAMPED lock](../flight-modes/base-mode.md#damped-lock) or
  [Attitude Hold](../flight-modes/atthold.md). This also applies to
  [bidirectional (4D)](../flight-modes/reverse-flight.md) models, which used
  RATE to hold the attitude.
- **Backups.** The Configurator leaves the removed RATE lines out when it
  restores a backup. In a backup you paste yourself, delete them first: see
  [Backup & Restore](backup-and-restore.md#via-the-cli).
- **The [Tune Advisor](../ethos-suite/tune-advisor.md) now measures DAMPED.**
  Flights it saved in RATE are not used.

The rest of this page is for models set up on 0.0.46 or earlier.

## What changed

| Up to 0.0.46 | From 0.0.47 |
|---|---|
| Always in rate mode: the stick commanded a rotation rate | **DAMPED**: the stick moves the surface through the throw and the gyro only damps. See [DAMPED](../flight-modes/base-mode.md) |
| TRADITIONAL mode (box 65) | Retired. Fly DAMPED |
| Servo trims saved on the flight controller, stepped with the radio's trim buttons on a spare channel (Servo Trim adjustments) | **Removed.** The radio's own trims on the main mix move the surfaces, as on a model without a stabilizer. |
| AUTO TRIM mode | Replaced by [Trim Capture](../flight-modes/trim-capture.md) (same switch slot, box 60) |
| Rates with Rate, Expo and Shape; F gain 0-1000 | One Throw and one Expo per axis; F is a 0-200% feedforward match. See [Rates](../configurator/tabs/rates.md) |

Use the Configurator and the Lua suites from the same snapshot as the
firmware. An older client does not know MSP API 22.17.

## 1. Back up and flash

Flash with the Configurator's [Firmware Flasher](flashing-the-firmware.md),
and leave its **Backup** step on. Save the backup to a file as well.

## 2. Restore the backup

On the **Restore** step the Configurator translates a backup from 0.0.46 or
earlier (see [Backup & Restore](backup-and-restore.md) for what it changes):

- the base mode is set to DAMPED and the TRADITIONAL switch is dropped;
- Shape and Expo are folded into the one Expo, throws are set from the old
  full-stick travel and the F gain is converted;
- **saved servo trims are moved into the servo centers**, so the surfaces
  start where you had them trimmed;
- the Servo Trim adjustments are removed.

The Restore step shows a red radio checklist. **Restore Now** stays disabled
until you tick *I will make these changes on my radio before flying*. The
checklist is shown again when the update finishes. Loading an old backup on
the CLI tab shows the same checklist.

Don't paste an old backup into the CLI by hand: that skips the translation.

## 3. Change your radio

On 0.0.46 and earlier, the flight controller kept its own servo trim. The
radio was set up with the **Trim** option off in the aileron, elevator and
rudder mixes, and a **TRIM** free mix sent the trim buttons to a spare
channel. The Setup Wizard's *Trim buttons on one channel* option set this up.

That trim no longer exists. Until you change the radio, **the trim buttons do
nothing**. Do these steps in order:

1. **Delete the TRIM mix.** Remove the free mix (and any other mix lines)
   that sent the trim buttons to the spare channel. Free the channel if
   nothing else uses it.
2. **Set every trim to zero.** While Trim was off in the main mixes, the
   trim buttons still moved the radio's trim values. A trim left off centre
   would move the surface as soon as you turn Trim back on. Your old trim is
   already in the servo centers (step 2 above), so start from zero.
3. **Turn Trim back on in the main mixes.** In the **Ailerons**,
   **Elevator** and **Rudder** mixes, switch **Trim** on again. In Ethos it
   is the mix's *Trim* setting; in EdgeTX and OpenTX it is the mixer line's
   *Trim* option. If you turned the trims off anywhere else, for example in
   the flight modes, undo that too. Keep the trims enabled under
   **Model → Trims**.
4. **Check on the bench**, props off. In MANUAL or DAMPED, each trim click
   must move its surface, the right way. With the trims at zero, the
   surfaces must sit where they did before the update.

Leave the roll, pitch and yaw channels linear: 100% weight, no dual rates,
expo or curves. Expo and throws are set on the flight controller.

## 4. Check the setup

- **Rates tab**: check the **Throw** for each axis. It is the full-stick
  surface travel in DAMPED and MANUAL. Check **Expo**, which shapes the
  throw.
- **Modes tab**: TRADITIONAL is gone and TRIM CAPTURE replaces AUTO TRIM. DAMPED
  needs no switch.
- **Profiles tab**: check the gyro authority and the F gain.
- Check every other tab too: the translation is a best fit, not an exact
  copy.

Setting the model up again with the [Setup Wizard](aircraft-setup.md) is the
safer route if the backup is old or heavily changed.

## 5. First flight

1. Take off in **DAMPED**. Trim the model with the radio's trim buttons
   until it flies straight.
2. If you fly ANGLE, ATT HOLD or a GPS mode, capture the trim: in DAMPED or
   MANUAL, with the sticks still, hold **TRIM CAPTURE** on for about 2 seconds.
   See [Trim Capture](../flight-modes/trim-capture.md). Without it, those
   modes read the radio trim as a stick command.
