https://github.com/glepnir/nvim/blob/master/lua/core/options.lua

```lua
if global.is_mac then
    vim.g.clipboard = {
      name = "macOS-clipboard",
      copy = {
        ["+"] = "pbcopy",
        ["*"] = "pbcopy",
      },
      paste = {
        ["+"] = "pbpaste",
        ["*"] = "pbpaste",
      },
      cache_enabled = 0
   }
```

https://github.com/TheCore/lua-config.nvim/blob/master/lua/general.lua

```lua
-- Put yanked text in system clipboard.
vim.g.clipboard = {
  name = 'CopyQ',
  copy = {
    ['+'] = { 'copyq', 'add', '-' },
    ['*'] = { 'copyq', 'add', '-' }
  },
  paste = {
    ['+'] = { 'copyq', 'paste', '-' },
    ['*'] = { 'copyq', 'paste', '-' }
  },
  cache_enabled = 1
}
```

https://github.com/hackorum/VapourNvim/blob/main/lua/vapour/options/init.lua

```lua
vim.o.clipboard = "unnamedplus"
```