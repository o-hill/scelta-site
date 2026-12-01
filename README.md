# scelta-site

Public homepage, privacy policy, and terms of service for [Scelta](https://o-hill.github.io/scelta-site/).

Static HTML and CSS, published with GitHub Pages from `main` (root). No build step.

- Home: https://o-hill.github.io/scelta-site/
- Privacy: https://o-hill.github.io/scelta-site/privacy.html
- Terms: https://o-hill.github.io/scelta-site/terms.html

## Google Auth Platform

In Google Cloud (Google Auth Platform → Branding), use:

- Home page: `https://o-hill.github.io/scelta-site/`
- Privacy policy: `https://o-hill.github.io/scelta-site/privacy.html`
- Terms of service: `https://o-hill.github.io/scelta-site/terms.html`
- Authorized domain: `o-hill.github.io`

`github.io` is on the public suffix list, so Google accepts `o-hill.github.io` as the authorized domain (not `github.io`).

### Verifying ownership in Google Search Console

Google may ask you to verify that you own this site before the authorized domain or branding URLs will stick.

1. Open [Google Search Console](https://search.google.com/search-console) and add a **URL prefix** property for `https://o-hill.github.io/scelta-site/`.
2. Choose either:
   - **HTML tag:** paste the `<meta name="google-site-verification" content="…">` tag into `index.html` where the comment marks the spot, commit, and push to `main`. Wait for Pages to update, then click Verify.
   - **HTML file:** drop the `google*.html` file Search Console gives you into this repo’s root, commit, and push, then click Verify.
3. If Google instead requires verification of the **domain** `o-hill.github.io` (the host, not this subpath), an HTML file or meta tag on this project site is not enough, because it is served under `/scelta-site/`. In that case create a user site repo named `o-hill/o-hill.github.io`, publish it to Pages, and place the verification file (or a page with the meta tag) at `https://o-hill.github.io/`. DNS TXT verification is not available for a `*.github.io` user site you do not control at the DNS layer.

Once you have the token or file from Search Console, it can be added here and pushed.
