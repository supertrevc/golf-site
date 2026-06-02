# Jack Lambourne — BYU Web Project

A small static website built for the final web development project. No build step, no
frameworks to install — just open the files or drop them on GitHub Pages.

## Files

| File | What it is |
|------|------------|
| `index.html` | Professional home / portfolio (Bootstrap theme) |
| `resume.html` | HTML résumé (Bootstrap theme) |
| `scratch.html` | **From-scratch golf page** — hand-coded, this is the URL you submit |
| `styles.css` | Hand-written stylesheet used **only** by `scratch.html` |
| `app.html` | The web app — "Break Master" putting game (single file) |
| `site.css` | Styling for the professional pages |
| `assets/` | SVG images (hero, ball, favicon, monogram) |

## Put it online with GitHub Pages (≈5 minutes)

1. Create a new GitHub repo, e.g. `golf-site`.
2. Upload **all** of these files, keeping the `assets/` folder intact (drag the whole
   folder into GitHub's upload box, or use git).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, pick **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Save.
6. Wait ~1 minute. Your site appears at:
   `https://YOUR-USERNAME.github.io/golf-site/`

**The URL you paste into the assignment** (your from-scratch page) will be:

```
https://YOUR-USERNAME.github.io/golf-site/scratch.html
```

Open it on your phone too, to confirm it works for anyone.

> Note: the **YouTube video** and the **Tableau graph** only render on the hosted
> (online) version — that's expected, not a bug. They will not show if you open the
> file directly from your computer.

## Rubric checklist (all on `scratch.html` unless noted)

- ✅ Created from a blank HTML file (no Bootstrap on this page)
- ✅ Unordered list nested inside an ordered list — "How I play a hole"
- ✅ Non-Bootstrap image — `assets/golf-hero.svg`, `assets/golf-ball.svg`
- ✅ Embedded YouTube video — Pebble Beach flyover
- ✅ On-page anchor — the table-of-contents pills + "Back to top" links
- ✅ Custom background — fairway-green gradient/texture (in `styles.css`)
- ✅ Linked, from-scratch stylesheet with 4+ rules, font color, font family, 3+ positioning divs
- ✅ Live, interactive Tableau viz — "Drive for Show, Putt for Dough"
- ✅ Navigation back to the professional pages (Portfolio / Résumé)
- ✅ Web app linked from the scratch page (`app.html`)
- ✅ HTML résumé (`resume.html`)

## Optional swaps
- Replace `assets/headshot.svg` with a real photo (`headshot.jpg`) and update the
  `src` in `index.html` if you want your face on the portfolio.
- To use a different Tableau viz: open any viz on Tableau Public → **Share → Embed Code**,
  and paste it over the `<div class="tableauPlaceholder">…</div>` block in `scratch.html`.
