# Commentator Pro website

Five plain HTML pages in `docs/`, served by GitHub Pages. There is no build step: edit the HTML directly. All pages share `docs/style.css`, and each carries its own copy of the header and footer.

It lives at https://commentator.pro (the domain is set in `docs/CNAME`, and its DNS is at Cloudflare). Leave the MX, TXT and `sig1._domainkey` records there alone: they run the support email.

The app's paywall will link to `/terms/` and `/privacy/`, so don't move them.

`/subscription/` gives the UK prices, trial, renewal, reminders and cooling-off rights. Keep it in step with App Store Connect and Apple's UK Media Services Terms.
