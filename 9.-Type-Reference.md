### `CommandArgTypes`

Integer alias covering the nine `CMD_ARG_*` constants.

### `CommandArgEntry`

Array-form argument descriptor.

```lua
---@class CommandArgEntry
---@field [1] string
---@field [2] CommandArgTypes
---@field optional? boolean
---@field default? any
---@field min? number
---@field max? number
---@field choices? string[]
---@field selectors? boolean
```

### `CommandArgsMap`

Map-form descriptor.

```lua
---@alias CommandArgsMap table<string, CommandArgTypes>
```

### `CommandArgs`

Union of the two forms.

```lua
---@alias CommandArgs CommandArgsMap|CommandArgEntry[]
```

### `ColorValue`

Returned by `CMD_ARG_COLOR`.

```lua
---@class ColorValue
---@field r integer
---@field g integer
---@field b integer
---@field hex string
```

### `CommandOptions`

Optional fifth parameter to `hook_better_chat_command`.

```lua
---@class CommandOptions
---@field permission? "anyone"|"user"|"moderator"|"mod"|"host"|"server"|"admin"
```

### `BetterCommandsAPI`

The table returned by `require`.

```lua
---@class BetterCommandsAPI
---@field CMD_ARG_BOOLEAN integer
---@field CMD_ARG_INTEGER integer
---@field CMD_ARG_NUMBER integer
---@field CMD_ARG_STRING integer
---@field CMD_ARG_PLAYER integer
---@field CMD_ARG_DURATION integer
---@field CMD_ARG_COLOR integer
---@field CMD_ARG_STRING_REST integer
---@field CMD_ARG_PLAYER_LIST integer
---@field chat_create_error fun(msg: string)
---@field chat_create_success fun(msg: string)
---@field chat_create_warning fun(msg: string)
---@field chat_create_log fun(msg: string)
---@field hook_better_chat_command fun(command: string, description: string, args: CommandArgs, func: fun(args: table<string, any>), options?: CommandOptions)
```
