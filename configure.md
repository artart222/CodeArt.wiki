### **_How to disable default plugins_**

```lua
disable_plugins = {
  -- NOTE: These two plugins are for better performance
  -- and fixing one of neovim bugs.
  impatient = false,
  fix_cursor_hold = false,

  -- ... so on
}
```

You have a table at top of user_settings.lua like that.

There you have CodeArt default plugins names with false and true values. If you want to disable a plugin you can set it value to true.

### **_How to add plugin_**

Below disable_plugins table you have additional_plugins table. It's something like this:

```lua
additional_plugins = {
  -- { "famiu/feline.nvim", branch = "develop" },

  -- "mhartington/formatter.nvim",

  -- { "crispgm/nvim-go", ft = "go" },

  -- ...
}
```

You can add plugins with syntax of [packer.nvim](https://github.com/wbthomason/packer.nvim#quickstart) the only difference is
here in CodeArt you should not put `use` for adding plugin. For more example you can see [user_settings.lua](https://github.com/artart222/CodeArt/blob/main/lua/user_settings.lua#L90-L121) file.

:construction: Under construction :building_construction: