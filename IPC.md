way-displays server creates a socket `${XDG_RUNTIME_DIR}/way-displays.${XDG_VTNR}.sock` for interprocess communications.

`$WAYLAND_DISPLAY` must be set and `$XDG_VTNR` set to match the server's. If `$XDG_RUNTIME_DIR` is unset the socket will be `/tmp/way-displays.${XDG_VTNR}.sock`.

Clients send one request and will receive a sequence of responses until the operation is complete and the socket closed.

# Response

[schema/ipc-response-1.1.0.yaml](https://raw.githubusercontent.com/alex-courtis/way-displays/refs/heads/master/schema/ipc-response-1.1.0.yaml)

`CFG` contains the active configuration.

`STATE` contains the current device states.

`MESSAGES` contains human readable messages by `LOG_THRESHOLD` as written by the server. These are intended to be streamed to the user.

`DONE` will be set when the operation is complete.

`RC` 0 until `DONE`.

# Request

[schema/ipc-request-1.1.0.yaml](https://raw.githubusercontent.com/alex-courtis/way-displays/refs/heads/master/schema/ipc-request-1.1.0.yaml)

Must contain one `OP`

## GET

Retrieve a fully populated response of state and configuration.

```yaml
OP: GET
```

Only one response will be sent and it will not be in a sequence.

## CFG_WRITE

Persists the active configuration to `cfg.yaml`:

```yaml
OP: CFG_WRITE
```

## CFG_SET

Mutate multiple configuration values.

`CFG` containing only the desired elements to change e.g.:

```yaml
OP: CFG_SET
CFG:
  SCALING: OFF
  ORDER:
    - "one"
    - "two"
```

## CFG_DEL

Remove multiple configuration values.

Only these `CFG` elements that may be deleted:
- `MODE`
- `TRANSFORM`
- `SCALE`
- `DISABLED`
- `VRR_OFF`
- `CALLBACK_CMD`

Due to parsing limitations on the server side, a valid dummy value needs to be set for the following, see example for valid dummy values.
- `MODE`
- `TRANSFORM`
- `SCALE`
- `CALLBACK_CMD`

`CFG` containing only the desired elements to delete e.g.:

```yaml
OP: CFG_DEL
CFG:
  MODE:
    - NAME_DESC: ABC 123
      MAX: TRUE
  TRANSFORM:
    - NAME_DESC: DEF 456
      TRANSFORM: 90
  SCALE:
    - NAME_DESC: GHI 789
      SCALE: 1
  DISABLED:
    - JKL 012
    - MNO 345
  VRR_OFF:
    - PQR 678
  CALLBACK_CMD: ""
```

# Examples

```sh
make examples
```

## client-get-raw

Sends a `GET` and prints the raw response.

## client-set-scaling

Sends a `CFG_SET` to reset `SCALING`. Unpacks all responses and prints some config and head states as the operation progresses.

## poke-server

Validates and prints client and server readiness for IPC.

