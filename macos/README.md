# macOS equivalent — Caps Lock as a "hold layer"

AutoHotkey only runs on Windows. On macOS the same idea is implemented with **Karabiner-Elements**.

## What it does

**Tap Caps Lock alone** → normal Caps Lock toggle (UPPERCASE).
**Hold Caps Lock + key** → shortcut layer:

### Arrows

| Hold Caps + | Output |
|---|---|
| `J` | ← Left |
| `K` | ↓ Down |
| `L` | → Right |
| `I` | ↑ Up |

Examples:
- `Caps + ⇧ + L` → `⇧ + →` (select one char right)
- `Caps + ⌘ + L` → `⌥ + →` (jump **one word right**) — see note below
- `Caps + ⌘ + J` → `⌥ + ←` (jump **one word left**)
- `Caps + Ctrl + L` → `⌥ + →` (same word-jump position as Windows)
- `Caps + ⌘ + ⇧ + L` → `⌥ + ⇧ + →` (select **one word right**)
- `Caps + ⌥ + L` → `⌥ + →` (also one word right)
- `Caps + ⌘ + I/K` and `Caps + ⌥ + I/K` keep the same modifier on ↑/↓.

> **Word movement note:** On Windows you moved one word with `Ctrl`. On macOS the native word-jump modifier is `Option (⌥)`, so `Caps + Ctrl/⌘/⌥ + J/L` sends `⌥ + ←/→`. Shift variants send `⌥ + ⇧ + ←/→` for word selection.

> **Line movement note:** In `Master.ahk`, bare `Alt + J/L` is Home/End. This macOS setup does not steal bare `⌘ + L`, because browsers use it for the URL bar. Use native `⌘ + ←/→` for line start/end, and use the optional Ctrl rule below if you want `Ctrl + L` to focus the URL bar with Windows finger positioning.

### Command shortcuts (Windows-style muscle memory on Mac)

| Hold Caps + | Output | Action |
|---|---|---|
| `C` | `⌘ + C` | Copy |
| `X` | `⌘ + X` | Cut |
| `V` | `⌘ + V` | Paste |
| `Z` | `⌘ + Z` | Undo |
| `⇧ + Z` | `⌘ + ⇧ + Z` | Redo |
| `Y` | `⌘ + ⇧ + Z` | Redo (Mac convention) |
| `A` | `⌘ + A` | Select all |
| `F` | `⌘ + F` | Find |
| `⇧ + F` | `⌘ + ⇧ + F` | Find in files |
| `H` | `⌘ + ⌥ + F` | Find & Replace (VSCode default) |
| `⇧ + H` | `⌘ + ⇧ + H` | Replace in files |
| `R` | `⌘ + R` | Refresh / Run |
| `⇧ + R` | `⌘ + ⇧ + R` | Hard refresh |
| `D` | `⌘ + D` | Duplicate / multi-cursor (VSCode) |
| `S` | `⌘ + S` | Save |
| `⇧ + S` | `⌘ + ⇧ + S` | Save as |
| `T` | `⌘ + T` | New tab (`Caps + ⇧ + T` → reopen closed tab) |
| `W` | `⌘ + W` | Close tab / window |
| `⇧ + W` | `⌘ + ⇧ + W` | Close window |
| `P` | `⌘ + P` | Command palette / Print |
| `⇧ + P` | `⌘ + ⇧ + P` | Command palette (VSCode) |

### Global Ctrl shortcuts

Enable `ctrl-to-cmd.json` if you want normal Windows-position shortcuts without holding Caps.

| Press | Output |
|---|---|
| `Ctrl + C/X/V/Z/Y/A/S/F/H/R/D/L/T/W/P/O/N` | Matching macOS `⌘` shortcut (`Ctrl + H` sends `⌘ + ⌥ + F`) |
| `Ctrl + Backspace` | `⌥ + Backspace` (delete one word left) |
| `Ctrl + ⇧ + Z/S/F/R/L/T/W/P/N/H` | Matching `⌘ + ⇧` shortcut |
| `Ctrl + -` / `Ctrl + =` | `⌘ + -` / `⌘ + =` |

Terminal apps are excluded, so `Ctrl + C` still sends interrupt/kill, `Ctrl + L` can still clear, and shell controls keep working. Karabiner can only see the frontmost app, not whether VSCode/Cursor's integrated terminal is focused; `vscode-keybindings.json` makes VSCode/Cursor send SIGINT from the integrated terminal when `Ctrl + C` has been remapped to `⌘ + C`.

### VSCode/Cursor integrated terminal

If you use VSCode or Cursor's integrated terminal, merge `vscode-keybindings.json` into that app's user `keybindings.json`. It keeps `⌘ + C`/remapped `Ctrl + C` as copy when terminal text is selected, and sends `Ctrl + C`/SIGINT when no terminal text is selected.

### Spanish characters

| Hold Caps + | Output |
|---|---|
| `N` | `ñ` |
| `⇧ + N` | `Ñ` |
| `/` | `¿` |
| `1` | `¡` |

> Uses the U.S. / ABC keyboard layout. If you use Spanish layout, the key codes for `¿/¡` may differ — let me know and I'll adjust.

### Text snippet

| Hold Caps + | Output |
|---|---|
| `U` | Types `console.log({` |

## Install

1. Install [Karabiner-Elements](https://karabiner-elements.pqrs.org/):

   ```bash
   brew install --cask karabiner-elements
   ```

2. Open Karabiner-Elements once and grant the required permissions (Input Monitoring + Accessibility for `karabiner_grabber`, `karabiner_observer`, and `Karabiner-Elements`).

3. Copy the rule files in:

   ```bash
   mkdir -p ~/.config/karabiner/assets/complex_modifications
   cp macos/caps-arrow-layer.json macos/ctrl-to-cmd.json ~/.config/karabiner/assets/complex_modifications/
   ```

4. In **Karabiner-Elements → Complex Modifications → Add predefined rule**, enable **"Caps Lock Layer (full)"** and, if wanted, **"Windows-style Ctrl shortcuts (Ctrl -> Cmd)"**.

## Updating

When you edit either JSON file, re-run the `cp` step, then in Karabiner go to Complex Modifications, **Remove** the old rule, and re-add it. (Karabiner caches enabled rules, so changes to the same rule require re-adding.)

## Notes / tweaks

- Tap-alone Caps Lock toggle uses `hold_down_milliseconds: 100` to ensure macOS registers the toggle. Increase to 150–200 if your machine still misses it.
- Want a solo Caps tap to send `Escape` instead of toggling Caps Lock? Change the `to_if_alone` `key_code` from `caps_lock` to `escape`.
