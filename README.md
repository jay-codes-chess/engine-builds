# Engine Builds — Mac (arm64)

Cross-compiled chess engines for Brendan's M1 Max MacBook Pro.

## Ready binaries (built from this VPS, verified arm64 Mach-O)

| Engine | Version | Size | Notes |
|--------|---------|------|-------|
| `fruit-2.1-macos-arm64` | Fruit 2.1 | 167KB | The 2005 classic |
| `glaurung-2.1-macos-arm64` | Glaurung 2.1 | 907KB | Stockfish's ancestor |
| `toga-macos-arm64` | Toga II | 399KB | Old tournament fighter |
| `ethereal-10.00-macos-arm64` | Ethereal 10.00 | 157KB | Modern, strong |
| `xiphos-macos-arm64` | Xiphos (personalities) | 189KB | 25 personalities, POPCNT |

## GitHub Actions build (Rust engines)

Viridithas + Velvet are built natively on GitHub's Apple Silicon runners —
run the **"Build Mac Engines"** workflow from the Actions tab to get:
- viridithas v11.0.0 (with correct omega-epoch14 net)
- velvet v7.1.0 (net embedded in repo)

## Gatekeeper note

Binaries built outside the Mac App Store are unsigned — first launch:
right-click → Open → Open, or `xattr -d com.apple.quarantine <binary>`.
