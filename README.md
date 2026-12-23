# portfolio

Anoushka Vats — personal site. Static: `index.html` renders everything from `content.json`, so copy changes only need that file.

## Design system (v2)
- **Colour:** concrete-black base with crimson and jade. Every shade in a family shares one OKLCH hue (neutral + crimson = 20, jade = 165). Tokens live at the top of the `<style>` block.
- **Type:** Instrument Serif (display, 1.75rem and up only), Instrument Sans (text, weight 400+), Geist Mono (labels and code, slashed zero). All self-hosted in `/fonts`, SIL Open Font License.
- **Rules kept in the code:** eased gradient stops instead of linear ones, shadows tinted to the surface they sit on, highlights that overhang the words, hanging quote marks, button labels that never wrap, a focus ring that is never removed, no sideways scrolling, `svh` units for the hero, and only transform/opacity animation.

## Link previews
`og.png` (1200×630) and the meta tags in `index.html` use the absolute URL `https://portfolio-rosy-sigma-hljh1tof7y.vercel.app/`. If the site moves to a custom domain, update `canonical`, `og:url`, `og:image`, `twitter:image` and the JSON-LD block.
