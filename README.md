# GYAN MARKET

A responsive, static website concept for GYAN MARKET, founded by Vedant Shukla. It uses plain HTML, CSS, and JavaScript, so it can be previewed without a build step or framework installation.

## Preview

Open `index.html` in a browser, or serve this directory with any static web server. For example, `python -m http.server 8000` and visit `http://localhost:8000`.

## Files

- `index.html` — semantic landing page, SEO metadata, and Organization structured data.
- `styles.css` — responsive design system, light/dark modes, motion, and component styles.
- `app.js` — course catalogue data, filtering/search, intro, theme, mobile navigation, and enquiry interactions.
- `favicon.svg`, `robots.txt`, `sitemap.xml` — basic site metadata assets.

## Content and configuration

Course examples, titles, summaries, prices, categories, and instructor names are sample catalogue content in the `courses` array in `app.js`. Replace them with verified course details before launch. Replace `gyanmarket.example` in the canonical URL, sitemap, robots file, and JSON-LD with the production domain. The support address `hello@gyanmarket.example` is also a sample and should be changed to an active inbox.

There are no API keys or secrets in this static site. No environment variables are needed to preview it.

## Launch boundary

This is a front-end launch concept, not a connected LMS or commerce backend. The course enquiry action opens an email draft; the newsletter form displays an acknowledgement without storing an address. Login, account creation, OTP, dashboards, lesson playback, progress tracking, certificates, coupons, checkout, UPI/cards, tax calculation, order verification, refunds, instructor tools, and admin workflows require server-side services and have intentionally not been represented as working production features. Before taking payments or personal data, connect secure identity, database, payment, content hosting, email, consent, and support services; implement server-side authorization and order/payment verification; and publish real privacy, terms, and refund policies.

## Extending the site

The current page is a single-page site with anchor navigation. Keep the visual tokens in `:root` and `[data-theme="dark"]` in `styles.css` and course content in `app.js`. When adding translated pages, keep document language metadata accurate and provide localized UI strings. Use real photography/illustrations only with appropriate rights and descriptive alternative text.
