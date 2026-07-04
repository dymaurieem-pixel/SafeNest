# SafeNest — your aging-in-place affiliate site

A fast, static affiliate website for the **aging-in-place / senior home-safety** niche.
No build step, no database, no monthly hosting bills. Everything is plain HTML + one CSS file,
so it loads fast (good for SEO) and you can host it for **$0**.

This README is your operating manual. The honest truth up front: **building the site was the
easy 10%. The other 90% is publishing good content and getting traffic — that's the real work,
and it pays off over months, not days.** Here's exactly what to do.

---

## What's in here

```
safenest/
├── index.html                        # Homepage
├── about.html                        # About page (builds trust — important for Google)
├── affiliate-disclosure.html         # FTC-required disclosure
├── privacy.html                      # Starter privacy policy
├── robots.txt                        # Tells search engines they can crawl
├── sitemap.xml                       # List of pages for search engines
├── assets/style.css                  # All styling (edit colors at the top)
└── guides/
    ├── best-medical-alert-systems.html   # Your first cornerstone article
    └── _TEMPLATE.html                    # Copy this to make new articles
```

---

## Step 1 — See it locally (2 minutes)

Just double-click `index.html` to open it in your browser. That's it — it works offline.
(For links to behave exactly like the live site, you can run a tiny local server, but it's optional.)

---

## Step 2 — Put it online for free (about 20 minutes)

**Recommended: Cloudflare Pages** (free, fast, free SSL, gives you a `your-name.pages.dev` address).

1. Make a free account at <https://github.com> and a free account at <https://pages.cloudflare.com>.
2. Create a new GitHub repository and upload this whole `safenest` folder to it
   (GitHub's website has an "upload files" button — no command line needed).
3. In Cloudflare Pages: **Create a project → Connect to Git → pick your repo**.
4. Build settings: leave the build command **empty**, set the output directory to **`/`** (root). Deploy.
5. You now have a live site at `https://something.pages.dev`. 🎉

*Alternative free hosts: GitHub Pages, Netlify, Vercel — any of them work the same way for static files.*

### Optional: a real domain (the only thing that costs money)
A custom domain like `safenestguide.com` is ~$10–12/year (Cloudflare, Namecheap, Porkbull, etc.).
Not required to start — you can launch on the free `.pages.dev` address and add a domain later.
A real domain does help trust and ranking, so it's a good first $12 to spend once you're committed.

---

## Step 3 — Replace the placeholders (find & replace)

Search the whole folder for these and replace them:

| Placeholder | Replace with |
|---|---|
| `YOUR-DOMAIN.pages.dev` | your real address (e.g. `safenestguide.com`) |
| `hello@YOUR-DOMAIN.com` | a real contact email you check |
| `#REPLACE-WITH-YOUR-AFFILIATE-LINK` | your affiliate links (see Step 4) |
| `Guardian Home & Go`, `BayWatch Mobile`, etc. | **real product names once you sign up** (see note below) |

> ⚠️ **About the product names:** the products in the first article are realistic *placeholders*
> so the page looks finished. Before you publish for real, swap in actual products you've signed
> up to promote and verified the details/pricing for. Recommending fake products will get you
> nowhere and can get accounts banned. Ask Claude to help rewrite the article around real products.

---

## Step 4 — Sign up for affiliate programs (free)

You earn money by linking to products through these programs. All are free to join:

- **Amazon Associates** (<https://affiliate-program.amazon.com>) — easiest start; lots of senior-safety
  products. Note: you usually must make a few sales within ~180 days to keep the account.
- **Medical alert companies** — many (Bay Alarm Medical, Medical Guardian, MobileHelp, etc.) run their
  own affiliate programs, often via networks like **Impact**, **ShareASale**, or **CJ**. These pay far
  more per sale than Amazon. Search "[company name] affiliate program".
- **ShareASale / Impact / CJ** — affiliate networks where you apply to many programs in one place.

Once approved, you'll get unique tracking links. Paste them where you see
`#REPLACE-WITH-YOUR-AFFILIATE-LINK`.

---

## Step 5 — Publish content regularly (this is the actual job)

Search traffic is what turns this into income, and Google rewards sites that publish helpful,
genuine content consistently. A realistic plan:

- **Aim for 1–2 new guides per week** for the first few months.
- Target specific buyer searches: *"best fall detection watch for seniors"*, *"medical alert systems
  with no monthly fee"*, *"are stair lifts worth it"*, *"best smart doorbell for elderly parents"*.
- Each guide: solve the reader's problem honestly, compare real options, be upfront about downsides.
- Avoid thin, mass-produced AI spam — Google actively demotes it, and it won't convert.

### To add a new article (easy way)
Just tell Claude: **"Add a new SafeNest article on `<topic>`."** Claude will copy the template,
write the draft, fill in SEO tags, and add it to the sitemap. You review it, add real affiliate
links, and publish.

### To add one by hand
1. Copy `guides/_TEMPLATE.html` to `guides/your-topic.html`.
2. Replace the ALL-CAPS placeholders.
3. Add a `<url>` entry for it in `sitemap.xml`.
4. Add a link to it on `index.html` (in the cards section).
5. Upload to GitHub — Cloudflare redeploys automatically.

---

## Step 6 — Get found (free distribution)

1. **Google Search Console** (<https://search.google.com/search-console>) — free. Add your site,
   submit your `sitemap.xml`. This tells Google you exist and shows what people search to find you.
2. **Bing Webmaster Tools** — same idea, takes 2 minutes.
3. **Be helpful where your audience already is** — relevant subreddits (r/AgingParents,
   r/CaregiverSupport), Facebook caregiver groups, Quora. Genuinely answer questions and link your
   guide *only when it truly helps*. Spamming gets you banned and doesn't work.
4. **Free analytics** — add Cloudflare Web Analytics or Google Analytics so you can see what's working.

---

## Your "check-in" routine (what you actually do once it's running)

- **Weekly:** publish 1–2 new guides (or ask Claude to draft them). Share one helpfully in a community.
- **Monthly:** open Search Console — which pages get impressions? Improve/expand those. Check that
  affiliate links still work and prices/products are current.
- **Quarterly:** refresh your best articles (update the year, prices, picks). Freshness helps ranking.

That's the model: I (Claude) help you produce and maintain the content; you handle the accounts,
publish, and keep an eye on the numbers.

---

## Honest expectations

- **Months 1–3:** little to no traffic. This is normal. You're building the library Google indexes.
- **Months 3–9:** if you've published consistently, pages start ranking and traffic + first commissions
  trickle in.
- **Months 9+:** with 30–50+ solid guides, this can become a meaningful, low-maintenance income stream.

Most people quit in month 2. The ones who win just keep publishing useful guides. That's the whole secret.
```
