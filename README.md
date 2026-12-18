# GROW at SEL — favor.church/sel/grow

**Coming Soon** page for GROW at Favor Church Seoul — Favor Church's
discipleship pathway (Foundation · Freedom · Purpose) — with the Favor Seoul
header/footer and a Korean (한국어) translation.

Standalone split of [`sel.html`](https://github.com/favorchurch/grow/blob/main/sel.html)
from the [grow](https://github.com/favorchurch/grow) repo (commit `ea53e1d`,
2026-12-17), for deploying at `favor.church/sel/grow`. Hand-built from Canva
design `DAHckEXn1Ws` ("GROW Website") — the design is view-only, never edit
it. WordPress is never modified; this page is standalone.

## Structure

- `index.html` — the coming soon page (menu, campus selector, and the
  ENG/KOR language tabs are all CSS-only — no JavaScript)
- `css/style.css` — styles (same file as the grow repo; includes the main
  page's rules, harmless here, keeps the two repos easy to sync — except the
  `ENG/KOR language tabs` section, which exists only in this repo)
- `images/` — official white GROW lockup SVG, Seoul and Favor header logos

Fonts load from Google Fonts (Anton + Inter; Noto Sans KR).

## Notes

- The **ENG / KOR tabs** switch the coming-soon text between English and the
  한국어 translation (radio-input CSS hack, ENG is the default). The VISIT
  FAVOR SEL button shows in both languages.
- Canonical URL: `https://favor.church/sel/grow`; the page carries
  `<meta name="robots" content="noindex">` until it goes live.
- The **VISIT FAVOR SEL** button and all menu/footer links point at the live
  Favor Seoul site (`favor.church/sel/…`).
- All asset paths are relative, so the page works from any subpath (e.g.
  `favor.church/sel/grow/`) or subdomain deployment.
