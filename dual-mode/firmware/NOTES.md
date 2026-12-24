**Test build.** Checked on a computer, not yet run on a real keyboard. Eyelash only. 2.2.7 is the way back.

One keyboard that runs with or without the dongle. Hold B on the System layer for 1.5 seconds to switch, or use Tandem 0.8.6: Keyboard, Board settings.

**Before you start:** the left half needs bootloader 0.7.0 or newer. Tandem 0.8.3 checks this and copies nothing if it is older. By hand: double tap reset, open INFO_UF2.TXT, read the first line.

**First time, in this order, one board at a time**
1. Dongle: `xiao_reset_settings`, then `xiao_eyeslash_dongle`. Unplug it.
2. Right half: `nano_reset_right_only`, then `nano_eyeslash_right`.
3. Left half: `nano_eyeslash_left_first_install`. Never put a reset file on the left half.
4. Pair **Eyelash solo** with your computer and phone. Pair the phone with the dongle again.

Later updates: the three plain files, pairings stay.

**New in 2.4.2:** the dongle can stay plugged in while you use Bluetooth only: it now lets the right half go while the left half runs the keyboard. Before, the two halves could end up typing in different places. Devices can be unpaired from Tandem 0.8.7. The dongle is called Eyelash everywhere (it was Corne_Dongle in Bluetooth lists). Update the dongle and the left half; the right half is the same file.

**New in 2.4.1:** pairing from Tandem (0.8.6: Keyboard, Board settings) also works for a phone that was paired before. Update the dongle and the left half; the right half is the same file as 2.4.0.

**New in 2.4.0:** a fourth Bluetooth slot kept for the phone, so three are free for computers. Pair it from Tandem 0.8.4: open Remote and tap Pair within 2 minutes of plugging the dongle in (or switching the left half on). The left half can now also have its keys changed live, like the dongle. The right half is the same file as 2.3.1.

**New in 2.3.1:** if one part was reset or replaced and the others were not, 2.3.0 connected and showed batteries but passed no keys. The parts now notice and pair again by themselves. From 2.3.0: put the three plain files on, nothing to reset.

**Dongle lost:** hold the left half's top left corner key while switching it on.

Built from branch dual-mode-test. Uses zmk-dual-mode (appleboblin, russwinch) and zmk-multi-dongle (kristijanribaric), both MIT.
