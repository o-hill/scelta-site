# scelta-site

Public homepage, privacy policy, and terms of service for [Scelta](https://oliverhill.io/scelta-site/).

Static HTML and CSS, published with GitHub Pages from `main` (root). No build step.

Because the `o-hill` user site already uses the custom domain `oliverhill.io`, this project site is served at that host. `https://o-hill.github.io/scelta-site/` redirects there.

- Home: https://oliverhill.io/scelta-site/
- Privacy: https://oliverhill.io/scelta-site/privacy.html
- Terms: https://oliverhill.io/scelta-site/terms.html

## Google Auth Platform

In Google Cloud (Google Auth Platform → Branding), use:

- Home page: `https://oliverhill.io/scelta-site/`
- Privacy policy: `https://oliverhill.io/scelta-site/privacy.html`
- Terms of service: `https://oliverhill.io/scelta-site/terms.html`
- Authorized domain: `oliverhill.io`

Enter `oliverhill.io`, not `github.io`. (`github.io` is on the public suffix list, so if you ever used the github.io host directly the authorized domain would be `o-hill.github.io` — but that host now redirects here.)

### Verifying ownership in Google Search Console

Google may ask you to verify that you own the authorized domain before branding URLs will stick.

The easiest path, if you already manage `oliverhill.io` in DNS (Cloudflare), is a **Domain** property for `oliverhill.io` and a DNS TXT record. That verifies the authorized domain itself.

To verify only this site as a **URL prefix** property for `https://oliverhill.io/scelta-site/`:

1. Open [Google Search Console](https://search.google.com/search-console) and add that prefix.
2. Choose either:
   - **HTML tag:** paste the `<meta name="google-site-verification" content="…">` tag into `index.html` where the comment marks the spot, commit, and push to `main`. Wait a minute for Pages to update, then click Verify.
   - **HTML file:** drop the `google*.html` file Search Console gives you into this repo’s root, commit, and push, then click Verify.

Once you have the token or file from Search Console, it can be added here and pushed.
