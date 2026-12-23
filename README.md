# 4-Computer Terminal & Neovim Foundation Lab

An interactive, zero-dependency browser simulator (**mô phỏng terminal**) featuring **4 separate virtual computers** to master foundation command-line navigation and modal **Neovim** editing before moving into **Foundation Python** and **Pandas**.

## 🖥️ The 4 Virtual Computers

Each tab runs as an isolated machine on a simulated `10.0.0.x` LAN with its own hard drive, working directory, scrollback screen, command history, and independent `nvim` process:

| Shortcut | Computer | IP Address | Environment | Home Path |
| :--- | :--- | :--- | :--- | :--- |
| `Alt + 1` | **win-laptop** | `10.0.0.11` | Git Bash (`MINGW64`) | `/c/Users/admin` |
| `Alt + 2` | **ubuntu-vm** | `10.0.0.12` | Linux (`Ubuntu 24.04 bash`) | `/home/admin` |
| `Alt + 3` | **macbook-pro** | `10.0.0.13` | macOS (`iTerm2 zsh`) | `/Users/admin` |
| `Alt + 4` | **win-workstation** | `10.0.0.14` | Windows PowerShell | `C:\Users\admin` |

Cycle between computers anytime with `Alt + [` / `Alt + ]` (or `Alt + ←` / `Alt + →`).

## ✨ Features

- **8 Guided Foundation Missions**: Covers `pwd`, `ls -la` vs `Get-ChildItem -Force`, `cd`, `mkdir`, `touch` vs `New-Item`, inspecting CSV data (`cat`, `head`, `tail`, `grep` vs `Get-Content`, `Select-String`), `cp`/`mv`/`rm`, and running `python` scripts.
- **Interactive Modal Neovim (`nvim <file>`)**: Practice `NORMAL` (`h j k l`, `w`, `b`, `0`, `$`, `gg`, `G`, `x`, `dd`, `yy`, `p`, `u`, `/search`), `INSERT` (`i`, `a`, `o`, `Esc`), and `COMMAND` (`:w`, `:q`, `:wq`, `:q!`, `:set number`) modes synced directly to each computer's disk.
- **Cross-Computer Networking**: Test `hostname`, `ip a` / `ipconfig`, `ping <host>`, `ssh <host>`, and transfer files across virtual computers with `scp notes.md ubuntu-vm:~/`.
- **Dark & Light Themes**: Built-in theme toggle ready for local browser use or GitHub Pages.

## 🚀 Run Locally

Open `index.html` directly in any browser, or serve locally once Python is installed:

```bash
python -m http.server 8000
```

## 🗺️ Learning Roadmap

- [x] **Stage 1**: Multi-OS Terminal Navigation + Neovim + Git Foundations
- [ ] **Stage 2**: Python Foundations (Variables, Data Structures, Control Flow, Functions, File I/O)
- [ ] **Stage 3**: Data Analysis with Pandas (`DataFrame`, `read_csv`, Filtering, Cleaning, `groupby`)
