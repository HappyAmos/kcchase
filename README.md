# kcchase

[![Release](https://img.shields.io/github/v/release/HappyAmos/kcchase?label=Release)](https://github.com/HappyAmos/kcchase/releases/latest)
[![Rust CI](https://github.com/HappyAmos/kcchase/actions/workflows/rust-app.yml/badge.svg)](https://github.com/HappyAmos/kcchase/actions/workflows/rust-app.yml)
[![ShellCheck](https://github.com/HappyAmos/kcchase/actions/workflows/shellcheck-app.yml/badge.svg)](https://github.com/HappyAmos/kcchase/actions/workflows/shellcheck-app.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A high-resolution retro terminal screensaver inspired by the classic 
Magnavox Odyssey² / Philips Videopac game **K.C. Munchkin!** (1981).
Pretty much a screensaver game that plays itself. Includes cut-
scene after KC dies twice to clear the screen for a bit, then
resumes game mode. Score tallies, but is not written to disk, so 
hi-score starts at 0 on each launch. Pass `--play` to take manual control
with the arrow keys.

## Features

- **Procedural Arcade Mazes**:
- **Full Terminal Screen Fitting & Dynamic Resizing**:
- **Color Capability Detection**:
- **Screensaver Style Exit**:

## Installation & Building

### 1. Prerequisites: Install Rust (if not already installed)

`kcchase` requires a Rust toolchain (Rust 2024 edition or newer). If you do not
have Rust installed yet, install it using the official 
[rustup](https://rustup.rs) installer:

```bash
# Download and install rustup (Linux & macOS)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Configure your current shell session
source "$HOME/.cargo/env"
```

Verify that the toolchain is available:
```bash
rustc --version
cargo --version
```

### 2. Install kcchase with `install.sh`

Clone the repository and run the `install.sh` script. It automatically compiles
 the optimized release binary and symlinks it to `~/.local/bin/kcchase`:

```bash
# Clone the repository
git clone https://github.com/HappyAmos/kcchase.git
cd kcchase

# Run the installer
./install.sh
```

> [!NOTE]
> Ensure `~/.local/bin` is in your system's `$PATH`. If it isn't already, add the following to your `~/.bashrc`, `~/.zshrc`, or `~/.profile`:
> ```bash
> export PATH="$HOME/.local/bin:$PATH"
> ```

### Uninstallation

To remove the symlink:

```bash
./uninstall.sh
```

### Manual Build (Alternative)

If you prefer building without creating a local installed symlink:

```bash
cargo build --release
```

The optimized executable will be located at `target/release/kcchase`.

## Usage

If you installed via `./install.sh` (and `~/.local/bin` is in your `PATH`):

```bash
kcchase
```

Or run directly from the repository:

```bash
./target/release/kcchase
```

### Options

```
kcchase - K.C. Munchkin Terminal Screensaver

USAGE:
    kcchase [OPTIONS]

OPTIONS:
    -h, --help               Print this help message and exit
    -v, --version            Print version information and exit
    -i, --info               Display detected terminal color capabilities and exit
    -c, --color <MODE>       Select color mode: truecolor, 256, 16, 8 (default: auto)
    --fps <NUMBER>           Set target frame rate (default: 60, range: 15-120)
    --speed <FLOAT>          Set animation speed multiplier (default: 1.0)
    -k, --keyboard           Exit on keyboard input only (ignores mouse movement)
    -m, --mouse              Exit on mouse movement only (ignores keyboard, except Ctrl+C/Esc)
    --intermission, --cutscene Start with the intermission animation sequence
    --game                     Start with the game sequence (default)
    --play                     Take manual control of K.C. with the arrow keys
    --sequence <MODE>          Select starting sequence: game (default), intermission

EXIT:
    Press any key or move the mouse to exit the screensaver.
    Use --keyboard or --mouse to restrict the exit trigger.
    In --play mode, use arrow keys to steer and Esc, q, or Ctrl+C to exit.
```

### Interactive Play Mode

Run `kcchase --play` to take manual control of K.C. instead of watching the AI:

- **Controls**: Use the arrow keys (`Up`, `Down`, `Left`, `Right`) only. WASD
  keys are not supported.
- **Steering**: Turn presses are buffered for the next open turn, and pressing
  the opposite arrow key reverses direction immediately mid-corridor or inside
  warp tunnels. K.C. stops at walls when no valid turn is queued.
- **Exit**: Press `Esc`, `q` (or `Q`), or `Ctrl+C` to exit. Other keypresses
  are ignored even if `-k` or `--keyboard` is passed. Mouse movement and clicks
  are ignored unless you also pass `-m` or `--mouse`.
- **Sequence & Intermissions**: `--game` remains the starting-sequence flag
  (default). Combining `--play` with `--intermission`, `--cutscene`, or
  `--sequence intermission` starts with the intermission cutscene. In `--play`
  mode, intermission cutscenes are limited to 2 cycles instead of 6.

### Screensaver Anti-Burn-In & Intermission Sequence

To protect CRT and modern displays against screen burn, `kcchase` features:
- **Zero Static Elements**: Maze layouts, corridor wall colors, and pellet positions regenerate after every pass. Score and high scores are tracked strictly in memory.
- **Edge Rest Intermission Sequence**: After 2 levels (unless K.C. is on a winning streak), the maze walls, pellets, and HUD completely clear to give the edges of the display a full rest.
- **Horizontal Chase Cutscenes**: Scaled-up sprites cross horizontally in alternating sweeps:
  - K.C. supercharged chasing the 3 vulnerable ghosts across the screen.
  - K.C. running terrified back in the opposite direction on a different horizontal line with the three hunting ghosts (Bit, Middie, Byte) pursuing right behind him.
  - Repeats for 6 full cycles (2 cycles in `--play` mode) across varying
    horizontal lines before returning to a fresh procedural maze game pass.
- **Starting Sequence Control**: Use `--intermission` or `--cutscene` to boot
  directly into the horizontal intermission animation, or `--game` to start
  directly in the maze. `--game` remains the sequence flag (pass `--play` for
  manual control). Sequences continue rotating automatically.

### Inspecting Terminal Capabilities

```bash
./target/release/kcchase --info
```

Output:
```
Terminal Color Capability Detection:
  Active Mode: Truecolor (24-bit)
  COLORTERM:   Some("truecolor")
  TERM:        Some("xterm-256color")

Available Modes: truecolor (24-bit), 256 (8-bit), 16 (4-bit), 8 (3-bit)
```

## Development & Testing

Run the unified local verification suite (matching GitHub Actions CI):

```bash
make check
```

Individual targets are also available: `make fmt`, `make lint`, and `make test`.

## Translations

`kcchase` uses single-file locale definitions under [`locales/`](locales/) (canonical base: [`locales/en_us.yml`](locales/en_us.yml)). See [TRANSLATIONS.md](TRANSLATIONS.md) for instructions on adding or updating a translation.

## Accessibility

See [ACCESSIBILITY.md](ACCESSIBILITY.md) for supported input, color-fallback, and motion controls, known limitations, and how to report accessibility barriers.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request.

## Security

To report a security vulnerability privately, please see [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
