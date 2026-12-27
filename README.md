# Home Renovation Visualizations

Interactive 3D architectural walkthrough and 2D floorplan study.

**Target URL:** [https://reno.alastairlewis.com](https://reno.alastairlewis.com)

## What's Inside

- **`public/index.html`** — Interactive Three.js 3D walkthrough with a live switch across:
  - **Phase 1 · Path A Kitchen** (`18'6" × 8'` expanded galley, pass-through bar toggle, live cabinet/counter/floor/lighting swaps)
  - **Year 10 · Main Floor (Option 3)** (no garage, driveway + side mudroom door, 15'-wide kitchen + island, main-floor office, 31'6" rear great room)
  - **Year 10 · Upstairs** (3 bedrooms total — unsplit 14'3" existing front bedrooms + dormer 4-pc bath + rear King Primary Suite, Spa Ensuite, Walk-In Closet & 2nd-floor laundry)
- **`public/floorplans.html`** — Scaled 2D comparison sheets for Phase 1 and Year-10 options.

## Local Preview

Open `public/index.html` directly in any modern browser, or serve locally:

```bash
python3 -m http.server 8000 --directory public
```

## Deployment

Deploys automatically to **GitHub Pages** via `.github/workflows/deploy.yml` on pushes to `main` (mirroring `alastair-lewis/portfolio-2026`).

### Custom Domain DNS (Cloudflare)

Add a single `CNAME` record in Cloudflare DNS for `alastairlewis.com`:

| Type | Name | Target | Proxy Status |
|---|---|---|---|
| `CNAME` | `reno` | `alastair-lewis.github.io` | DNS only (grey cloud) while GitHub provisions TLS, then optional proxy |
