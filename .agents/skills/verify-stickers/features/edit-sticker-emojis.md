# Edit sticker emojis

Edit sticker emojis lets a user assign 1 to 3 emojis to any sticker via text input or quick-pick chips, enforces WhatsApp's emoji limits inline, and persists the change with an incremented `imageDataVersion`.

## Sub-features

- `emoji-open` opens `Edit Sticker` when tapping a sticker tile's emoji chip.
- `emoji-quick-pick` toggles any of the 8 quick-pick chips (`🙂`, `😂`, `🔥`, `❤️`, `👍`, `🎉`, `😍`, `😎`) up to 3 emojis.
- `emoji-validation` disables `Save` and displays an error when input is empty, exceeds 3 emojis, or contains non-emoji text.
- `emoji-save` persists updated emojis in `pack.json`, updates the tile chip, and increments `imageDataVersion`.

## How to get to it (user POV)

- Open a pack containing at least 1 sticker and tap the emoji chip (default `🙂`) beneath a sticker thumbnail in `PackEditorScreen`.

## Driving it with verify-stickers

Preconditions:

- `verify-stickers launch --fresh-stop` succeeded and `verify-stickers doctor` reports `HEALTHY`.
- A pack with at least 1 sticker (`Verify Pack`) is open on `PackEditorScreen`.

- **Open Edit Sticker dialog.** Tap the first sticker's emoji chip. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "🙂" --index 0`. A dialog titled `Edit Sticker` opens with `Emojis (1–3)`, the 8 quick-pick chips, `Use as tray icon`, `Cancel`, and `Save`.
- **Add quick-pick emojis.** Tap `🔥` and `🎉`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "🔥"` and `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "🎉"`. The supporting text updates to `3/3 emojis` and `Save` stays enabled.
- **Test max-3 cap.** Tap `😎` while 3 emojis are already selected. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "😎"`. Selection remains capped at 3 emojis (`🙂 🔥 🎉`).
- **Save emojis.** Tap `Save`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Save"`. The dialog closes, the snackbar reports `Sticker emojis updated`, and the sticker tile chip renders `🙂 🔥 🎉`.
- **Verify side effect and proof.** Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --out artifacts/verify-stickers/$RUN_ID/emojis-pack.json` and `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --out artifacts/verify-stickers/$RUN_ID/emojis-updated.png`. The JSON shows `emojis: ["🙂", "🔥", "🎉"]` on the edited sticker and an incremented `imageDataVersion`.

## Gotchas

- `adb shell input text` does not support raw Unicode emoji input on stock Android; use the quick-pick chips (`tap --text "🔥"`) to test emoji selection deterministically on a device.
- `Edit Sticker` validates grapheme clusters (including ZWJ sequences and skin-tone modifiers) via `parseStickerEmojis`; plain ASCII text like `abc` disables `Save` and shows `Enter emojis only`.
