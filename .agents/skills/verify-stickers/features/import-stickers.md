# Import stickers to 512x512 WebP

Import stickers lets a user pick images from the Android Photo Picker, converts each image into a centered transparent 512x512 WebP under 100 KB, auto-generates a 96x96 PNG tray icon under 50 KB on first import, transitions the pack to WhatsApp-ready at 3 stickers, and supports removing individual stickers.

## Sub-features

- `import-multi` imports multiple images via `PickMultipleVisualMedia` up to the remaining slots out of 30.
- `import-single-slot` switches to `PickVisualMedia` when only 1 slot remains (29/30).
- `import-webp-conversion` scales and centers non-square images on a transparent 512x512 WebP canvas within 100 KB while honoring EXIF orientation.
- `import-auto-tray` writes `tray.png` (96x96 PNG <= 50 KB) from the first imported image when no tray exists yet.
- `import-readiness` changes status from `Not ready yet` to `Ready for WhatsApp` and enables `Add to WhatsApp` once 3 valid stickers exist.
- `import-remove` deletes a sticker file, updates `imageDataVersion`, and drops readiness back to `Not ready yet` if count falls below 3.

## How to get to it (user POV)

- Open any pack from `Sticker Maker` and tap `Import Images` in the bottom action bar of `PackEditorScreen`.
- Tap the `X` button (`content-desc="Remove sticker"`) in the top-right corner of any sticker tile in the grid.

## Driving it with verify-stickers

Preconditions:

- `verify-stickers launch --fresh-stop --seed-images` succeeded (3 PNGs pushed to `/sdcard/Pictures/VerifyStickers/` and indexed by MediaStore) and `verify-stickers doctor` reports `HEALTHY`.
- A fresh empty pack (`Verify Pack` / `QA Studio`) is open on `PackEditorScreen`.

- **Verify initial gate.** Capture the empty editor state. Run `.agents/skills/verify-stickers/scripts/verify-stickers layout --pretty --out artifacts/verify-stickers/$RUN_ID/editor-empty.layout.json`. `Not ready yet`, `0/30 stickers`, and disabled `Add to WhatsApp` appear.
- **Open Photo Picker.** Tap `Import Images`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Import Images"`. The system Android Photo Picker opens displaying the seeded test PNGs (or Albums -> `VerifyStickers`).
- **Select 3 images.** Capture an annotated screenshot of the Photo Picker and visually inspect it before selecting. Run `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --annotate --out artifacts/verify-stickers/$RUN_ID/picker-annotated.png`. Tap the 3 seeded image labels using `.agents/skills/verify-stickers/scripts/verify-stickers tap --screenshot artifacts/verify-stickers/$RUN_ID/picker-annotated.png --label "#<N>"`, then confirm selection with `tap --text "Add" --contains` (or the picker's confirm label, e.g. `Done` / `Add (3)`).
- **Observe conversion and readiness.** Wait 2 seconds for background WebP encoding, then capture proof. Run `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --out artifacts/verify-stickers/$RUN_ID/editor-ready.png` and `.agents/skills/verify-stickers/scripts/verify-stickers layout --pretty --out artifacts/verify-stickers/$RUN_ID/editor-ready.layout.json`. The screen displays `Ready for WhatsApp`, `3/30 stickers`, 3 tiles with KB badges and `🙂` chips, and an enabled `Add to WhatsApp` button.
- **Verify real WebP/PNG files and provider.** Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --require-ready --out artifacts/verify-stickers/$RUN_ID/verify-pack.json`. Exit code is `0`: all 3 `.webp` files parse as `512x512` `<= 102,400` bytes, `tray.png` parses as `96x96` PNG `<= 51,200` bytes, `imageDataVersion` is `2`, and `StickerContentProvider` enforces `com.whatsapp.sticker.READ`.
- **Remove one sticker.** Tap the first remove icon. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Remove sticker" --index 0`. The grid shows `2/30 stickers`, status reverts to `Not ready yet`, `Add to WhatsApp` disables, and `verify-pack --name "Verify Pack"` shows `sticker_count: 2` and `imageDataVersion: 3`.

## Gotchas

- Android Photo Picker UI differs slightly across OEMs and Android versions (Samsung Android 12 uses Google Play System Photo Picker or DocumentsUI with `Add`, `Done`, or `Select`). Always capture `screenshot --annotate` and visually inspect the PNG before tapping picker controls.
- MediaStore scanning after `launch --seed-images` can take 1 to 2 seconds before `/sdcard/Pictures/VerifyStickers/` appears at the top of the Photo Picker.
- Importing while `isImporting` is true is ignored; wait for `Converting images to 512x512 WebP...` to disappear before tapping again.
