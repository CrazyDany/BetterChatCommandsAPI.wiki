### Argument type constants

Exposed on the module table:

| Constant | Value |
|---|---|
| `BC.CMD_ARG_BOOLEAN` | 0 |
| `BC.CMD_ARG_INTEGER` | 1 |
| `BC.CMD_ARG_NUMBER` | 2 |
| `BC.CMD_ARG_STRING` | 3 |
| `BC.CMD_ARG_PLAYER` | 4 |
| `BC.CMD_ARG_DURATION` | 5 |
| `BC.CMD_ARG_COLOR` | 6 |
| `BC.CMD_ARG_STRING_REST` | 7 |
| `BC.CMD_ARG_PLAYER_LIST` | 8 |

Values are stable across versions and may be compared directly.

### Color constants (internal)

Used by the four `chat_create_*` helpers. Not exposed on the module table but listed here for reference:

| Purpose | Hex |
|---|---|
| Success | `#a0ffa0` |
| Warning | `#fff982` |
| Error | `#ffa0a0` |
| Log | `#91a9b3` |

### Duration unit multipliers

Frame counts per unit at 30 FPS:

| Unit | Frames |
|---|---|
| `ms` | 0.03 |
| `s` | 30 |
| `m` | 1800 |
| `h` | 108000 |
| `d` | 2592000 |

### Named colors

Accepted by `CMD_ARG_COLOR`:

`red`, `green`, `blue`, `yellow`, `cyan`, `magenta`, `white`, `black`, `orange`, `purple`, `gray`, `grey`, `pink`.
