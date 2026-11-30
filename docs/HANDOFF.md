# Handoff: ForEyes Books & Billing website

Written 2026-11-30 at the end of the session that built the site. Read this
first in a new session. `docs/rebrand-working-files/STATUS.md` has the build
status and what each review found; this file has what only lived in the
conversation.

## State

- Rebrand of ForEyes Solutions to **ForEyes Books & Billing** (legal entity:
  For Eyes Solutions, LLC; the DBA filing was still pending). Two flagship
  services, **Bookkeeping** and **Insurance Billing**; three minor ones,
  **Accounts Payable**, **Payroll**, **Practice Consulting**. Tax services were
  dropped on purpose.
- Everything is on branch `claude/adoring-feynman-7ggmjv` of
  `foreyesnate/foreyes-website`, pushed. Preview:
  https://boisterous-crisp-7eee06.netlify.app/ (rebuilds on each push; it is
  access-protected, so it returns 401 to scripts).
- At the last commit: production build passes (37 static pages), `tsc --noEmit`
  and `eslint src` clean, 30-page crawl clean.

## Standing rules

- Push only to `claude/adoring-feynman-7ggmjv`. **Do not open a pull request
  until the owner asks.** Do not touch `main`.
- Commit messages end with the attribution lines the session gives. Put no
  model names anywhere else (code, comments, commits, docs).
- AGENTS.md applies: this is a newer Next.js (16) than most training data. Read
  `node_modules/next/dist/docs/` before using an API you are unsure of.
  Known gotchas are in `docs/rebrand-working-files/research/nextjs-conventions.md`
  (params are Promises, `<Image priority>` is deprecated, `next lint` is gone:
  run `npx eslint src`).
- **The owner is cost-sensitive.** Say what you plan to run and roughly how long
  before launching multi-agent reviews. Past estimates ran 2 to 3 times short:
  whole-site review passes took 2 to 3 hours each, one-page reviews about an
  hour. Keep reviews scoped to the page being changed.
- Treat the owner's email address and project details as private; never put
  them in requests to outside services.

## Working on it

```bash
npm install
npm run dev          # http://localhost:3000
npx tsc --noEmit && npx eslint src
npm run build && npm run start -- -p 3220
node docs/rebrand-working-files/tools/crawl.js   # expects the production server on 3220
```

The crawl script uses Playwright, which is not a project dependency. Install it
once outside the repo's `package.json` (`npm i --no-save playwright && npx
playwright install chromium`) before running it.

- If a server is "stuck" on a port, `pkill` may not match it: use
  `fuser -k 3220/tcp`.
- The `cn()` helper does not merge conflicting Tailwind classes. Do not rely on
  a later class overriding an earlier one; use a wrapper element or a prop.
- Use the local `useReducedMotion` hook (`src/components/motion/useReducedMotion.ts`),
  not Motion's own: Motion's caused hydration errors.
- Hero entrances use `Appear` and `FocusText` (CSS, work without JavaScript);
  everything lower down uses `Reveal`.
- Where things are: words in `src/content/`, blog posts in `content/blog/`,
  prices in `src/content/pricing.ts`, calculator maths in `src/lib/pricing.ts`
  and `src/lib/billing-calculator.ts`, pictures catalogued in
  `src/content/art.ts`. README.md has the "common edits" list.

## Facts the owner confirmed

- Insurance Billing: Medical Plan Billing is 8% of net receipts; Vision Plan
  Billing is 5% of net receipts plus applicable lab fees.
- The pricing calculator uses employees and bills per month as its units.
- Fully remote; headquartered in Nashville; the legal entity's address is in
  Murfreesboro (mailing address only).
- Footer line: "© 2026 ForEyes Books & Billing, a trade name of For Eyes
  Solutions, LLC." (exact legal name confirmed by the owner).
- Two billing testimonials (Patty Haley, Family Eyecare; Kim Crance,
  Northeastern Washington Eyecare) are in `src/content/testimonials.ts`.
- URLs: `/privacy`, `/blog`, `/faq` (old addresses redirect; see `next.config.ts`
  for all legacy redirects from the old site, including the tax pages).

## Decisions made on the owner's behalf (revisit if they object)

- Content lives in repo files, not Sanity (the owner thought the old site used
  Sanity but was not sure). Moving to Sanity later is possible but not started.
- Figtree is the body font; Parkinsans (the logo's font) is for headings.
- The $100 sales tax filing add-on in the pricing calculator is switched off
  (`pricing.bookkeeping.salesTaxFiling.offered`), because a reviewer read it as
  a tax service.
- Booking: the Discovery Call button goes to `/contact#book`, which embeds the
  existing scheduling widget. Hosted on a domain this build environment could
  not reach, so it has never been seen working.
