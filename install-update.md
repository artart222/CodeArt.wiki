# :construction: How to install CodeArt:

🐧🍎 On linux and macOS:

```bash
git clone https://github.com/artart222/CodeArt ~/.config/nvim
chmod +x ~/.config/nvim/installer/linux-bash.sh
exec ~/.config/nvim/installer/linux-bash.sh
```

**_If you have debian, after the instalation finished you must [add debian testing repos](https://serverfault.com/a/550856) and after that run_**:

```bash
sudo apt update; sudo apt install neovim
```

**_And after that open neovim and run `:PackerSync` and then reopen nevom!_**

🪟 on Windows:

**_please backup any existing configuration files_**

⚡🐚 open a powershell session as administrator and run this command:

```powershell
git clone https://github.com/artart222/CodeArt ~\AppData\Local\nvim
powershell.exe -executionpolicy bypass -file ~\AppData\Local\installer\windows.ps1
```

#### 🌲💺Σ🖥️ Install lsp and treesitter:

- You can install lsp for a language with `:LspInstall <language>`
- You can install treesitter with `:TSInstall <language>`

#### These NeoVim configurations use many nerd fonts icons. JetBrains Mono will be installed by default. If you have problem for fonts and see weird icons you must change your terminal font.

<a id="update"></a>

## ⬆️📅 How to update CodeArt:

- Run `:CodeArtUpdate` inside NeoVim
- Restart NeoVim
- Run `:PackerSync`
- Restart NeoVim!
