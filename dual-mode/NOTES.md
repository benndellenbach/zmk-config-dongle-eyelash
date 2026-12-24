**Eyelash only.** One keyboard that runs with the dongle or, as a backup, without it: **Dongle** and **Direct**. Switch in Tandem (Keyboard, Board settings) or hold B on the System layer for 1.5 seconds.

**Updating from 2.3.0 or newer:** the dongle and the left half, with the plain files. The right half changes nothing you can see, but takes its file too. Pairings stay. Keys changed live in ZMK Studio stay on top of the new keymap until you restore the stock settings there.

**First time, in this order, one board at a time**
1. Dongle: `xiao_reset_settings`, then `xiao_eyeslash_dongle`. Unplug it.
2. Right half: `nano_reset_right_only`, then `nano_eyeslash_right`.
3. Left half: `nano_eyeslash_left_first_install`. Never put a reset file on the left half. It needs bootloader 0.7.0 or newer; Tandem checks this.
4. Pair **Eyelash Direct** with your computer and phone. Pair the phone with the dongle again.

**New in 2.4.3**
- The keyboard tells Tandem what it can do, so Tandem 0.8.8 or newer only shows what works.
- Clearer names in Bluetooth lists: Eyelash Dongle and Eyelash Direct (were Eyelash and Eyelash solo). Pairings stay; a device may keep showing the old name until you pair it again.
- Modifiers: two neighbouring home row keys on both hands, the holds on single keys are gone. Three keys (A S D, or K L ;) are Ctrl and Shift together. A fast roll no longer triggers them.
- Fn layer is for editing now: delete keys, delete word, comment, command palette, terminal, undo to redo. It opens a little sooner. Mouse layer: Esc, Enter and Delete beside Shift and Ctrl.
- System layer: G is the phone. The 5-way switch and V are free.

**Dongle lost:** hold the left half's top left corner key while switching it on.

Uses zmk-dual-mode (appleboblin, russwinch) and zmk-multi-dongle (kristijanribaric), both MIT.
