The library distinguishes three failure categories.

### Registration errors

Emitted when `hook_better_chat_command` is called with invalid data. Reported via `chat_create_error` and abort registration.

Causes:

- `command` is empty or not a string.
- `args` is not a table.
- `func` is not a function.
- An array-form entry is malformed.
- Multiple `CMD_ARG_STRING_REST` arguments.
- `CMD_ARG_STRING_REST` is not last.
- Mandatory argument after an optional one.

### Parse errors

Emitted when the user's input does not match the declared signature. Reported via `chat_create_error` with a usage line appended.

Causes:

- Too few or too many tokens.
- Type mismatch (`expected int`, `expected bool (true/false, 1/0)`, etc.).
- Value out of range (`value out of range [1, 10]`).
- Invalid enum choice (`expected one of: add, remove, toggle`).
- Unresolvable player.
- `...` used on a mandatory argument.

Example output:

```
Invalid argument 'n': value out of range [1, 10] (got '20')
Usage: /demo-int <n: int>
```

### Runtime errors

Emitted when the command body throws. The callback is wrapped in `pcall`.

- The player sees: `Command '/<name>' failed. See console.`
- The console receives two lines:
  ```
  [BetterCommands] Error in '/demo-int': <stacktrace>
  [BetterCommands]   args: n=5, who=<player#0>
  ```

The argument dump uses the following format for values:

- Numbers and booleans — literal.
- Strings — quoted with `%q`.
- Tables with a `playerIndex` field — `<player#N>`.
- Other tables — `<table:N>` where `N` is the number of keys.
