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
- **Type** — Cormorant Garamond (display prose and the wordmark), Archivo (UI
  and the hero description), Reem Kufi (Arabic).
- **Hero** — asymmetric: a short account of the majlis service top-left, held to
  36ch so it clears both the wordmark below and the burner to its right; product
  centre-right on its plinth; monumental `SALMAN` wordmark spanning the base in a
  gold-to-black metallic gradient, layered behind the product at every width. On
  mobile the burner and the wordmark share a single grid cell, each `align-self:
  center`, so the name always crosses the middle of the burner — its narrowest
  point, where the letters stay readable. The column is `minmax(0,1fr)`: plain
  `1fr` has a min-content floor that the `white-space:nowrap` wordmark blows past.
  That wordmark
  is the page's `h1`. `fitWord()` sizes it to fill its box, so the box width and
  `.word`'s `padding-inline` — never a font-size — decide how wide it runs.
- **Motion** — Lenis smooth scroll, line-masked headings, per-character wordmark
  reveal, scroll-linked parallax, canvas smoke. All disabled under
  `prefers-reduced-motion`.
- **Booking** — every `Book Now` (nav, mobile menu, closing CTA) opens the same
  `<dialog id="book">`. It validates client-side, then swaps the form for a
  confirmation panel carrying a reference and a summary.

## Notes for whoever picks this up

Contact details are placeholders — `hello@salmanperfumes.ae` and
`+971 00 000 0000`. The burner range (names, sizes, prices) lives in one
`BURNERS` array near the bottom of `index.html`.

**The booking form does not submit anywhere.** There is no server behind this
page, so a request is never transmitted — the confirmation panel says so plainly
and offers a prefilled `mailto:` as the way out. Wiring it to a real endpoint
means replacing the body of the `bookForm` submit handler in `index.html`.
