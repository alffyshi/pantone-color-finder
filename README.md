# Pantone Color Finder

A free, dependency-free Pantone color lookup tool for print and packaging professionals.
Pick any color, paste a HEX code, or type a Pantone number to find the closest
**PANTONE Solid Coated (C-series)** references ranked by ΔE (CIE76).

The entire app is a single `index.html` file with the color library and the Star Color
logo inlined — no build step, no external API, no jQuery, no network requests. It works
offline and can be hosted anywhere (GitHub Pages, any static host, or opened directly from disk).

## Features

- **Search by Pantone number** — e.g. `186`, `PANTONE 186 C`, `300`
- **Search by HEX / color picker** — shows the 5 nearest Solid Coated shades with ΔE
- **ΔE ranking labels** — Near-identical (≤ 2), Close match (≤ 5), Approximate (> 5)
- **Copy to clipboard** — one click copies the Pantone number or HEX value
- **Browse the full library** — 907 PANTONE Solid Coated references with live number filter
- **Responsive** — works on desktop and mobile
- **Zero dependencies** — a single HTML file, fully offline

## Usage

Open `index.html` in any modern browser, or visit the deployed GitHub Pages site.

## Calculation

Colors are converted from sRGB to CIE L\*a\*b\* (D65) and compared with the
CIE76 ΔE formula:

```
ΔE = √((L1−L2)² + (a1−a2)² + (b1−b2)²)
```

On-screen values are sRGB approximations of the Pantone library; many Pantone shades sit
outside the screen gamut, so a physical drawdown proof is always required for a final match.

## Data

`PMS_DATA` contains 907 PANTONE Solid Coated references in `NUMBER|HEX` form, sourced
from the color matching widget on
[starcolor-ink.com/color-management](https://www.starcolor-ink.com/color-management/#pms-widget).

Coverage is the C-series only. TCX/TPX (textile/plastics) and Uncoated (U) colors are not included.

## Deploy to GitHub Pages

1. Push `index.html` and `README.md` to a public repository.
2. In the repository, go to **Settings → Pages**.
3. Set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save and wait for the build to finish; the tool is available at
   `https://<username>.github.io/<repo>/`.

## Disclaimer

PANTONE® is a registered trademark of Pantone LLC. This tool is an independent
pre-selection reference and is not affiliated with or endorsed by Pantone LLC.
Final colors must be confirmed with a physical proof on the target substrate.

## License

MIT
