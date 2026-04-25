# PROMPT VAULT — Setup Guide

A premium-feel sales funnel for an AI prompt + side-hustle bundle. Single-file HTML, runs free on GitHub Pages, integrates with Square payment links.

## Files in this package

```
index.html             // Main sales page (public)
access-x9k2q.html      // Hidden post-purchase download page
README.md              // This file
```

## Step 1 — Build the actual product (1 weekend)

Before launching, you need the digital files customers will download. The site references six PDFs:

1. `PROMPT_LIBRARY_v4.7.pdf` — 500+ prompts in 12 categories
2. `INCOME_PLAYBOOKS.pdf` — 10 step-by-step income systems
3. `OUTREACH_TEMPLATES.pdf` — 87 cold outreach scripts
4. `SALES_PAGE_FRAMES.pdf` — 12 sales page structures
5. `CONTENT_SYSTEM.pdf` — Content repurposing engine
6. `FREE_TIER_STACK.pdf` — Free AI tool stack guide

**Generate the content with Claude or Gemini.** Sample meta-prompt:

> "Write 50 ChatGPT prompts for [category]. Each should be a complete prompt with placeholders in {brackets}, immediately usable, no fluff. Categories: cold email, sales copy, content writing, etc."

Run that 10x with different categories → you have 500 prompts. Format with a clean tool like Pandoc or paste into a Google Doc and export as PDF. Total time: 8-12 hours for the full bundle.

## Step 2 — Set up Square payment links

You need three payment links (one per tier).

1. Go to **Square Dashboard → Payments & Orders → Payment Links → Create Link**
2. Choose **Sell an item**
3. Create three items:
   - Starter — $17
   - Operator — $47
   - Empire — $97
4. **Critical**: For each link, click **Advanced Settings** and toggle **"Redirect to a website after checkout"** ON. Set the URL to:
   ```
   https://[your-username].github.io/[your-repo]/access-x9k2q.html
   ```
   (or your custom domain if you have one)
5. Save and copy each payment link (looks like `https://square.link/u/XXXXXX`)

## Step 3 — Wire up the site

Open `index.html` and find these three placeholders:

```
data-link="REPLACE_WITH_STARTER_SQUARE_LINK"
data-link="REPLACE_WITH_OPERATOR_SQUARE_LINK"
data-link="REPLACE_WITH_EMPIRE_SQUARE_LINK"
```

Replace each with your real Square payment link from Step 2.

In `access-x9k2q.html`, find the six `REPLACE_WITH_DOWNLOAD_URL_X` placeholders and replace each with a direct download URL for the matching PDF (Google Drive share links work; use the format `https://drive.google.com/uc?export=download&id=FILEID`).

Also update the support email — search for `support@example.com` in both files and replace.

## Step 4 — Deploy to GitHub Pages (free)

1. Create a new GitHub repo (public)
2. Upload `index.html` and `access-x9k2q.html` to the root
3. Repo Settings → Pages → Source: deploy from branch → `main` / `root` → Save
4. Wait 1-2 minutes. Your site is live at `https://[username].github.io/[repo]/`
5. Test by clicking through your own payment link with a real card (you can refund yourself in Square)

## Step 5 — Drive traffic

This is the actual job. The site is leverage; without traffic it sells nothing.

**Free traffic that actually works for digital products in 2026:**

- **TikTok / IG Reels** — Post 1-3 short videos a day showing prompts in action. "I asked Claude to write a sales page and it shipped this in 30 seconds" → CTA: link in bio. This is the highest-ROI channel for $17-$97 digital products right now.
- **Twitter/X** — Build a thread library. "10 ChatGPT prompts that print money" → final tweet links to the vault. Threads >> tweets for this.
- **Reddit** — r/Entrepreneur, r/SideHustle, r/sales, r/freelance. Don't drop links. Give value (a few prompts free). Put the vault in your bio.
- **YouTube Shorts** — Same content as TikTok, second audience.
- **Etsy / Gumroad listings** — List the same product on these marketplaces too. They have built-in buyer traffic. Etsy especially loves digital prompt packs and ranks well in 2026.

**Realistic numbers**: with consistent daily posting, expect first sales in 2-4 weeks. A working creator selling a $47 prompt pack typically lands $500-$5K/month within 90 days. The site doesn't make money — the marketing makes money.

## Step 6 — Iterate

Once you have ~10 buyers, ask each for a real testimonial. Replace the placeholder testimonials in `index.html` with their actual quotes. Real testimonials roughly double conversion rate.

Track which payment link gets clicks vs. converts. If Operator (the middle tier) isn't ~60-70% of revenue, the price gap is wrong — adjust.

## Honest expectations

- Site cost: $0 (GitHub Pages free)
- Domain (optional but recommended): ~$12/year via Namecheap
- Square fee: 2.9% + $0.30 per transaction
- Profit margin per sale: ~96%
- Effort to build product: one weekend
- Effort to launch: 30 minutes after the product exists
- Effort to actually make money: ongoing — daily content, 30-90 day ramp

The site is genuinely production-grade. It will not be the bottleneck. Marketing and the quality of the actual product will be.

Good hunting.
