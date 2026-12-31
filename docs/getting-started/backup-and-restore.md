# Backup & Restore

Back up your configuration before flashing new firmware, before major tuning
changes, and periodically once you have a working setup.

## From the Configurator

The **Firmware Flasher** wizard has backup and restore built in, and this
is the easiest route around a firmware update:

- On the **Backup** step (before flashing) you can capture your settings
  from the connected board over the CLI. The backup type defaults to
  **Dump** (the complete configuration) rather than Diff. A Diff backup
  starts by replaying the board's defaults, which on current firmware can
  produce a spurious parse error in the CLI output, so a full dump is the
  more dependable choice. **Diff** is still selectable, and you can turn
  the backup off entirely.
- The backup is held in memory and offered for restore on the **Restore**
  step once the new firmware boots, so you don't have to do anything by
  hand. Saving a copy to a file is optional but recommended in case
  something goes wrong.
- If the board isn't currently running WingFlight, the backup is still
  captured and saveable, but it isn't offered for automatic restore --
  another firmware's settings aren't guaranteed to carry over.
- A backup made before MSP API 22.17 (the DAMPED base mode) is translated
  when restored. Base mode is forced to the new default **DAMPED**
  (`rate_default` is removed from the settings, and a `rate_default` line in
  any backup is stripped). An old
  TRADITIONAL switch assignment (box 65) is dropped. Shape and Expo are
  folded into the shared cubic Expo, throws are set from the old full-stick
  travel, old F gains are converted to the 0-200% feedforward match, and
  saved servo trims are folded into the servo centers. If the backup had a
  TRADITIONAL switch, gyro authority is set to 100%; otherwise it stays at
  the default 40%. Removed Shape and servo-trim adjustments are dropped. The
  Expo shape, the profile pairing and the forced DAMPED base mode are
  approximations, so double-check every setting before flying.
- The radio needs changing too: the trim buttons no longer reach the flight
  controller on a spare channel, and the trims go back on the main mix. The
  Restore step lists the radio changes and waits until you confirm them. See
  [Upgrading to DAMPED](upgrading-to-damped.md#3-change-your-radio).
- The Firmware Flasher shows this warning as a large red box before restoring
  and again when the update finishes. In the CLI tab, loading a backup made
  on older firmware, or one that still contains the removed `rate_default`
  setting, shows the same warning before it is replayed.
- Lines for the removed RATE mode are left out when a backup is restored: the
  `aux` lines of box 66 and `roll_rate_mode`, `pitch_rate_mode` and
  `yaw_rate_mode`. Trim Capture lines (box 60 and `trim_capture_*`) are
  current and kept. See
  [RATE mode removed](upgrading-to-damped.md#rate-mode-removed).
- If you replay a backup made before the 24-servo firmware (MSP API 22.16)
  by hand, it restores servos 1-8 with their settings, apart from the
  per-servo Rate, which no longer exists. Its lines for servo 9 and above are
  left out: they were bus servos, numbered 8 higher than the bus channel they
  drove. After the restore:
    - Set those servos up again on the
      [Servos](../configurator/tabs/servos.md#bus-servos) tab, and recreate
      the mixer rules that drove them on the
      [Mixer](../configurator/tabs/mixer.md) tab. Check that each surface
      moves the right way before flying.
    - Set the [PWM update rate](../configurator/tabs/servos.md#pwm-update-rate)
      if the servos ran faster than 50 Hz before: the backup doesn't carry
      it, so they run at 50 Hz until it is changed.
- Backup and restore need a normal serial connection; a board flashed over
  DFU alone can't be backed up this way. If the connection drops after the
  board reboots mid-restore, the wizard retries and offers a **Select Port**
  option to reconnect.

You can also save a `dump`/`diff` snapshot to a file from the CLI tab at
any time.

## Via the CLI

The most portable backup is a CLI dump:

```
diff all
```

This prints only the settings that differ from firmware defaults --
compact, and easy to review by eye. To capture a complete configuration
regardless of defaults, use:

```
dump all
```

Save the output to a text file. To restore, paste the same commands back
into the CLI followed by `save`.

!!! warning "Backups from before MSP API 22.17"
    The Configurator translates a backup made before MSP API 22.17 when you
    restore it from the Firmware Flasher or load it on the CLI tab. Pasting
    one straight into the CLI by hand does not translate it: base mode is
    forced to DAMPED, the retired TRADITIONAL switch is dropped, and flight
    modes, throws, axis feel and F gain changed, so the model will probably
    fly wrong. Even after the Configurator's translation, check every setting
    before flying; setting the model up again with the Setup Wizard is safer.
    The radio's trim set-up has to change as well. See
    [Upgrading to DAMPED](upgrading-to-damped.md) and
    [DAMPED](../flight-modes/base-mode.md).

!!! warning "Backups with RATE mode"
    Current firmware has no RATE mode. Before pasting a backup by hand, delete
    its `aux` lines for box 66 (also when it is the linked mode, the last number
    on the line), and the `rate_default` and `*_rate_mode` settings. Left in,
    each gives a CLI error; an `aux` line like that clears its slot. Trim
    Capture (box 60 and `trim_capture_*`) is current and is kept.

!!! warning "Backups from before MSP API 22.16"
    Don't paste a backup made before MSP API 22.16 back unchanged either. Its
    `servo` and `mixer rule` lines for servo 9 and above use the old
    numbering and would set up a different servo. Leave those lines out and
    set those servos up again by hand; see the
    [CLI reference](../reference/cli-reference.md#servos).

!!! tip
    A `diff all` backup is the most useful format for sharing a tune with
    someone else or asking for tuning help, since it only shows what you've
    actually changed.
