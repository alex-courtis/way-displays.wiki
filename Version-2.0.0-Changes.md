Work in progress, DRAFT

<!-- 
https://github.com/jonschlinkert/markdown-toc
markdown-toc --maxdepth=3 -i Version-2.0.0-Changes.md
-->

<!-- toc -->

- [Breaking Changes](#breaking-changes)
  * [Packagers: libyaml Replaces yaml-cpp](#packagers-libyaml-replaces-yaml-cpp)
  * [IPC](#ipc)
- [Documentation Additions](#documentation-additions)
- [`cfg.yaml` Schema Changes](#cfgyaml-schema-changes)
  * [`NAME_DESC` Arrays Replaced With Keyed Maps](#name_desc-arrays-replaced-with-keyed-maps)
  * [`LAPTOP_DISPLAY_PREFIX` Replaced With `DISABLED` Condition](#laptop_display_prefix-replaced-with-disabled-condition)
  * [`MAX_PREFERRED_REFRESH` Moved To `MODE`](#max_preferred_refresh-moved-to-mode)
  * [Compact YAML Formatting](#compact-yaml-formatting)
- [Additional Features](#additional-features)
  * [`--reapply`](#--reapply)
  * [`--list`](#--list)
  * [`SCALE_ROUND_TO` and `SCALE_ROUND_STRATEGY`](#scale_round_to-and-scale_round_strategy)
  * [Additional DISABLED CLI Features](#additional-disabled-cli-features)
  * [Verbose `DISABLED` Conditions](#verbose-disabled-conditions)
  * [`LAPTOP_LID_MONITOR`](#laptop_lid_monitor)
  * [`LID` Condition](#lid-condition)
  * [AUTO_SCALE_DPI](#auto_scale_dpi)
  * [Coloured Logs](#coloured-logs)
- [WIP](#wip)
  * [Warnings on invalid cfg.yaml entries](#warnings-on-invalid-cfgyaml-entries)

<!-- tocstop -->

# Breaking Changes

## Packagers: libyaml Replaces yaml-cpp

way-displays has been migrated from the [libyaml](https://github.com/yaml/libyaml) parser and emitter, replacing [yaml-cpp](https://github.com/jbeder/yaml-cpp)

Package maintainers will need to change the dependency.

The libyaml dependency will need to be installed when building, see [CONTRIBUTING.md](https://github.com/alex-courtis/way-displays/blob/master/CONTRIBUTING.md)

## IPC

Head `MODES_FAILED` is a new array with failed modes, which are no longer present in `MODES`.

Mode `PREFERRED` has been removed and replaced with the new `MODE_PREFERRED` map in head.

# Documentation Additions

New man page available: [`man 5 way-displays`](https://github.com/alex-courtis/way-displays/blob/master/doc/way-displays.5.md) for `cfg.yaml` config file reference.

Existing man page updated and available online: [`man way-displays`](https://github.com/alex-courtis/way-displays/blob/master/doc/way-displays.1.md) for server and CLI details.

# `cfg.yaml` Schema Changes

These are non-breaking change however compatibility will be removed in version 3.0

Please  `way-displays --write`  to upgrade your `cfg.yaml`

See [schema](https://raw.githubusercontent.com/alex-courtis/way-displays/refs/heads/master/schema/cfg-2.0.0.yaml) and example [cfg.yaml](https://raw.githubusercontent.com/alex-courtis/way-displays/refs/heads/master/examples/cfg.yaml)

## `NAME_DESC` Arrays Replaced With Keyed Maps

This affects: `DISABLED`, `MODE`, `SCALE` and `TRANSFORM`

e.g.

```yaml
  SCALE:
  - NAME_DESC: DP-2
    SCALE: 1.5
```

is now expressed as

```yaml
  SCALE:
    'DP-2': 1.5
```

## `LAPTOP_DISPLAY_PREFIX` Replaced With `DISABLED` Condition

A default condition is now used to disable laptop display on lid closed:

```yaml
DISABLED:
  '!^eDP-[0-9]':
    IF:
    - LID: CLOSED
```

If `LAPTOP_DISPLAY_PREFIX` is present it will be migrated e.g.

```yaml
LAPTOP_DISPLAY_PREFIX: mDP
```

will be relpaced with
```yaml
DISABLED:
  '!^mDP':
    IF:
    - LID: CLOSED
```

The active lid condition will be printed when present or activated e.g.
```

Active configuration:
  ...
  Disabled:
    !^eDP-[0-9]
      IF
        lid closed
```

## `MAX_PREFERRED_REFRESH` Moved To `MODE`

This has been moved to a boolean in `MODE`

e.g.
```yaml
MAX_PREFERRED_REFRESH:
- DP-7
```

is now expressed as

```yaml
MODE:
  DP-7:
    MAX_PREFERRED_REFRESH: TRUE
```

## Compact YAML Formatting

When writing `cfg.yaml` via `way-displays --write`, compact sequence indentation is used e.g.

```yaml
ORDER:
- XG349C
- M28U
```

is used instead of 
```yaml
ORDER:
  - XG349C
  - M28U
```

Other sequence indentations are still supported when reading.

# Additional Features

## `--reapply`

Attempt to reapply when the displays are in an inconsistent or incorrect state.

Disables all displays, clears current/failed mode and enables according to config.

Example logs:

```
Reapply:
  DP-7:
    1: Clear current mode
    2: Disable
    3: Clear failed modes:
      3440x1440@60Hz (59,999mHz) (preferred)
      3840x2160@30Hz (30,000mHz)
      3840x2160@30Hz (29,970mHz)
    4: Enable according to config
  eDP-1:
    1: Clear current mode
    2: Disable
    3: Enable with mode:
      2256x1504@60Hz (59,999mHz) (preferred)
```

## `--list`

Briefly show a list of connected displays:
- Name/description
- Scale
- VRR
- Width, height, refresh
- Disabled

e.g.

```
BOE 0x0BCA (eDP-1)                                             disabled
GIGA-BYTE TECHNOLOGY CO., LTD. Gigabyte M32Q 0x0000064C (DP-2) 1.000 VRR  2560 x 1440 @ 165 Hz
```

## `SCALE_ROUND_TO` and `SCALE_ROUND_STRATEGY`

`SCALE_ROUND_TO` directs scale to be rounded to the nearest `0.125` (default), `0.25`, `0.5` or `1`

Rounding is controlled via `SCALE_ROUND_STRATEGY` of `NEAREST` (default), `UP` or `DOWN`

## Additional DISABLED CLI Features

`way-displays --toggle DISABLED <my display>` functions in all cases, not just the conditionally disabled cases.

`--enable` and `--disable` now temporarily toggle conditionally disabled displays, as per existing `--toggle` functionality.

`--enable` and `--disable` are not applied when they would clash with an inactive conditional disable.

## Verbose `DISABLED` Conditions

Any conditional `DISABLED` will be printed whenever appropriate e.g.
```
way-displays -t disabled 'edp-1'

Applying eDP-1 DISABLED override of conditions:
    !^eDP-[0-9]
      IF
        DP-7 plugged AND HDMI-1 plugged
          OR
        lid closed
```

A briefer message will be displayed in callback messages e.g.

```
BOE 0x0BCA (eDP-1)
  disabled: HDMI-A plugged
```

## `LAPTOP_LID_MONITOR`

When false, this disables all laptop lid detection.

A log explaining this setting occurs on libinput permission failure.

## `LID` Condition

New DISABLED condition for laptop lid: `CLOSED`, `OPEN` or `NOT_PRESENT` e.g.

eDP-1 will be disabled when:
- lid is closed  OR 
- HDMI-2 is plugged AND lid is open

```yaml
DISABLED:
  'eDP-1':
    IF:
    - LID: CLOSED
    - PLUGGED:
      - 'HDMI-2'
      LID: OPEN
```

## AUTO_SCALE_DPI

Set the DPI used for `AUTO_SCALE`. Defaults to 96.

## Coloured Logs

When outputting to a console, lines are coloured, except for INFO.

# WIP

## Warnings on invalid cfg.yaml entries

