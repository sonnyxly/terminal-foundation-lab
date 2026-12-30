# Data Science Foundation Lab — Terminal, Neovim & Python

An interactive, zero-dependency browser learning platform (**mô phỏng terminal + Python 3 Lab**) built to master command-line navigation, modal **Neovim**, and **Python 3 Foundations** on the road to **Pandas**.

**Live site: https://sonnyxly.github.io/terminal-foundation-lab/**

## 📖 CS50P Textbook

**[Eleven Missions (`cs50p-textbook.html`)](./cs50p-textbook.html)** is an interactive textbook that follows CS50P (unofficial). It has 11 chapters and 76 exercises built around Apollo mission data. Your code runs in real Python in the browser through [Pyodide](https://pyodide.org/), which is downloaded on the first run.

## 🧭 Interactive Stages

1. **[Stage 1: 4-Computer Terminal & Neovim Lab (`terminal.html`)](./terminal.html)**
   - **4 Separate Virtual Computers** on a `10.0.0.x` LAN:
     - `Alt + 1` — **win-laptop** (`10.0.0.11`) · Git Bash (`MINGW64`)
     - `Alt + 2` — **ubuntu-vm** (`10.0.0.12`) · Linux (`Ubuntu 24.04 bash`)
     - `Alt + 3` — **macbook-pro** (`10.0.0.13`) · macOS (`iTerm2 zsh`)
     - `Alt + 4` — **win-workstation** (`10.0.0.14`) · Windows PowerShell
   - **8 Guided Terminal Missions**, modal **Neovim (`nvim <file>`)**, and cross-PC file transfers (`scp`).

2. **[Stage 2: Foundation Python 3 Lab (`python.html`)](./python.html)**
   - **In-Browser Python 3 Interpreter + `>>>` Interactive REPL** (instant load, zero external server required).
   - **8 Data-Focused Python Modules** bridging directly to Pandas:
     1. Variables, Data Types & `f"..."` Strings
     2. Cleaning Messy Text & Currency Strings (`.strip()`, `.title()`, `.replace()`, `int()`)
     3. Lists, Indexing, Slicing & Aggregations (`sum()`, `len()`)
     4. Dictionaries & Structured Records (with **Live DataFrame Table Preview**!)
     5. Conditionals (`if/elif/else`) & `for` Loops
     6. List & Dict Comprehensions
     7. Reusable Functions (`def`) & `lambda` Sorting
     8. **Capstone Bridge to Pandas**: Parsing `datasets/sales_2026.csv` with `csv.DictReader` and computing a pure-Python City `GroupBy`!
   - **Optional Neovim Keybindings (`Alt + V`)** right inside the Python Code Editor (`hjkl`, `i/a/o`, `dd/yy/p`, `:w` to run).

3. **Stage 3: Pandas Data Analysis Lab** *(Coming Next!)*

Both labs are in English and Vietnamese (**Tiếng Việt**). Use the button in the menu bar, or add `?lang=vi` to the address.

## 🚀 Run Locally

Open `index.html` (the homepage) directly in any browser, or run a local web server:

```bash
python -m http.server 8000
```

## 🗺️ Learning Roadmap

- [x] **Stage 1**: Multi-OS Terminal Navigation + Neovim + Git Foundations
- [x] **Stage 2**: Python 3 Foundations (Types, Strings, Lists, Dicts, Loops, Comprehensions, Functions, CSV GroupBy)
- [ ] **Stage 3**: Data Analysis with Pandas (`DataFrame`, `read_csv`, Filtering, Cleaning, `groupby`)