- A LeadConnector chat widget loads on every page (`chatWidgetId` in
  `src/content/site.ts`). The owner supplied the snippet.
- Favicon is the owner's supplied `src/app/favicon.ico`.

## Open questions for the owner

1. Prices: the calculator still uses the old site's numbers (bookkeeping
   $399 to $1,599 by revenue, +$150 per extra location, +$50/$100 account
   add-ons; Payroll $149 + $19 per employee over 10; AP $99 + $6 per bill
   over 10). Are they still current?
2. What the $500 one-time implementation fee covers, and whether AP, Payroll
   and Consulting can be bought without Bookkeeping or Billing.
3. Is 1099 filing offered? Should the sales tax filing add-on come back?
4. Discovery Call length: unconfirmed, so the site does not state one. Add it
   if the owner wants it shown.
5. Privacy policy: carried over word for word from the old site with only the
   company name changed. Needs legal review, and should mention the chat
   widget and SMS consent.
6. The rewritten vision statement; team page items (Wade's title, Amanda's bio,
   missing bios for Laura, Mae and Heather, Heather's photo).
7. Blog: edits made to the 10 posts, and the draft quarterly-taxes post, which
   is unpublished because tax services were dropped.
8. "Bill.com" or "BILL" as the product's name; the booking widget's title still
   says "ForEyes Solutions"; the chat widget's consent text also names
   ForEyes Solutions (fix both in LeadConnector).
9. Production domain and email addresses; the DBA filing.
10. Google Tag Manager: the old site loaded container `GTM-5FX5LDKP` on every
    page; the new site loads no tracking at all. Decide whether to carry it
    over (and re-wire form, calculator and booking events).
11. Whether to add a pause control for looping animations (a WCAG gap) and an
    accessibility statement page; a manual accessibility audit is advised
    before launch.

## Billing Calculator (`/billing-calculator`)

Starting values are examples: $60,000 monthly insurance collections, 8% first-pass
denials, 50% of denials not followed up, $25,000 of A/R over 90 days; two
assumptions at 55% paid on follow-up and 30% of aged A/R collectible. The
research behind them used search summaries only and found nothing specific to
optometry. Whoever runs billing should sign off the values and three general
statements in the copy (see `docs/rebrand-working-files/STATUS.md`).

## Pictures and video

- Style: hand-inked dark-navy line, flat brand-colour fills, yellow used once
  per picture on the thing that matters, transparent cut-outs. Full brief:
  `docs/rebrand-working-files/research/illustration-brief.md`. The reference
  image that fixed the style is
  `docs/rebrand-working-files/style/style-reference-hand-inked.jpg`.
- They were generated with Higgsfield (`gpt_image_2_6` for images, `kling3_0_turbo`
  for video loops) and cut out with `docs/rebrand-working-files/tools/cutout.py`.
  The exact prompts, recovered from the Higgsfield history, are in
  `docs/rebrand-working-files/style/higgsfield-prompts.md`. To add pictures,
  attach the reference image to a "New spot illustration" or "New scene" prompt
  from that file, then add the result to `src/content/art.ts`.
- Unused pictures: `spot-billing`, `step-bill`.

## Not verified from the build environment

- Netlify Forms delivery (three forms: Contact, Pricing Form, Billing
  Calculator; field names are registered in `public/__forms.html`). Test a
  submission on the deployed site.
- The booking calendar and the chat widget's behaviour (hosts unreachable or
  third-party).
- No human screen-reader test; automated scans were clean.

## Starting the next session

Open this repository on the branch above and say what you want changed. Good
first messages: "Read docs/HANDOFF.md and docs/rebrand-working-files/STATUS.md,
then run the checks" or one of the open questions above once the owner has
answered it.
