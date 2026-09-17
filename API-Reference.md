### 4.1. `hook_better_chat_command`

```lua
BC.hook_better_chat_command(command, description, args, func, options?)
```

Registers a chat command with typed arguments and optional permission gating.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `command` | `string` | Command name, without the leading slash. Must be non-empty. |
| `description` | `string` | Human-readable description shown in help. |
| `args` | `CommandArgs` | Argument definitions. See [Section 5](#5-argument-system). |
| `func` | `function` | Command body. Receives a single table with parsed arguments. |
| `options` | `CommandOptions?` | Optional registration flags. |

**`options` fields**

| Field | Type | Description |
|---|---|---|
| `permission` | `string?` | Required permission level. Defaults to `"anyone"`. See [Section 7](#7-permissions). |

**Callback signature**

```lua
function(args)
    -- args is a table keyed by argument name
end
```

The callback is invoked with exactly one argument. Keys correspond to the names declared in `args`. Values are typed according to their argument type — for example, a `CMD_ARG_PLAYER` argument yields a `MarioState`, not an index.

**Return value**

None. If `command`, `args`, or `func` fail validation, the function returns early after printing an error to chat.

**Registration-time validation**

The following conditions are checked before the command is hooked. On failure, an error is printed and registration is aborted:

- `command` is a non-empty string.
- `args` is a table (or `nil`, treated as `{}`).
- `func` is a function.
- Array-form entries are tables with a string name and a non-nil type.
- Only one `CMD_ARG_STRING_REST` argument, and it must be the last one.
- Mandatory arguments must precede optional arguments.
- `args` must not mix array-form and map-form entries.

**Runtime behavior**

- Before parsing, permission is checked.
- Arguments are split on commas, trimmed, and parsed.
- Parse failures emit an error plus a `Usage:` line derived from the declared signature.
- The callback is invoked inside `pcall`. Exceptions are logged to the console with a dump of the parsed arguments; the player sees a short failure notice.

---

### 4.2. Chat output functions

Four helpers for emitting consistent, colored chat messages. They wrap `djui_chat_message_create` and apply the library's color palette.

#### `BC.chat_create_success(msg)`

Green success message. Plays `SOUND_MENU_MARIO_CASTLE_WARP2`.

#### `BC.chat_create_error(msg)`

Red error message. Plays `SOUND_MENU_CAMERA_BUZZ`.

#### `BC.chat_create_warning(msg)`

Yellow warning message. No sound.

#### `BC.chat_create_log(msg)`

Grey informational message. No sound.

All four accept a single string. Multi-line messages are supported via `\n`. Note that `djui_chat_message_create` renders a maximum of 9 lines per call — see [Section 9](#9-built-in-commands) for the batching pattern used by `bc-help`.
