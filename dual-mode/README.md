# Dongle and no-dongle switching

The left half holds two firmwares and a small starter that picks one ([zmk-dual-mode](https://github.com/russwinch/zmk-dual-mode)). The Build workflow does all of this; by hand:

1. `west update`, then in the zmk-dual-mode folder: `git apply <this repo>/dual-mode/layout.patch`. It moves 28 KB from the dongle-mode image to the no-dongle image, which is too big otherwise.
2. Build every entry in `build.yaml`. The two `nano_eyeslash_left_dual_*` files are parts, they do not start on their own.
3. Pack them with `scripts/build_stub.sh` and `scripts/pack.py --board nice_nano --name left` from zmk-dual-mode. `left.uf2` is the update, `left_init.uf2` is the first install.

"Release dongle firmware" builds the branch it runs on, checks that the version matches the tag, and publishes the files with `NOTES.md`.

Never put a settings reset on the left half. Use the first install file.
