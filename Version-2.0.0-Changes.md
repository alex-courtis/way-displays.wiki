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

See

Please  `way-displays --write`  to upgrade your `cfg.yaml`