Commands can be gated behind a minimum permission level via `options.permission`.

### Levels

| Value | Numeric | Who passes |
|---|---|---|
| `"anyone"` (default) | 0 | Everyone. |
| `"user"` | 0 | Alias for `"anyone"`. |
| `"moderator"` | 1 | Moderators and host. |
| `"mod"` | 1 | Alias for `"moderator"`. |
| `"host"` | 2 | Host only. |
| `"server"` | 2 | Alias for `"host"`. |
| `"admin"` | 2 | Alias for `"host"`. |

### Evaluation

Permission is checked at the start of every invocation, before argument parsing. The caller's level is determined by:

1. `network_is_server()` → level 2
2. `network_is_moderator()` → level 1
3. Otherwise → level 0

If the caller's level is below the required level, the command prints `Permission required: <level>` and returns.

An unrecognized permission name is treated as `"anyone"` — the command always passes. This is deliberate: misspelled permissions should not lock out legitimate users during development.

### Example

```lua
BC.hook_better_chat_command('kick', 'Kick a player', {
    { "who", BC.CMD_ARG_PLAYER, selectors = true },
}, function(args)
    -- only reached if caller is moderator or host
end, { permission = "moderator" })
```
