# Pip, the peri sprout companion

Original character created in Masko on October 2, 2026 for peri, the app in the MenoCompass repository. The current crisp-v2 artwork has cleaner, more consistent outlines, simplified color fills and reduced texture. Original files are preserved in `archive-v1/`.

Pip is a sage pear-shaped sprout with a cream face and belly, two unequal leaves, forest outlines, and peach cheeks. The personality is warm, lightly humorous, and reassuring.

## Reusable assets

- `reference.png`: original canonical artwork, with an ivory background.
- `phone.png`: 1024 × 1024 transparent phone reaction pose.
- `guide.png`: 1024 × 1024 transparent welcoming pose.
- `check-in.webm`: 720 × 720 transparent five-second Masko animation; puzzled glance, phone tap, then smile.
- `generation.json`: stable project, collection, job and asset IDs, prompts, and generation cost.

Reuse collection `64acb896-bc5f-4409-8b7b-ae24c970f5b1` for future poses so Pip stays consistent. Use the cleaned guide image `737e4689-0fb9-404a-bf24-53ffae709794` as the production style reference. The exact cleanup requests and job IDs are in `crisp-v2/`. Animation source IDs must refer to the original image, rather than its transparent derivative. CDN publishing is disabled.

Keep Pip’s full leaf tuft and feet visible. Scale uniformly. Preserve the forest outline, asymmetrical leaves, sage body, cream patch and peach cheeks.

The social pack is in `marketing/pip-social/preview.html`. Its copy is editable in `marketing/pip-social/creative.json`; reproduce it with `node tools/mascot-studio/render.cjs` from the repository root.

## Marketing and get-app

Pip appears on the public install page and in marketing material, not in the shipped PWA shell. `app/` holds the production cuts used there: `pip-guide.webp` (welcoming pose on `get-app.html`) plus `pip-phone.webp` and split guide layers for social and preview pages. `build.py` copies `pip-guide.webp` into `dist/` for `get-app.html` only; it does not inline Pip into `dist/index.html` (`test.js` asserts the main bundle has no mascot assets).

`opening/` is the native app's opening loop ("Pip — opening hello", Masko job `1704de0d…`, 8 credits): a 3.75 s seamless idle (breath, blink, small wave) generated from the cleaned guide image. The 480 px GIF export is bundled as `mobile/assets/pip-opening.gif` for the native loading gates; `opening.webm` is the transparent VP9 render for web previews; `animation-job.json` records the Masko asset ids for re-exports.

`check-in.webm` is used in marketing previews and mascot-studio exports. WebKit does not play VP9 transparency; `crisp-v2/check-in.mov` is the HEVC-with-alpha render from the same Masko job when a transparent clip is needed on Apple browsers.
