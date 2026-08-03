# libyaml Replaces yaml-cpp

way-displays has been migrated from the [libyaml](https://github.com/yaml/libyaml) parser and emitter, replacing [yaml-cpp](https://github.com/jbeder/yaml-cpp)

Package maintainers will need to change the dependency.

The libyaml dependency will need to be installed when building, see [CONTRIBUTING.md](https://github.com/alex-courtis/way-displays/blob/master/CONTRIBUTING.md)

# `cfg.yaml` Schema Changes

way-displays 2.0 has deprecated some arrays, replacing `NAME_DESC` with keyed maps.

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

This is a non-breaking change however compatibility will be removed in version 3.0

Please  `way-displays --write`  to upgrade your `cfg.yaml`

# Compact YAML Formatting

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