# Create and delete a sticker pack

Create and delete pack lets a user name a new sticker pack with a publisher, open its editor immediately, confirm it persists on the pack list, and delete it cleanly from disk.

## Sub-features

- `pack-create-empty` opens the creation dialog from the empty-state `Create Pack` button when no packs exist.
- `pack-create-fab` opens the creation dialog from the `+` floating action button (`content-desc="Create pack"`).
- `pack-create-validation` keeps `Create` disabled while `Pack name` or `Publisher` is blank and trims whitespace on submit.
- `pack-create-cancel` dismisses `New Sticker Pack` without creating a pack.
- `pack-delete` removes the pack row and deletes its directory under `files/sticker_packs/`.

## How to get to it (user POV)

- Tap the `Create Pack` button on the empty-state card (when no packs exist).
- Tap the floating `+` button (`Create pack`) in the bottom-right corner of the `Sticker Maker` list screen.
- Tap the trash icon (`Delete pack`) on any pack card in the `Sticker Maker` list screen.

## Driving it with verify-stickers

Preconditions:

- `verify-stickers launch --fresh-stop` succeeded and `verify-stickers doctor` reports `HEALTHY`.
- No existing pack is named `Verify Pack`.

- **Open dialog.** Tap the FAB. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Create pack"`. A dialog titled `New Sticker Pack` appears with `Pack name`, `Publisher`, `Cancel`, and disabled `Create`.
- **Test cancel.** Enter a draft name and cancel. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Pack name" --type "Discard Pack"` and `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Cancel"`. The dialog closes and `Discard Pack` does not appear on `Sticker Maker`.
- **Create pack.** Reopen the dialog and submit valid fields. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Create pack"`, `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Pack name" --type "Verify Pack"`, `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Publisher" --type "QA Studio"`, and `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Create"`. The app navigates to `PackEditorScreen` showing `Verify Pack`, `QA Studio`, `Not ready yet`, and `0/30 stickers`.
- **Verify side effect.** Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --out artifacts/verify-stickers/$RUN_ID/create-pack.json`. Exit code is `0`, `pack.json` exists with `imageDataVersion: 1`, and `StickerContentProvider` enforces `com.whatsapp.sticker.READ`.
- **Confirm list persistence.** Navigate back. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Back"`. The pack list shows a card for `Verify Pack` by `QA Studio` with `0/30 • Need 3 more`.
- **Capture proof.** Run `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --out artifacts/verify-stickers/$RUN_ID/pack-list.png` and `.agents/skills/verify-stickers/scripts/verify-stickers layout --pretty --out artifacts/verify-stickers/$RUN_ID/pack-list.layout.json`.
- **Delete pack.** Delete the created pack from the list (or inspect the row's `Delete pack` button index via `layout`). Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Delete pack" --index <rowIndex>`. `Verify Pack` disappears from the list and `verify-pack --name "Verify Pack"` fails with pack not found.

## Gotchas

- `adb shell input text` appends to an already-focused field; tap the exact field (`Pack name` or `Publisher`) before typing.
- When multiple packs exist, `--desc "Delete pack"` matches every row in top-to-bottom order. Check `layout --pretty` before passing `--index`, or use `verify-stickers cleanup` to remove only packs created during this run.
- `Create Pack` (capital `P`) is the empty-state card button text; `Create pack` (lowercase `p`) is the FAB `content-desc`.
