# Dongle and no-dongle switching (test branch)

The left half holds two firmwares and a small starter that picks one. Release 2.3.1 was built from this branch by hand.

1. `west update`, then in the zmk-dual-mode folder: `git apply ../config-repo/dual-mode/layout.patch`. It moves 16 KB from the dongle-mode image to the no-dongle image, which is too big otherwise.
2. Build every entry in build.yaml. The two `nano_eyeslash_left_dual_*` files are parts, they do not start on their own.
3. Pack them with `scripts/build_stub.sh` and `scripts/pack.py --board nice_nano --name left` from zmk-dual-mode. `left.uf2` is the update, `left_init.uf2` is the first install.

On this branch "Release dongle firmware" publishes the checked files in dual-mode/firmware, it does not rebuild them.

Never put a settings reset on the left half. Use the first install file.
