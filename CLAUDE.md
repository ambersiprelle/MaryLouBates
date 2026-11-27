# Mary Lou Bates — Development Instructions

## Overview
Personal/bio site for Mary Lou Bates — author, rose enthusiast, Antarctic memoir in progress. Static site recreated from maryloubates.com.

**Live:** https://maryloubates.com/ (Fly app marylou-bates)
**Repo:** ambersiprelle/MaryLouBates

## Key Details
- **Branch:** main
- **Stack:** F# Falco 5.1 / .NET 10, serving static files from `wwwroot/`, plus `/contact` and the book news signup
- **Deploy:** `fly deploy` (direct, no CI)
- **Fly org:** personal
- **Region:** iad
- **Pages:** 6 (index, book, timeline, 2009-american-rose-annual, 2015-american-rose-annual, faq) + privacy (noindex)
- **Assets:** `wwwroot/` contains all HTML, css/, js/, images/, robots.txt, sitemap.xml

## SEO Status
Full sweep done: robots.txt, sitemap.xml (5 URLs), OG + Twitter tags, canonicals, **Person** JSON-LD on homepage (not Organization — this is a bio site).
10/23: www → apex 301 (Program.fs); Article JSON-LD on both rose-annual pages (author → `#person` on homepage); article titles lead with the article name; sitemap lastmod bumped (bump it whenever pages change).
11/16: faq.html (8 Q&As + FAQPage JSON-LD, footer link "Questions" on every page, in sitemap + llms.txt); direct-answer opening line in the home About text; Person knowsAbout.
NOT done (needs Amber's logins): Google Search Console + Bing Webmaster for maryloubates.com — site was not appearing in search as of 10/23. 11/27: book.html ("The Book", for agents: pitch line, her four seasons from the timeline, author credits, agent/editor inquiries, book news signup with source=book; Book JSON-LD, author → #person); linked in every nav + footer, home About, sitemap, llms.txt. Title: Love Letters from Antarctica (Amber 11/27). 11/27 from the 10/1/26 + 11/19/26 proposals in Dropbox (/Manuscript/Proposal): manuscript COMPLETE, ~76,000 words (11/19 proposal; 10/1 said 80,000), letters with transcriptions, book 1 of 2 (book 2: Antarctica: Where the Icy Winds Blow); her seasons 1981-82 South Pole, 82-83 + 83-84 Siple, 84-85 Beardmore; Master Rosarian + Horticulture Judge (ARS). Still needed (HTML comment in book.html): recent comps, excerpt, headshot, (byline decided: Mary Lou Bates, Amber 11/27). Never fill these with guesses.

## Notes
- Custom domain `maryloubates.com` is live (Fly certs issued for apex + www); Resend domain verified 10/23 (key + domain in Amber's Resend account); every email sent is listed at resend.com/emails
- Contact form: `POST /contact` → Resend email to CONTACT_TO_EMAIL (marybatesroses@gmail.com)
- **Book news signup** (`#news` on the homepage), single step (Amber 10/23: no confirmation email):
  - `POST /subscribe` adds the reader as confirmed in SQLite (`/data/mlb.db`, Fly volume `mlb_data`) and emails Mary Lou "New reader signed up"; the reader gets a welcome email (link to the 2009 article + unsubscribe)
  - Contact form senders get a "Thank you for your note" auto-reply with the same article link (reply-to = Mary Lou)
  - `GET /subscribe/confirm?t=` only honours confirm links sent during the brief double opt-in version
  - `GET /unsubscribe?t=` one-click unsubscribe — put this link (per-subscriber token) in every news email
  - `GET /admin/subscribers.csv` — basic auth `admin` / `ADMIN_PASSWORD` secret; 404 until that secret is set
  - Page shows `?news=confirmed|already|unsubscribed|err` messages (js/main.js)
- **Bot defence** (`Spam.fs`, 10/24, after bot contact posts were triggering junk Resend mail): both forms need the honeypot empty, a signed `ft` token fetched by js/main.js from `GET /form-token`, ≥3 s since page load, ≤3 forms per IP per hour, and (contact) no links. Dropped posts get the normal thank-you redirect and send nothing; `fly logs` shows `[spam] dropped ... : <reason>`. If junk continues, next step is Cloudflare Turnstile.
- Substack (10/27): https://marybatesroses.substack.com (@marybatesroses). Linked from the contact section, every footer, the Person JSON-LD `sameAs` and llms.txt. Open question: whether book news moves to Substack.
- Personal site: do NOT route signups through the ChiAha gateway proxy / ActiveCampaign
- Rose Annual article pages contain recreated text; original published words not yet substituted
