# Mythara: Rise of Dragons

Game RPG fantasi fiksi 2D top-down di browser (Godot 4.8, landscape).
Build web teroptimasi: loader v3 dengan retry, fallback, indikator fase,
wasm gzip berpart (unduhan pertama ±14,66 MB), file kanonis untuk cache lama.

## Deploy GitHub Pages

1. Push folder ini ke repo publik `mythara-rise-of-dragons` (branch `main`).
2. Settings → Pages → Build and deployment → Source: **GitHub Actions**.
3. Workflow `.github/workflows/pages.yml` otomatis deploy tiap push ke `main`.
4. URL final: `https://<username>.github.io/mythara-rise-of-dragons/`

Catatan: file terbesar `assets/index.wasm` 32 MB (fallback mode aman),
di bawah batas 100 MB GitHub. `.nojekyll` disertakan. Godot single-thread,
tidak butuh COOP/COEP. GitHub Pages menyajikan `.wasm` sebagai
`application/wasm`.
