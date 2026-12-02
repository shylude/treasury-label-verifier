# DEPLOY.md — operating the `label-check` Render service

This prototype is deployed on Render as a Docker web service named **`label-check`**
(see `render.yaml`). It reads labels with Claude vision when `ANTHROPIC_API_KEY` is set,
and **falls back to local Tesseract OCR** when the key is missing or the call fails
(`app/extract.py`). So the service keeps working at reduced accuracy even without a
valid key — a missing key degrades the read, it never takes the service down.

## Current state
- The `ANTHROPIC_API_KEY` that backed this service **expired 2026-09-30**. Since then it
  has been running in **OCR-only mode**: still up and answering, lower accuracy on
  angled/glare/low-light photos (the cases Claude vision handles and plain OCR doesn't).
- Decision: **rotate** the key to restore full accuracy, or **delete** the service if
  it's no longer needed (it was built as a Treasury "IT Specialist (AI)" take-home).

## Option A — Rotate the key (keep the service, restore full accuracy)
1. Create a new key: **console.anthropic.com → Settings → API keys → Create Key**.
2. In Render: **Dashboard → `label-check` → Environment →** edit **`ANTHROPIC_API_KEY`**
   → paste the new key → **Save**. (Never commit the key; `render.yaml` keeps it a
   `sync: false` secret.)
3. ⚠️ If the new key is **workspace-scoped**, also set **`ANTHROPIC_WORKSPACE_ID`**.
   The code sends it as the `anthropic-workspace-id` header; without it a workspace key
   is rejected with a 400. Find the id in the Console under the workspace's settings.
4. Saving triggers a redeploy (or trigger a manual deploy).
5. **Verify:** call `/api/health`, then upload a hard label — in the response the
   `backend` field should read **`claude`**, not `tesseract-fallback`.
6. **Revoke** the old expired key in the Console (housekeeping).

Optional tuning env vars (all have safe defaults, set in `app/extract.py`):
| Var | Default | Purpose |
|---|---|---|
| `LABEL_MODEL` | `claude-haiku-4-5` | extraction model |
| `LABEL_FAST_MODE` | off | fast mode (premium pricing) |
| `LABEL_MAX_IMAGE_EDGE` | `1024` | downscale long edge (px) |
| `LABEL_VISION_TIMEOUT` | `4.0` | vision call timeout (s), leaves headroom for OCR |

## Option B — Delete the service (if no longer needed)
1. Render: **Dashboard → `label-check` → Settings → Delete Service** (or **Suspend** to
   stop it while keeping the config).
2. **Delete** the expired `ANTHROPIC_API_KEY` in the Anthropic Console.
3. The repo can stay as a portfolio artifact — it stores no key and no data.

## Notes
- **No secrets live in this repo.** `render.yaml` sets `sync: false`, so Render prompts
  for the key and stores it; it is never committed.
- The service writes nothing to disk and holds uploaded images in memory only for the
  length of the request.
- **The Render "Ruby2Shell" advisory does not apply here** — this is a Python/FastAPI
  service with no Ruby anywhere.
