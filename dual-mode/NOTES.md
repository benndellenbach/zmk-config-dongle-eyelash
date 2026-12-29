**Eyelash only.** One keyboard that runs with the dongle or, as a backup, without it: **Dongle** and **Direct**. Switch in Tandem (Keyboard, Board settings) or hold B on the System layer for 1.5 seconds.

Parts: dongle

**Updating from 2.7.0 or 2.6.2:** only the dongle, with the plain file. Both halves stay as they are. From 2.6.1, 2.6.0 or 2.5.0: the dongle, then the left half. From an older version: all three. Pairings stay. Keys changed live in ZMK Studio stay on top of the new keymap until you restore the stock settings there.

**First time, in this order, one board at a time**
1. Dongle: `xiao_reset_settings`, then `xiao_eyeslash_dongle`. Unplug it.
2. Right half: `nano_reset_right_only`, then `nano_eyeslash_right`.
3. Left half: `nano_eyeslash_left_first_install`. Never put a reset file on the left half. It needs bootloader 0.7.0 or newer; Tandem checks this.
4. Pair **Eyelash Direct** with your computer and phone. Pair the phone with the dongle again.

**New in 2.8.0** (test, dongle only)
- Every Bluetooth profile can hold a computer with two systems, such as Windows and SteamOS, not only one. Whichever runs connects by itself.
- Add the second system from Tandem 0.13.0: Keyboard, Devices, the device, Add second system. Or hold V on the System layer (Num and Fn together) for 1.5 seconds with that profile selected. Within 2 minutes pair **Eyelash Dongle B** in the second system. Must be the same computer; another one is sent away again.
- Tandem shows which system runs, and can forget one of the two. Clearing the profile (hold Z) still forgets both.
- A second system paired with 2.7.0 stays paired. It keeps the name Eyelash Dongle 2 in that computer's list.
- Direct mode does not have two systems yet. Going back to 2.7.0 is only for one computer with two systems; with 2.6.2 the first system of each keeps working.

**New in 2.6.2**
- Fixed: after editing a few times the keyboard no longer answered the phone until it was restarted ("Connecting", "saves when the keyboard answers").

**New in 2.6.1** (needs Tandem 0.12.5)
- Edit keys on the phone while you type on the computer: typing stays where it is.
- Scrolling with the knob: each click scrolls at once, the same amount however fast you turn. Pick 1, 2 or 3 steps per click in Tandem.

**From 2.6.0**
- Change what the knob does on each layer, turning left and right, from Edit keys in Tandem.
- Change combos there too, or switch one off. The keys of a combo that is off type at once, with no wait.
- Undo, Save, Discard, older versions and Restore cover both, as for keys.
- Pointer and scroll actions can be set live, on keys as well.

**From 2.5.0** (needs Tandem 0.11.0). All three: the dongle, the left half and the right half.
- This phone can be paired again from Tandem without restarting the keyboard. A phone slot that still holds another phone can be emptied from Tandem within 2 minutes of plugging the dongle in, or switching the left half on.
- Lights: both halves always show the same. They go off after 30 seconds without typing anywhere, and come back together. A half without a link goes dark.
- Tandem shows which half has a cable.
- Direct has every key type the dongle has, and both have three spare layers to add from Tandem.
- A layer that was moved sends its own name.

**From 2.4.3**
- The keyboard tells Tandem what it can do, so Tandem 0.8.8 or newer only shows what works.
- Clearer names in Bluetooth lists: Eyelash Dongle and Eyelash Direct (were Eyelash and Eyelash solo). Pairings stay; a device may keep showing the old name until you pair it again.
- Modifiers: two neighbouring home row keys on both hands, the holds on single keys are gone. Three keys (A S D, or K L ;) are Ctrl and Shift together. A fast roll no longer triggers them.
- Fn layer is for editing now: delete keys, delete word, comment, command palette, terminal, undo to redo. It opens a little sooner. Mouse layer: Esc, Enter and Delete beside Shift and Ctrl.
- System layer: G is the phone. The 5-way switch is free.

**Dongle lost:** hold the left half's top left corner key while switching it on.

Uses zmk-dual-mode (appleboblin, russwinch) and zmk-multi-dongle (kristijanribaric), both MIT.
