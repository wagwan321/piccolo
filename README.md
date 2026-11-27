# Piccolo Me website redesign

Home page redesign for [Piccolo Me](https://piccolome.com.au), the family-owned Australian coffee and quick-service chain.

## View it

Run a local static server from this folder, then open the page:

```
python -m http.server 5317
```

- Chosen design: http://localhost:5317/mockups/b-catalogue/
- All three original directions: http://localhost:5317/mockups/

## What's here

- `mockups/b-catalogue/index.html`: the chosen home page (self-contained HTML, CSS and JS; GSAP, ScrollTrigger and Lenis from CDN). Earlier iterations are kept as `index.v1.html` to `index.v4.html`.
- `mockups/a-shopfront`, `mockups/c-build`: the two other directions explored.
- `assets/web`: AI-generated product cutouts (Higgsfield), each with its generation prompt in a `.json` sidecar.
- `assets/photos/web`: Piccolo Me's own photography from their website and public Instagram, each with its source in a `.json` sidecar.
- `assets/brand`: the official Piccolo Me logo (from their ordering site).
- `PRODUCT.md`, `DESIGN.md`: product context and the design system.

Photography and the logo belong to Piccolo Me; use them with the client's permission.
