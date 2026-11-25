---
name: interactive-garment-starter
description: Build interactive clothing/product showcase websites from garment photos or artwork using the bundled static starter, reversible hover turns, touch browsing and a video-to-transparent-atlas pipeline. 适用于服装互动展示、悬停转向商品、衣架陈列网页；不是商城支付库存系统，也不是真实3D试衣。
---

# Interactive Garment Starter for Codex

Use the bundled upstream starter in `assets/starter/`. It already supports Codex through AGENTS.md. This skill makes it discoverable and reusable without modifying the installed master template.

## Select the task
- For creating a garment showcase, copy `assets/starter/` into a new user project folder, excluding generated caches. Do not overwrite an existing project. Work only in that copy.
- For installation, explanation or review, inspect resources and validate locally as needed; do not start a customization intake, paid generation or publication merely because upstream says to start a website.
- For an existing garment project, read its latest files first and preserve user changes. Do not replace it with a fresh template.
- This is a precomputed quarter-turn frame sequence, not a 360-degree 3D model, virtual try-on or complete store. Front/back detail views are static images. Cart, checkout and inventory require separate work.

## Preview and customize
1. In the project copy read `AGENTS.md`, `START-HERE.md` and `docs/agent-workflow.md`. Node.js >=20.6 is required; the preview has no npm dependencies or API account requirement.
2. Run `node scripts/serve.mjs` in a managed background session. It binds to 127.0.0.1, default port 5264. Select a free port using process-local PORT if occupied; never kill another task. Verify page/catalog/atlas responses before reporting a preview.
3. Prefer headless browser interaction checks. Test hover, partial interruption, return, detail dialog, keyboard, narrow touch layout and reduced motion. Screenshots alone do not prove these interactions work. Use the host's computer-operation workflow only if real UI operation is needed.
4. For custom products, obtain the missing front/back photos or original artwork and visual direction. Inspect source images. Omit unknown backs and product links rather than inventing them.
5. Read `docs/workflow.md` and the matching files in `prompts/` before producing anchors or turns. Preserve print, fabric, silhouette, matched scale and fixed suspension apex. Keep the static wire separate. Review front/profile anchors before video generation.
6. Optional processing uses Python >=3.10, `pipeline/requirements.txt` (Pillow and NumPy) and FFmpeg/ffprobe. Use a project-local environment or verified existing environment. Read `pipeline/prepare.py` options; one shared crop/pivot applies across frames. Inspect `key-review.jpg` and the actual UI before accepting assets.
7. Add accepted browser assets under `public/fixtures/<id>/` and update `config/catalog.json`. Read `docs/performance.md`: each 30-frame 384x448 atlas decodes to about 20.6 MB before browser overhead. Do not scale the eager loader to a large catalog unchanged.

## External generation boundary
The bundled `pipeline/ltx.mjs` is OPTIONAL. `node pipeline/ltx.mjs examples/ltx-turn.json` is a local dry run without an API key or network request. Actual `--submit` needs LTX_API_KEY and can incur cost. Before upload/spend, use existing authorization or obtain the missing provider, files, settings, per-attempt cost, maximum attempts and total cap. Check current official provider docs. No credentials are required for free preview and no key is supplied by this skill.

Keep keys in ignored local environment files, never chat/public assets/git. Save receipts/job IDs, resume an existing job after timeout and reconcile uncertain submissions before another POST. Do not run `scripts/update-fixture-provenance.mjs` as a routine audit: it rewrites provenance and contains an older pending-release label. Preserve source receipts; consult LICENSE-ASSETS.md and docs/rights.md for actual included-asset terms.

## Validation and delivery
Run from the project copy:
```
node --test tests/runtime.test.mjs tests/server.test.mjs tests/ltx.test.mjs
node scripts/audit.mjs
node scripts/build.mjs
python -m unittest discover -s tests -p "test_*.py"
```
The Python check requires the processing dependencies. The tests mock external generation and do not validate a live provider. Build replaces only the project's dist folder. Record actual browser checks, physical-device checks, unresolved issues and spend separately.

Keep inputs/, generated/, work/, review/ and .env files private. Publish only reviewed dist/ within the user's current release authorization; this skill does not itself authorize publishing. Retain MIT notices, LICENSE-ASSETS.md and Manrope's OFL. See CODEX-INTEGRATION.md for source pin and local validation.
