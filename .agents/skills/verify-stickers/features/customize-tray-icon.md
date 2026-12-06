# Customize tray icon

Customize tray icon lets a user replace a pack's 96x96 PNG WhatsApp tray icon either by picking a new image from the Android Photo Picker or by promoting an existing sticker from the pack.

## Sub-features

- `tray-change-button` opens the Photo Picker when tapping `Change tray` in `ReadinessStatusCard`.
- `tray-thumbnail-tap` opens the Photo Picker when tapping the 48dp tray thumbnail (`content-desc="Tray icon"`).
- `tray-promote-sticker` converts an existing `.webp` sticker into `tray.png` (96x96 PNG <= 50 KB) via `Use as tray icon` inside `Edit Sticker`.
- `tray-cache-refresh` increments `imageDataVersion` so both Compose thumbnails and WhatsApp reload the new `tray.png` immediately.

## How to get to it (user POV)

- Tap `Change tray` in the status card at the top of `PackEditorScreen`.
- Tap the tray icon thumbnail (`Tray icon`) in the status card at the top of `PackEditorScreen`.
- Tap any sticker's emoji chip to open `Edit Sticker`, then tap `Use as tray icon`.

## Driving it with verify-stickers

Preconditions:

- `verify-stickers launch --fresh-stop --seed-images` succeeded and `verify-stickers doctor` reports `HEALTHY`.
- A pack with at least 2 distinct stickers (`Verify Pack`) is open on `PackEditorScreen`.

- **Record baseline tray.** Capture current tray byte size and version. Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --out artifacts/verify-stickers/$RUN_ID/tray-before.json`. Record `pack.imageDataVersion` and `tray.size_bytes`.
- **Promote second sticker to tray.** Open `Edit Sticker` on the second sticker and tap `Use as tray icon`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "🙂" --index 1` and `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Use as tray icon"`. The dialog closes, snackbar displays `Tray icon updated`, and the top-left tray thumbnail updates visually.
- **Verify side effect.** Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --out artifacts/verify-stickers/$RUN_ID/tray-after-promote.json` and `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --out artifacts/verify-stickers/$RUN_ID/tray-promoted.png`. `imageDataVersion` increased by `1`, `tray.png` parses as `96x96` PNG `<= 51,200` bytes, and `tray.size_bytes` reflects the second sticker's image.
- **Pick custom tray from Photo Picker.** Tap `Change tray`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Change tray"`. Capture `screenshot --annotate --out artifacts/verify-stickers/$RUN_ID/tray-picker.png`, inspect it, and tap one image label via `tap --screenshot ... --label "#<N>"`. Snackbar shows `Tray icon updated` and `verify-pack` confirms another `imageDataVersion` increment with valid `96x96` PNG `<= 50 KB`.

## Gotchas

- Promoting the first sticker (from which `tray.png` was originally generated) produces identical tray bytes even though `imageDataVersion` increments. Promote a visually distinct sticker (index `1` or `2`) when proving the thumbnail visually changed.
- Both `Change tray` and `Tray icon` are disabled while `isImporting` is true.
