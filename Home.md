<!-- Generated from docs/index.md in https://github.com/artart222/CodeArt by scripts/wiki/build_wiki.py. Edit that file; changes made here are overwritten. -->

# CodeArt

**A fast, batteries-included Neovim IDE, written in Lua.** Clone it, run the installer, and you have a dashboard, file tree, fuzzy finder, LSP with completion, formatting and linting, treesitter, debugging, tests, task running, git tools and a set of themes. Your own changes live in a git-ignored `user/` folder that updates never touch.

[Install CodeArt](Installation)
[Try it first](#try-it-without-touching-your-config)
[Source on GitHub](https://github.com/artart222/CodeArt)

![CodeArt demo](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/demo.gif)

*Dashboard, Telescope file search, neo-tree, blink.cmp completion with signature help and the end-of-line parameter hint, the theme picker and zen mode.*

## Install

Requires **Neovim 0.12+**, git, a C compiler, [`tree-sitter-cli`](https://github.com/tree-sitter/tree-sitter/tree/master/crates/cli) 0.26.1 or newer, ripgrep, fd and a [Nerd Font](https://www.nerdfonts.com/). The installers set up what is missing. Back up your current config first.

**Linux and macOS**

```bash
git clone https://github.com/artart222/CodeArt ~/.config/nvim
bash ~/.config/nvim/installer/linux-mac.sh
```

**Windows**

In PowerShell as administrator:

```powershell
git clone https://github.com/artart222/CodeArt $HOME\AppData\Local\nvim
powershell.exe -executionpolicy bypass -file $HOME\AppData\Local\nvim\installer\windows.ps1
```

Then open Neovim, wait for the plugins to install, restart, and run `:CodeArtSetup` to pick your languages, theme and plugins. `:checkhealth codeart` tells you if anything is missing. A fresh install is tested on Ubuntu, Debian, Fedora, Arch, Alpine, macOS and Windows on every change; [Installation](Installation) has the details for each system.

## What you get

- **Fast startup:** plugins are managed by [lazy.nvim](https://github.com/folke/lazy.nvim) and lazy-loaded; versions are pinned in `lazy-lock.json`. On an Apple M5 Pro with Neovim 0.12.6, `nvim` starts in about 22 ms (4 plugins loaded) and `nvim file.lua` in about 82 ms (21 plugins), as reported by `:Lazy profile`.
- **LSP out of the box:** [mason.nvim](https://github.com/mason-org/mason.nvim) installs servers (`:LspInstall <server>`), [blink.cmp](https://github.com/saghen/blink.cmp) handles completion and signature help, and a built-in end-of-line hint shows the parameter you are typing.
- **Tests:** [neotest](https://github.com/nvim-neotest/neotest) with an adapter for each language pack: run the nearest test, the file or the whole project, and debug a test (`<leader>T`). See [Testing](Testing).
- **Run and build:** [overseer.nvim](https://github.com/stevearc/overseer.nvim) runs Makefile, npm, Cargo, Go and VS Code tasks plus a run template for every pack (`<leader>R`, `:CodeArtBuild`). See [Running and building](Running-and-building).
- **Opt-in extras:** an editing group (flash, treesitter text objects, grug-far), a git group (diffview-plus), a notebooks group (run Jupyter notebooks) and an android group (Gradle tasks, devices, logcat and the emulator), off by default. See [Extras](Extras) and [Notebooks](Notebooks).
- **Formatting and linting:** [conform.nvim](https://github.com/stevearc/conform.nvim) (format on save with LSP fallback) and [nvim-lint](https://github.com/mfussenegger/nvim-lint).
- **Treesitter** highlighting on the nvim-treesitter `main` branch.
- **Navigation:** [neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim), [Telescope](https://github.com/nvim-telescope/telescope.nvim), [bufferline](https://github.com/akinsho/bufferline.nvim), [which-key](https://github.com/folke/which-key.nvim) and a [dashboard](https://github.com/nvimdev/dashboard-nvim).
- **Editing:** built-in `gc` commenting plus block comments (`gb`), [nvim-surround](https://github.com/kylechui/nvim-surround), autopairs, auto-tags and [vim-matchup](https://github.com/andymass/vim-matchup).
- **Focus:** zen mode (`<leader>bz`) and buffer zoom (`<leader>bm`) from [snacks.nvim](https://github.com/folke/snacks.nvim), and optional smooth scrolling.
- **Themes:** Enfocado (default), Tokyonight, Nightfly, Moonfly, Nordic, Onedark and Catppuccin, with a live-preview picker (`<leader>cp`).
- **Your files in one folder:** `user/` (settings, plugin specs, language packs, key maps, autocmds) is ignored by git, and `user/settings.lua` is merged over the defaults, so `:CodeArtUpdate` never conflicts with your changes.

## Screenshots

**Dashboard**

![Dashboard with the default Enfocado theme](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/dashboard.png)

**Completion**

![LSP completion with documentation and diagnostics](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/lsp-completion.png)

**File tree**

![neo-tree, git signs, bufferline and statusline, Nordic theme](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/file-tree.png)

**Pickers**

![Telescope file search with preview, Tokyonight theme](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/picker-telescope.png)

![The snacks.nvim picker, Onedark theme](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/picker-snacks.png)

**Key maps**

![which-key showing the LSP maps, Nightfly theme](https://raw.githubusercontent.com/artart222/CodeArt/main/docs/assets/screenshots/which-key.png)

## How it compares

All of these are good choices; they suit different people.

| | Model | What you edit | Updates |
| --- | --- | --- | --- |
| **CodeArt** | A complete config you clone into `~/.config/nvim` | The git-ignored `user/` folder | `:CodeArtUpdate`, with rollback |
| [LazyVim](https://github.com/LazyVim/LazyVim) | A plugin imported by a starter config | Your own `lua/config/` and `lua/plugins/` files | `:Lazy update` |
| [AstroNvim](https://github.com/AstroNvim/AstroNvim) | A plugin imported by a template config | Plugin specs in your config; AstroCommunity bundles | `:Lazy update`, within the pinned major version |
| [NvChad](https://github.com/NvChad/NvChad) | A plugin imported by a starter config | `chadrc.lua` and your own plugin specs | `:Lazy update` |
| [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) | A commented single-file starting point | Everything | You merge upstream changes yourself |

Moving from one of them, or from LunarVim? [Coming from another config](Coming-from-another-config) maps their settings to CodeArt.

## Try it without touching your config

Neovim's `NVIM_APPNAME` gives CodeArt its own config, data, state and cache folders, so your current setup stays as it is:

```bash
git clone https://github.com/artart222/CodeArt ~/.config/codeart
NVIM_APPNAME=codeart nvim
```

See [Installation](Installation) for the requirements and the full install.

## Where to go next

- [Installation](Installation): requirements, install, update, uninstall
- [Configuration](Configuration): the settings file and every option
- [Key maps](Key-maps)
- [LSP, formatting and Treesitter](LSP-and-Treesitter)
- [Themes](Themes)
- [Plugins](Plugins): what is included and the flag that turns each one off
- [Setup wizard](Setup-wizard): `:CodeArtSetup` picks your languages, theme and plugins
- [Migrating to 2.2 – 2.8](Migrating): renamed settings, replaced plugins, moved modules, Rust options and the `user/` folder
- [Coming from another config](Coming-from-another-config): LunarVim, LazyVim, AstroNvim, NvChad and kickstart.nvim settings in CodeArt
- [Running and building](Running-and-building), [Extras](Extras) and [Notebooks](Notebooks)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Contributing and donating](Contributing)
- [فارسی](https://artart222.github.io/CodeArt/fa/): the main pages in Persian

CodeArt requires **Neovim 0.12+**. It is released under the [GPL-3.0 license](https://github.com/artart222/CodeArt/blob/main/LICENSE).
