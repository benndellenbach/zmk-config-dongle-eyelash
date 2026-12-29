# ZMK config: Eyelash Corne, 5-column trainer

![keymap](keymap-drawer/eyeslash_corne.svg)

My [ZMK](https://github.com/zmkfirmware/zmk) configuration for an Eyelash Corne split keyboard, set up to practise a 36-key, 5-column layout before moving to a custom Chocofi-style board.

- **Keyboard:** Eyelash Corne (nice!nano v2 halves with nice!view screens)
- **Dongle:** Seeed XIAO BLE nRF52840, no screen, with ZMK Studio over USB
- **ZMK:** main (Zephyr 4.1), pinned to commit 4de3133 (Nov 14, 2026). The ZMK v0.3 setup is kept on the `v0.3-backup` branch.

The keyboard runs in two modes from this one repo and one keymap (`config/eyeslash_corne.keymap`):

- **Dongle** ("Eyelash Dongle" in Bluetooth lists): both halves are peripherals and the XIAO dongle is the central, which saves battery on the halves and lets the keyboard type before the OS boots.
- **Direct** ("Eyelash Direct"): no dongle, the left half is the central. A backup for when the dongle is lost or awkward.

Switch with System + B (hold 1.5 s) or in Tandem. Dongle lost: hold the top left corner key while switching the left half on.

## Firmware files

On the [Releases page](https://github.com/benndellenbach/zmk-config-dongle-eyelash/releases), or as one download from the "Build ZMK firmware" action. The left half holds both modes in one file; the action packs it. See [`dual-mode/README.md`](dual-mode/README.md). File names keep the old "eyeslash" spelling, because the keymap picture and Tandem look for it.

| File | Flash to |
|---|---|
| `xiao_eyeslash_dongle.uf2` | XIAO dongle |
| `nano_eyeslash_right.uf2` | Right half |
| `nano_eyeslash_left.uf2` | Left half, updates |
| `nano_eyeslash_left_first_install.uf2` | Left half, first time or to clear it |
| `xiao_reset_settings.uf2` | Dongle, to clear pairings and saved settings |
| `nano_reset_right_only.uf2` | Right half only, to clear it |

## Flashing

1. Plug in the board, double-press its reset button, and a USB drive appears.
2. Copy the firmware file. The drive disconnects on its own when it's done.
3. Do the dongle (then unplug it), the right half, the left half. Pairings stay.

**Never put a settings reset on the left half.** Use the first install file instead. It needs bootloader 0.7.0 or newer.

A keymap change needs the dongle and the left half reflashed, because each mode has its own copy. If keys were changed live in ZMK Studio, use **Restore Stock Settings** there, or the saved edits override the new keymap.

## Layers

| # | Layer | How to reach it |
|---|---|---|
| 0 | Base | Default: 5-column QWERTY. System + H comes back here |
| 1 | Clmk | System + J switches to Colemak-DH (System + H for QWERTY) |
| 2 | Mous | Hold either Space; clicks on both thumb clusters (inner = right click, middle = left click); T = Snipping Tool (Win+Shift+S); knob scrolls. **Lock:** press both Spaces together (or System + L); press both left clicks together to unlock |
| 3 | Fn | Hold right inner thumb (tap = one-shot Shift): arrows, paging and deleting on the right; browser tabs, modifiers and undo to redo on the left; knob = Tab / Shift+Tab |
| 4 | Game | System + K; centre key returns to Base |
| 5 | Num | Hold left inner thumb (tap = Enter); knob zooms |
| 6 | Sym | Hold left outer thumb (Tab): brackets and punctuation on the left, shifted numbers on the right |
| 7 | Sys | Hold Num + Fn together. See below |
| 8 | GmFn | Game's left outer thumb: hold to use, or double-tap to lock on (double-tap again to unlock): number row, F-keys |
| 9 | Prec | Mouse layer, either outer thumb: slow cursor |

Each layer has a short name (display-name, 4 letters or fewer, because the Tandem phone app receives only the first 4 letters; the screens, ZMK Studio and the app fallback show it) and a long name (label, used by the keymap picture and the app keymap import). Keep both on every layer.

Game and GmFn use plain keys and `&mo` only, because hold-taps misbehave in most games.

## System layer

Hold both inner thumbs (Num + Fn). Connections on the left hand, modes on the right.

| | Left hand | Right hand |
|---|---|---|
| Top | Q USB, W swap USB / Bluetooth, E Bluetooth | RGB on/off, effect, hue, saturation, speed (Y U I O P); hold Shift (F, left hand) to go the other way |
| Home | A S D = Bluetooth profiles 1, 2, 3; F = Shift (reverses the RGB keys and the knob); G = the phone | H Base, J Colemak, K Game, L Mouse lock |
| Bottom | Z clear current profile (hold 1.5 s), X restart the phone broadcast, C reset the dongle (hold 1.5 s), V pair the second system of the dual boot computer in this profile (hold 1.5 s, dongle only), B switch Dongle / Direct (hold 1.5 s) | `,` sleep the PC (Win+X, U, S; Windows only, tap), `.` reset, `/` bootloader (hold 1.5 s each) |

- Base, Colemak and Game switch to that layer, so a key always does the same thing. Mouse lock turns the Mouse layer on or off.
- The profile kept for the phone is paired from Tandem, not with these keys.
- Knob: RGB brightness; hold Shift (F) and turn for hue. Hue and effect wrap around, saturation, speed and brightness stop at their limits, so hold Shift and tap to come back down.

## Shortcuts (Windows)

**Fn layer** (hold right inner thumb), for moving through text and editing it.

| Left | | | | |
|---|---|---|---|---|
| Reopen tab (Ctrl+Shift+T) | Close tab (Ctrl+W) | Prev tab | Next tab | New tab (Ctrl+T) |
| Win | Alt | Shift | Ctrl | App switcher (Ctrl+Alt+Tab; pick with the arrows, Enter) |
| Undo | Cut | Copy | Paste | Redo |

| Right | | | | |
|---|---|---|---|---|
| Page Up | Home | Up | End | Backspace |
| Page Down | Left | Down | Right | Delete |
| Delete word left | Delete word right | Comment on/off (Ctrl+/) | Command palette (Ctrl+Shift+P) | Terminal (Ctrl+`) |

Shift + arrows selects, Ctrl + arrows jumps a word. The last three keys are for VS Code and similar editors.

**Mouse layer, left hand** (hold either Space):

| Q | W | E | R | T |
|---|---|---|---|---|
| Select all (Ctrl+A) | Save (Ctrl+S) | Find (Ctrl+F) | Toggle comment (Ctrl+/) | Snip (Win+Shift+S) |

Home row: Esc, Enter, Shift, Ctrl, Delete (Shift and Ctrl for clicks). Bottom row: Undo, Cut, Copy, Paste, Redo.

**Paste key (V):** tap = Ctrl+V, hold = clipboard history (Win+V), Shift (D) + tap = paste without formatting (Ctrl+Shift+V).

## Modifiers (Base and Clmk)

Two neighbouring home row keys pressed together, the same on both hands. Single keys are always letters.

| | Left | Right |
|---|---|---|
| Ctrl | A + S | ; + L |
| Shift (double-tap for Caps Word) | S + D | L + K |
| Alt | D + F | K + J |
| Win | A + F | ; + J |
| Ctrl + Shift | A + S + D | ; + L + K |

They wait for 100 ms without typing, so a fast roll stays letters. For other pairs, such as Ctrl + Alt, press both, or use one hand for each. On Clmk they are in the same places. The Fn layer has all four on single keys, the Mouse layer Shift and Ctrl.

On QWERTY the `;` key doesn't hold for `:`. Use Num or Sym (right pinky, home row) for `:`.

## Combos (Base and Clmk only)

- **Mouse lock:** both Spaces together (on the Mouse layer, both left clicks together unlocks)
- **Modifiers:** see above
- **Esc:** Q+W
- **Brackets:** F+G `(`, H+J `)`, R+T `[`, Y+U `]`, V+B `{`, N+M `}`
- **Others:** O+P `'` (hold for `"`), `.`+`/` `\`, `,`+`.` `|`

## Typing helpers

- **One-shot Shift:** tap the right inner thumb, then the next key comes out shifted. Shift lets go as soon as that key goes down, so fast typing only capitalizes one letter. Hold the same key for Fn.
- **Enter:** tap the left inner thumb. Hold the same key for Num.
- **Caps Word:** double-tap a Shift combo. Capitals continue until you type a space or punctuation, so `MAX_SIZE` takes one gesture.
- **Hold for symbols:** hold `,` `.` `/` (or the O+P quote combo) for `<` `>` `?` (`"`). On Clmk, `;` holds for `:`. Holds are ignored while you're typing fast, so rolls never misfire. A hold sends the symbol once, however long you hold it, and the bracket, Esc, `\` and `|` combos do the same.
- **Sym layer** (hold left outer thumb). The right hand is the shifted Num layer, in the same positions (7 8 9 give `&` `*` `(`, 4 5 6 give `$` `%` `^`, 1 2 3 give `!` `@` `#`, 0 gives `)`). The left hand keeps the bracket pairs stacked in the same two columns:

  ```
  `  [  ]  \  |
  =  (  )  -  ;
  '  <  >  /  "
  ```
- **Thumb repeat:** tap then hold Space, Enter or Tab to repeat it; a plain hold still opens the layer.

## 5-way switch and knob push

The 5-way switch works on every layer without holding anything extra.

| Layer | Up / Down | Left / Right | Press | Knob push |
|---|---|---|---|---|
| Base, Clmk | Arrows | Arrows | Enter | Play/Pause |
| Mouse | Scroll | Scroll sideways | Middle click | Play/Pause |
| Fn | Page Up / Down | Previous / next track | Enter | Mute |
| Num, Sym | Arrows | Arrows | Enter | Mute |
| Game | Arrows | Arrows | Enter | Back to typing |
| GmFn | Volume up / down | Previous / next track | Play/Pause | Back to typing |
| System | Nothing | Nothing | Nothing | Nothing |

## Encoder

Arrows live on the 5-way switch, so the knob is for everything else. Hold a thumb to change what it does:

- **Base, Clmk (no hold):** volume
- **Fn (hold right inner thumb):** Tab / Shift+Tab
- **Mouse (hold Space):** scroll
- **Num (hold left inner thumb):** zoom in / out (Ctrl+plus / Ctrl+minus), next to the = and - keys on that layer
- **Sym, GmFn:** volume
- **Game:** scroll
- **System:** RGB brightness (hue with Shift held)

## Dependencies

- ZMK main, pinned to 4de3133 (same commit in `config/west.yml` and `.github/workflows/build.yml`)
- nice-view-gem main, pinned to 0a50fe2 (M165437)
- The Tandem module, a fork of prospector-zmk-module, pinned in `config/west.yml` (phone broadcast, Remote, phone slot, dongle and split fixes)
- zmk-dual-mode and zmk-multi-dongle, pinned (dongle and no-dongle switching)

## Going back to ZMK v0.3

The `v0.3-backup` branch has the last v0.3 setup (module branch `tandem`). In the Actions tab, run the build workflow on that branch, then flash the reset files and the firmware as above.

## Credits

Based on the Eyeslash Corne dongle config shared by the community (shield files by Darryl deHaan and the ZMK contributors).
