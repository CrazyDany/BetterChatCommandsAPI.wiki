Selectors are shortcuts that resolve to a `MarioState` at parse time. They are enabled per-argument with `selectors = true`.

| Selector | Meaning | Available in |
|---|---|---|
| `@s` | The command caller. Always resolves to `gMarioStates[0]`. | `PLAYER`, `PLAYER_LIST` |
| `@p` | The nearest player to the caller, excluding the caller. | `PLAYER`, `PLAYER_LIST` |
| `@r` | A random connected player. | `PLAYER`, `PLAYER_LIST` |
| `@a` | All connected players. Returns a list. | `PLAYER_LIST` only |

Behavior notes:

- `@a` is always available in `PLAYER_LIST`, regardless of the `selectors` flag.
- Passing `@a` to a `PLAYER` argument produces a specific error pointing at `PLAYER_LIST`.
- With `selectors = false`, selector tokens are treated as names and will fail with `player not found`.
- `@p` requires `gMarioStates[0].pos` to be valid. If the caller has no position (e.g. during a level transition), it returns `'@p' unavailable`.
- All selector tokens are matched case-insensitively.
