# 🍎 How to build Viridithas + Velvet for Mac (5-minute job)

The workflow file is ready — it just needs to be added to the
`jay-codes-chess/engine-builds` repo by someone whose GitHub token has
**workflow** scope (Brendan's current PAT doesn't).

## Option A: Neo adds it (easiest)

1. Grab the file: `/opt/data/engine-builds/.github/workflows/build-mac-engines.yml`
2. Add it to the repo `jay-codes-chess/engine-builds` on branch `main`
   (git push or GitHub web UI → "Add file")
3. Go to the repo's **Actions** tab → **Build Mac Engines** → **Run workflow**
4. Wait ~5-10 min. GitHub's Apple Silicon runners build natively — fast
5. Download the artifacts: 5 Viridithas versions + 8 Velvet versions, all arm64

## Option B: Brendan updates his PAT

1. GitHub → Settings → Developer settings → Personal access tokens
2. Edit the token → check the **workflow** scope → save
3. Tell me — I'll push the workflow file and trigger the build myself

## What you get

- **Viridithas v8.1.0, v9.0.0, v9.1.0, v10.0.0, v11.0.0** — each with its correct net
  (v8.1.0-v10.0.0 embed nets in-repo; v11.0.0 uses omega-epoch14, the right one)
- **Velvet v4.1.0 → v7.1.0** (8 versions) — nets embedded in-repo
- Built on real M1/M2 Mac runners — no cross-compile hacks

## Already done (release v1.0.0)

5 ready binaries in the repo's **Releases** tab:
Fruit 2.1, Glaurung 2.1, Toga II, Ethereal 10.00, Xiphos (personalities)
