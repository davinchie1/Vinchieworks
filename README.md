# adeaderele.com

Website for **Ade Aderele**, North Atlanta real estate agent with HomeSmart. Tagline: *Real estate made decisive*.

Live site: https://adeaderele.com (hosted on Vercel, which deploys automatically from the `main` branch of this repository).

## What's here

| File | What it is |
|---|---|
| `index.html` | The website (one page: Buy, Sell, Invest, Relocate, Explore, Win, About, Contact) |
| `privacy.html` | Privacy policy, linked from every form and the footer |
| `images/` | Photos and logos |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index |
| `.vercelignore` | Keeps this README out of the published site |

## How things are wired

- **Forms:** all five forms send to Formspree (`https://formspree.io/f/moedbkep`), which emails each lead to info@adeaderele.com with its own subject line ("New lead: Home valuation" and so on). The endpoint is set once, in `FORM_ENDPOINT` near the bottom of `index.html`.
- **Analytics:** Google Tag Manager container `GTM-K65SG4DX` is on both pages. A successful form send pushes a `generate_lead` event to the data layer. Any new page needs both Tag Manager snippets (head and noscript).
- **Fonts:** Cinzel (headlines) and Jost (body), both free Google Fonts.

## Making changes

1. Edit the file on GitHub (pencil icon) or locally, then commit to `main`.
2. Vercel redeploys within a minute or two. Check the **Deployments** tab in Vercel.
3. If you add a page, add it to `sitemap.xml` and update the `<lastmod>` date.
