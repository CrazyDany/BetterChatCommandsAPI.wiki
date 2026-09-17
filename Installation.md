### Requirements

### Steps

1. Place `better-commands.lua` in your mod folder:
   ```
   mods/MyMod/better-commands.lua
   ```
2. Require it in any mod file that registers commands:
   ```lua
   local BC = require("better-commands")
   ```
3. If the library is inside a subfolder, use dot-separated paths:
   ```
   mods/MyMod/libs/better-commands.lua
   ```
   ```lua
   local BC = require("libs.better-commands")
   ```

The `.lua` extension is never included in the require path.

### Lifecycle

The file is executed once per mod. `require` caches the returned module table, so subsequent calls return the same instance. The `bc-help` command is registered on first execution.
