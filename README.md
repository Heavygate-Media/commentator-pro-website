# Commentator Pro website

Four plain HTML pages in `docs/`, served by GitHub Pages. There is no build step: edit the HTML directly. All pages share `docs/style.css`, and each carries its own copy of the header and footer.

It will live at https://commentator.pro. The domain isn't attached yet: that needs its DNS at Cloudflare changed first, then `docs/CNAME` added with `commentator.pro` in it.

The app's paywall will link to `/terms/` and `/privacy/`, so don't move them.
