# Custom Sofle display

Every **Build ZMK firmware** run includes the custom display on both halves:

- Left: connection/profile indicators, four layer tiles ordered 0–3 from top to bottom, battery icon and numeric percentage.
- Right: the selected static Hourglass artwork, connection status, battery icon and numeric percentage. Animation is disabled.

This uses the seller's original `eyelash_sofle_left` / `eyelash_sofle_right` hardware definitions, ZMK v0.3, and Strata's matching v0.3.0 code. Studio remains enabled on the left with the original locking configuration. Display code and its MIT license live under `display/strata/`; no separate display repository is needed.

## Remap and flash

1. Keep editing `config/eyelash_sofle.keymap` through Keymap Editor and save to this repository's `main` branch.
2. Open **Actions → Build ZMK firmware**, select the successful run for your save, and download its **firmware** artifact. Saving the keymap triggers this workflow automatically. To rebuild without another edit, select **Run workflow → main**.
3. Extract the ZIP. Flash `eyelash_sofle_studio_left.uf2` to the left half and `nice_view-eyelash_sofle_right-zmk.uf2` to the right half. Double-press each half's reset button and copy only its corresponding UF2 onto the bootloader drive.

The custom displays are compiled into these files, so future keymap builds preserve them. Do not use the `settings_reset` UF2 for an ordinary update. Saved Studio key assignments may override a newly compiled keymap; preserve any Studio-only edits before using Studio's **Restore Stock Settings** to load the flashed keymap.

Layer 1 uses W for pipe, E/S/D/F for the arrows, R for standard backslash, and B for Caps Lock. A host option such as XKB `ctrl:nocaps` overrides Caps Lock even when the firmware sends it correctly; use a per-device override if other keyboards should retain Caps-to-Ctrl.

## Artwork source

The Hourglass is a fixed bitmap in `display/strata/src/strata/assets/icons.txt`. After editing bitmap sources, regenerate their C data from the repository root:

```bash
python3 display/strata/scripts/gen_assets.py
```

`config/eyelash_sofle.conf` enables Strata, disables the stock status widget, and disables animation. Both normal builds use the stock `nice_view` shield and the board's existing SPI wiring. The root Zephyr module adds the local display implementation to the build.
