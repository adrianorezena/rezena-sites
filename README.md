# rezena-sites

Static sites for the Rezena apps (pt-BR and en). Plain HTML and CSS: no build, no JavaScript, no fonts or CDNs, no cookies, no trackers. Published at `apps.rezena.com.br` (see `CNAME`).

```
index.html      list of apps
template/       base.css (tokens, light and dark) and site.css (layout)
pawgo/          the Pawgo site (en at the root, pt-BR in pt-br/)
```

## Create the site of a new app
1. Copy `pawgo/` to `<app>/` (for example `mybesttrip/`).
2. Theme: in `template/base.css` the app color lives in `--app-primary` (+ `--app-primary-light`, `--app-on-primary`, dark variants). Either override them in a small `<app>/theme.css` linked after `site.css`, or change them directly if the template is forked. Check AA contrast in light and dark.
3. Replace `img/icon.png` (256 px) and the screenshots `history.png`, `home.png`, `stats.png`, `watch.png` (about 598x1300, each under 400 KB, English, light mode, no banners). Update `alt` text.
4. Edit the texts in every page of both languages: `index.html`, `privacy/`, `terms/`, `support/`, and the same under `pt-br/`. Keep each page linking to its other-language twin, the correct `<html lang>`, and the "Privacy, Terms, Support" footer.
5. Set the App Store link (`TODO app id` comment in the home pages): `https://apps.apple.com/app/id<ID>`.
6. Add a card for the app in the root `index.html`.
7. Check that relative links resolve and that no `src`/`href` points to an external resource (only clickable links).

Dark mode follows `prefers-color-scheme`. Keyboard focus is visible (`:focus-visible`).
