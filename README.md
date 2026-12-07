# singaballs.com

Landing page of **Singaballs Countryball Beatbox**. Plain static HTML/CSS, no build step, served by GitHub Pages from `main`.

- `index.html`, `privacy.html`, `terms.html`, `404.html`, `style.css`
- `CNAME` — custom domain `singaballs.com`

## Replacing pictures

All art lives in `img/` and can be swapped file-for-file (keep the names, or edit the one place listed):

| What | File(s) | Where it is referenced |
|---|---|---|
| Logo (draft v4, transparent) | `img/logo.webp` (hero), `img/logo-small.webp` (header of inner pages) | `index.html` `.hero-logo`; `.logo` in other pages |
| Gameplay screenshot in the phone | `img/screen-gameplay.webp` (9:16) | `index.html`, `.phone` |
| Singing characters in the moving band | `img/balls/<code>.webp` (transparent) | `data-balls` list in `index.html` |
| Link preview (Telegram, social) | `img/og.png` (1200x630) | `og:image` in every page head |
| Favicon | `img/favicon.png` (192x192) | `<head>` |

Art comes from the game repository (st-VALVe/AimDev). Font: Fredoka One (SIL Open Font License).

## Local preview

```
py -m http.server 8080
```
