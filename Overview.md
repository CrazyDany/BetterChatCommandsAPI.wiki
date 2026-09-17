
## 1. Overview

BetterCommands is a Lua library for SM64 Coop DX that replaces the vanilla `hook_chat_command` with a declarative API. Commands declare their arguments as data; the library handles parsing, validation, error reporting, and provides ready-to-use values in the command callback.

The library is distributed as a single file (`better-commands.lua`) and is loaded via `require`.

### Design goals

- **Declarative over imperative.** The signature of a command is data, not code.
- **Single source of truth.** Usage strings and help text are generated from the same declaration that drives parsing.
- **Fail-safe.** Invalid input produces clear errors; exceptions inside command bodies are caught.
- **Composable.** Argument types, options, and permissions are orthogonal and can be combined freely.