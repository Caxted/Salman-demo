# Salman-demo

Editorial one-page site for **Salman Perfumes** — a bukhoor house in Deira, Dubai.

Single self-contained `index.html`. No build step, no dependencies to install: all
imagery is embedded as WebP data URIs and the logo is inlined as vector SVG
extracted from the brand PDF.

## Run

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. Serving over HTTP matters — opening the file
directly works, but a server is how the encoding and asset paths get exercised.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole site — markup, styles, scripts and assets |
| `Salman.pdf` | Brand logo artwork, source of the inlined SVG |
| `ChatGPT Image ... 04_07_42 PM.png` | Product photograph on the limestone plinth |
| `ChatGPT Image ... 10_48_33 AM.png` | Earlier three-pillar product shot (superseded) |

## Design

- **Palette** — 70% ivory `#F3F0E8`, 15% charcoal `#171614`, 10% taupe `#766C5B`,
  5% antique bronze `#9A7840`. Deliberately no bright gold in the interface.
- **Type** — Cormorant Garamond (display), Archivo (UI), Reem Kufi (Arabic).
- **Hero** — asymmetric: editorial column left, product centre-right on its
  plinth, monumental `SALMAN` wordmark bleeding across the base in a gold-to-black
  metallic gradient, layered behind the product.
- **Motion** — Lenis smooth scroll, line-masked headings, per-character wordmark
  reveal, scroll-linked parallax, canvas smoke. All disabled under
  `prefers-reduced-motion`.

## Notes for whoever picks this up

Contact details are placeholders — `hello@salmanperfumes.ae` and
`+971 00 000 0000`. The burner range (names, sizes, prices) lives in one
`BURNERS` array near the bottom of `index.html`, as do the marquee terms.
