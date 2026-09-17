### 5.1. Declaration forms

Two forms are accepted for the `args` parameter.

#### Array form (recommended)

An ordered list of argument entries. Each entry is a table whose first two elements are the name and type, followed by named options.

```lua
{
    { "target", BC.CMD_ARG_PLAYER, selectors = true },
    { "reason", BC.CMD_ARG_STRING, optional = true, default = "no reason" },
}
```

Order is preserved exactly as written.

#### Map form (legacy)

A table keyed by argument name with type as the value.

```lua
{
    target = BC.CMD_ARG_PLAYER,
    reason = BC.CMD_ARG_STRING,
}
```

Limitations:

- Order is not guaranteed by Lua; entries are sorted alphabetically by name internally.
- Per-argument options (`optional`, `default`, `min`, `max`, `choices`, `selectors`) are not available.
- All arguments are mandatory.

Map form exists for backward compatibility with earlier versions of the API. New code should use array form.

#### Detection

The parser distinguishes the two forms by inspecting `args[1]`. If it is non-nil, array form is assumed.

Mixing the two in a single call is not supported. Keys in map form are ignored when array form is detected, and vice versa.

---

### 5.2. Argument types

Nine constants are exposed on the module table. Each corresponds to a parser.

## `CMD_ARG_BOOLEAN`

- **Parses:** `true` / `false` or `1` / `0`. Case-insensitive.
- **Callback value:** `boolean`.

---

## `CMD_ARG_INTEGER`

- **Parses:** an integer literal. Only digits with an optional leading minus are accepted (`^-?%d+$`). Hexadecimal and scientific notation are rejected.
- **Optional fields:** `min`, `max` (inclusive bounds).
- **Callback value:** `integer`.

---

## `CMD_ARG_NUMBER`

- **Parses:** any value accepted by Lua's `tonumber`. Accepts floating-point and (depending on Lua version) hexadecimal and scientific notation.
- **Optional fields:** `min`, `max` (inclusive bounds).
- **Callback value:** `number`.

---

## `CMD_ARG_STRING`

- **Accepts:** the raw trimmed token.
- **Note:** commas are not allowed inside the value because they act as argument separators.
- **Callback value:** `string`.

---

## `CMD_ARG_PLAYER`

Resolves a single player from:

- a numeric index (0-based),
- a case-insensitive name match against connected players,
- a selector token (`@s`, `@p`, `@r`) if `selectors = true`.

`@a` is rejected with a hint to use `CMD_ARG_PLAYER_LIST`.

**Callback value:** `MarioState`.

---

## `CMD_ARG_PLAYER_LIST`

Resolves a list of players. Accepts everything `CMD_ARG_PLAYER` accepts, plus `@a` which expands to every connected player. A single-player input still returns a table of length 1.

**Callback value:** `MarioState[]`.

---

## `CMD_ARG_DURATION`

Parses a duration string into frames at 30 FPS. Accepted forms:

- plain integer or decimal — interpreted as seconds (`5` → 150 frames),
- composed units — `500ms`, `5s`, `2m`, `1h30m`, `2d`, `1h30m15s`, etc.

**Units:** `ms`, `s`, `m`, `h`, `d`. Case-insensitive. Unknown units fail parsing.

**Callback value:** `integer` (frames).

---

## `CMD_ARG_COLOR`

Parses a color into a `ColorValue` table:

- `#rrggbb`
- `rrggbb`
- a named color (see `NAMED_COLORS` in the source)

**Callback value:** `ColorValue` with `r`, `g`, `b` in 0..255 and a normalized `hex` field.

---

## `CMD_ARG_STRING_REST`

Consumes every remaining token after its position and rejoins them with commas. Preserves internal commas, leading whitespace is trimmed.

**Constraints:**

- Must be the last argument in the list.
- At most one per command.

**Callback value:** `string`.

---

### 5.3. Argument options

Options are set as named fields on an array-form entry.

| Field | Type | Applies to | Description |
|---|---|---|---|
| `optional` | `boolean` | all | If true, the argument may be omitted or replaced with `...`. |
| `default` | `any` | all | Value used when the argument is omitted or skipped. |
| `min` | `number` | `INTEGER`, `NUMBER` | Inclusive minimum. |
| `max` | `number` | `INTEGER`, `NUMBER` | Inclusive maximum. |
| `choices` | `string[]` | all | Restricts values to the listed entries. See below. |
| `selectors` | `boolean` | `PLAYER`, `PLAYER_LIST` | Enables `@s`, `@p`, `@r`. |

#### `choices`

When `choices` is present, the parser ignores the declared type and matches the token against the list case-insensitively. The value returned in `args` is the entry from `choices`, not the user's input.

```lua
{ "mode", BC.CMD_ARG_STRING, choices = { "add", "remove", "toggle" } }
```

`/mode ADD` yields `args.mode == "add"`.

`choices` is a general constraint and can be applied to any argument type, though string and integer are the common cases.

---

### 5.4. Parsing rules

- Input is split on commas.
- Leading and trailing whitespace of each token is stripped.
- Empty tokens are preserved. `a,,b` yields three tokens.
- If the message contains no non-whitespace characters, zero tokens are produced.
- Trailing commas do not produce an extra empty token beyond what is expected — the splitter uses `([^,]*),` against `msg .. ","`.

Count validation:

- For commands without `CMD_ARG_STRING_REST`, the number of tokens must be at least the number of mandatory arguments and at most the total number of arguments.
- For commands with `CMD_ARG_STRING_REST`, the upper bound is removed; the rest argument consumes all remaining tokens.

---

### 5.5. `...` skip syntax

Any optional argument can be explicitly skipped by passing `...` in its position:

```lua
BC.hook_better_chat_command('mute', 'Mute a player', {
    { "who",  BC.CMD_ARG_PLAYER },
    { "time", BC.CMD_ARG_DURATION, optional = true, default = 150 },
    { "note", BC.CMD_ARG_STRING,   optional = true, default = "-" },
}, function(args) ... end)
```

Examples:

```
/mute @s                -> who=@s, time=150, note="-"
/mute @s, 5m            -> who=@s, time=9000, note="-"
/mute @s, ..., hello    -> who=@s, time=150, note="hello"
/mute @s, 5m, ...       -> who=@s, time=9000, note="-"
```

`...` cannot be used on mandatory arguments. Doing so produces an error at invocation time:

```
Argument 'who' is mandatory and cannot be skipped with '...'
Usage: /mute <who: player> [time: duration] [note: string]
```

`CMD_ARG_STRING_REST` does not support `...` — it always consumes whatever remains.
