# Solo-Operable SaaS: Business Ideas Evaluated Against the Criteria

Ten candidate businesses, each tested against the full filter: one person + agents, standalone
software with zero integrations, a real recurring problem for a fragmented and publicly
identifiable small-business market, $20–$100/month self-serve pricing, and an acquisition motion
agents can run end to end. A comparison matrix, a list of deliberately rejected categories, and a
final recommendation follow the ideas.

The ideas share one selection principle: **the best agent-run business is one where the
prospect's problem is visible in public data.** If an agent can look at Google Maps, a website,
or a directory and know — before any contact — that this specific business has this specific
problem, then outreach stops being spam and becomes a personalized audit. Ideas are ranked
partly on the strength of that signal.

---

## The shared operating model

Every idea below runs on the same skeleton, so it is described once:

- **Product**: browser web app + mobile-friendly public pages. Customers onboard by creating an
  account, customizing a page/QR/link, and using it the same day. No sales calls, no
  implementation, no per-customer code.
- **Agents run**: lead-list building from public sources (Google Maps, directories, trade
  associations, marketplaces), personalized outreach with a pre-built preview or audit, drip
  follow-up, onboarding emails, support triage against a small taxonomy, billing dunning,
  content/SEO pages (niche landing pages, free tools, comparison pages), and churn-save flows.
- **Founder handles**: product decisions, serious bugs, and rare escalations. Target: under an
  hour a day once stable.
- **Stack costs**: hosting + Stripe + email are near-zero per customer. Ideas that send SMS
  (marked below) carry ~$0.01/message via Twilio and a one-time US A2P 10DLC registration step
  that the product walks the customer through; cost is priced into plans and still leaves >85%
  gross margins.
- **Universal guardrails**: businesses text their own customers, so the product bakes in
  consent language and opt-out handling (TCPA hygiene); this is a product feature, not an
  ongoing compliance burden on the founder.

---

## The ideas

### 1. Review Engine — review-request tool for local service businesses

**One-liner**: After each job, the business sends one text; the customer lands on a one-tap page
that takes them to the Google review box. Dashboard shows review growth vs. nearby competitors.

- **Problem it replaces**: the awkward "would you mind leaving us a review?" conversation, and
  the manual follow-up that never happens. Reviews are the #1 lever on Google Maps ranking, and
  owners know it.
- **How it stays standalone**: no CRM or POS needed. The tech/stylist/owner types a phone number
  (or uploads a CSV of the week's customers) and the tool does the rest. Optional QR card at the
  counter for walk-outs.
- **Market & findability**: essentially every local service business — millions of prospects;
  plumbers, salons, detailers, dentists, movers, groomers. All on Google Maps with public phone,
  email, and website.
- **The agent-built preview (the killer part)**: the problem is *computable from public data*.
  An agent can generate, at scale, a personalized audit: "You have 4.2★ and 31 reviews. The
  three shops customers see before you average 4.7★ and 240. At your volume, 5 requests/week
  closes the gap in ~7 months." That audit is the cold email. No other idea on this list has a
  stronger it's-about-you opener.
- **Competition & the gap**: Podium and Birdeye sell this bundled into $300–$500/month
  platforms with sales calls and contracts; NiceJob and a long tail of mediocre tools sit in the
  middle. The low end is fragmented, and almost nobody does audit-driven outbound. Wedge:
  one job, $39, self-serve, live in ten minutes.
- **Pricing / path**: $39/mo (SMS included up to a cap). 6,400 customers ≈ **$3.0M ARR**.
- **Support taxonomy**: SMS delivery questions, number registration, CSV formatting, billing.
  Small and repeatable.
- **Risks & tensions**: the most crowded idea on this list (validating, but expect noise), and
  Google prohibits *review gating* — so the product sends every customer to Google and offers an
  always-available (never conditional) private-feedback box. Design it compliant from day one.
- **The test**: local businesses already pay Podium hundreds monthly — or awkwardly beg for
  reviews in person — and a $39 standalone tool solves it with no integration, while agents can
  see exactly who needs it from their public review counts.

### 2. QueueLine — QR walk-in waitlist for barbershops

**One-liner**: replaces the whiteboard and the crowd of people waiting on the bench. Customer
scans a QR at the door (or taps a link from Google Maps), joins the line, gets a text when
they're up.

- **Problem it replaces**: physical crowding, "how long is the wait?" phone calls all day,
  walk-aways when the bench looks full, and no-show chaos. Pure whiteboard-and-shouting today in
  most shops.
- **How it stays standalone**: one QR poster + one iPad/phone view for the shop. No booking
  system needed — this is for walk-in culture, which most booking apps actively fight.
- **Market & findability**: ~100k+ barbershops and walk-in salons in the US alone; all on
  Google Maps, most with "walk-ins welcome" literally written in their profile or window — a
  clean targeting signal. Also nail salons, tattoo walk-ins, phone-repair counters.
- **The agent-built preview**: agents pre-generate a branded queue page per shop
  (`shopname.queueline.app`) with their logo pulled from their public profile, and email it:
  "Scan this — your line already works." Demo-able in five seconds.
- **Competition & the gap**: Waitwhile and TablesReady are generalists (retail, clinics,
  restaurants) priced per location with limited free tiers; none owns the barbershop niche or
  does outbound. Barber booking apps (Booksy, Squire) chase appointment shops and cost far more;
  walk-in shops are the underserved segment.
- **Pricing / path**: $39/mo including SMS. 6,400 shops ≈ **$3.0M ARR**. Daily use = strong
  retention; the shop's own customers see the product working, which feeds referral loops.
- **Support taxonomy**: QR reprints, SMS delivery, "customer says they didn't get the text,"
  billing. Tiny.
- **Risks & tensions**: single-niche TAM is smaller than idea 1; expansion niches (tattoo,
  phone repair, DMV-style counters) are adjacent and reachable with the same product.
- **The test**: walk-in shops manage lines with whiteboards and shouting; a $39 QR queue fixes
  it instantly with no integration, agents can find every shop on Maps, and the demo is a
  pre-built page with their name already on it.

### 3. WaiverPad — digital waivers for activity businesses

**One-liner**: QR code at the counter; customers sign the liability waiver on their own phone in
60 seconds; signed waivers stored, searchable, and exportable forever.

- **Problem it replaces**: clipboards, illegible paper, filing boxes, and the front-desk
  bottleneck at opening time. Groups sign from home via a link before they arrive.
- **How it stays standalone**: the business pastes in their existing waiver text (templates
  provided), gets a QR + link, done. Check-in screen shows who has signed today.
- **Market & findability**: trampoline parks, escape rooms, paintball, axe throwing, climbing
  gyms, rental operators (kayak/jet-ski/bike), martial arts and CrossFit gyms, tattoo studios —
  well over 100k US businesses, each one identifiable *by category* on Google Maps. Membership
  in the category ≈ has the problem, so targeting is trivial.
- **The agent-built preview**: agents send a working sample waiver pre-branded for the business
  ("here's what your check-in would look like — try signing it on your phone").
- **Competition & the gap**: Smartwaiver, WaiverForever, WaiverSign — a genuinely fragmented
  field of dated UX, confusing per-waiver pricing tiers, and zero outbound. A cleaner product
  with flat pricing and niche landing pages ("waiver app for axe throwing") wins on positioning
  and distribution, not invention.
- **Pricing / path**: $49/mo flat, unlimited waivers (undercuts tiered incumbents at volume).
  5,100 customers ≈ **$3.0M ARR**. Daily use, high switching inertia once waivers accumulate.
- **Support taxonomy**: template edits, kiosk-mode setup, exports, billing.
- **Risks & tensions**: the one criteria tension is stakes — a lost signed waiver matters in a
  lawsuit, so this is closer to "must be boring and reliable" than most ideas. Mitigation:
  the product is storage + signature capture only (no legal advice), with automatic exports/
  backups to the customer's email monthly. Stakes for *the product* remain low; treat
  reliability as the brand.
- **The test**: activity businesses already pay for waiver apps or shuffle paper; category
  membership is public, the demo is instant, and a flat-priced $49 product needs no integration
  and no trust beyond "it stores PDFs reliably."

### 4. VaxTrack (or "Pawfile") — vaccination-record collection for pet boarding, daycare & grooming

**One-liner**: stop chasing rabies certificates by phone and email. Each client gets a link;
they upload the vet record; AI reads the expiration dates; the system chases renewals
automatically before the next stay.

- **Problem it replaces**: every boarding/daycare/grooming business requires proof of
  vaccination and today collects it via email attachments, texted photos, paper folders, and
  awkward day-of turn-aways. It is a pure email-chain-and-spreadsheet problem, recurring
  forever, with real cost (a turned-away dog is lost revenue and an angry customer).
- **How it stays standalone**: business sets its requirements (rabies, DHPP, bordetella…),
  shares one link/QR with clients; dashboard shows every pet green/yellow/red; automatic
  reminder emails/texts to owners as expirations approach. AI document reading (dates from a
  photographed vet record) is the operational magic — with the source image shown side-by-side
  so staff can verify at a glance. No vet-system integration; the pet owner is the courier.
- **Market & findability**: tens of thousands of US boarding, daycare, and grooming businesses,
  all on Google Maps. **Bonus signal**: most publish a "vaccination requirements" page on their
  website — public proof they have this exact workflow. Agents can scrape it and reference it.
- **The agent-built preview**: "Here's an upload link branded for [Business], preloaded with the
  requirements from your own website." Nearly zero-effort activation.
- **Competition & the gap**: the cleanest gap on this list. Kennel-suite software (Gingr,
  PetExec, ~$100–$250/mo) bundles this behind a full platform migration; no strong standalone
  exists. Thousands of groomers and small boarders will never adopt a suite but will pay $39 to
  end the chasing.
- **Pricing / path**: $39–$49/mo. 6,400 customers ≈ **$3.0M ARR** at $39.
- **Support taxonomy**: "AI misread a date" (one-tap correction), owner-upload questions,
  reminder cadence, billing.
- **Risks & tensions**: stakes are exactly right — a miss means a dog gets turned away
  (inconvenient, not catastrophic, and no worse than today's status quo). Smallest risk profile
  of the ten. TAM is the main question; adjacent niches (kids' camps and youth sports medical
  forms, gyms, schools) use the same engine if needed.
- **The test**: pet-care businesses awkwardly chase vaccine records by email today; their own
  websites prove they have the problem; a $39 link-based collector fixes it with no integration,
  and agents can find, preview, convert, and support every one of them.

### 5. CertChase — insurance-certificate (COI) collection for small property managers & GCs

**One-liner**: every vendor and subcontractor gets a magic link; they upload their certificate
of insurance; AI extracts carrier, limits, and expiry; the system chases renewals so the office
never does.

- **Problem it replaces**: the COI spreadsheet plus the email-nag treadmill that every property
  manager and general contractor runs on vendors. Recurring by nature (certs expire annually,
  vendors churn).
- **How it stays standalone**: upload or paste a vendor list (names + emails) — that's the whole
  "implementation." Vendors self-serve through the link. Dashboard: compliant / expiring /
  missing.
- **Market & findability**: tens of thousands of small property-management firms and small GCs
  in the US, publicly listed on Google Maps, state license registries, and association
  directories. The buyer is the owner/office manager.
- **The agent-built preview**: a sample vendor portal branded for the firm, plus an ROI line
  ("20 vendors × 2 chases each × 15 minutes = a workday per renewal cycle").
- **Competition & the gap**: myCOI, Jones, and BCS sell enterprise contracts at thousands per
  year with sales cycles; below them is Excel. A $69 self-serve tier has the low end entirely
  to itself.
- **Pricing / path**: $69/mo (highest willingness to pay on this list — it replaces measurable
  office labor). 3,600 customers ≈ **$3.0M ARR**.
- **Support taxonomy**: extraction corrections, vendor-didn't-get-email, list imports, billing.
- **Risks & tensions**: slightly more trust required than the others — the buyer is relying on
  the tracker being right, so (as with VaxTrack) every AI-extracted field links to the source
  document for human-verifiable confidence. The problem is also less visible from public data
  (you infer it from the business type rather than observe it directly), so outreach leans on
  category + ROI rather than a personalized audit.
- **The test**: small PMs and GCs run COI compliance on spreadsheets and email nags because the
  real tools are enterprise-only; a $69 standalone chaser needs no integration, and agents can
  identify every licensed firm from public registries.

### 6. QuoteNudge — quote follow-up & e-approval for solo contractors

**One-liner**: the contractor types a price on their phone; the customer gets a clean quote page
with photos and an Approve button; polite automatic nudges go out on day 2, 5, and 9. Quotes
stop dying of silence.

- **Problem it replaces**: prices texted into the void and never followed up. Solo trades lose a
  third or more of jobs purely to non-response, and they know it, and they hate chasing.
- **How it stays standalone**: it is deliberately *not* a CRM, not invoicing, not scheduling —
  one screen to create a quote, one link for the customer, one dashboard of open quotes.
  30-second workflow, phone-first.
- **Market & findability**: enormous — hundreds of thousands of one-person and few-person
  trades (handymen, painters, landscapers, fencing, detailing) visible on Google Maps,
  Thumbtack, and Angi with public contact info.
- **The agent-built preview**: a sample quote page in their trade with their business name on
  it. (No public signal reveals their close rate, so outreach personalizes by trade and town
  rather than by observed problem — a real but acceptable weakness.)
- **Competition & the gap**: Jobber, Housecall Pro, and ServiceTitan bundle quoting into
  $60–$300+/mo platforms that solo operators find heavy; free tools (Word, texts) have no
  follow-up. The wedge is the anti-platform: "one job, $29, no setup."
- **Pricing / path**: $29–$39/mo. 6,400 customers ≈ **$3.0M ARR** at $39.
- **Support taxonomy**: link delivery, editing sent quotes, notification settings, billing.
- **Risks & tensions**: platform players can discount downmarket, and some prospects will
  eventually graduate to a full platform — churn-by-success. Counter: stay the best first tool
  and the best phone-first tool.
- **The test**: solo contractors lose paid work to un-followed-up quotes and work around it with
  texting; a $39 standalone quote-link tool fixes it with zero setup, and agents can list every
  tradesperson in every metro from public directories.

### 7. LineCheck — daily checklists & temperature logs for independent restaurants

**One-liner**: opening, closing, and food-safety checklists on a phone instead of a greasy
clipboard. Photo proof where it matters, automatic log history when the health inspector asks.

- **Problem it replaces**: the paper temp log everyone pencil-whips at 11pm, lost clipboard
  sheets, and zero owner visibility across shifts. Replaces paper *and* a manual follow-up
  ritual.
- **How it stays standalone**: templates for common checklists; staff open a link or scan the
  kitchen QR — no accounts needed for line staff, no POS integration, no sensors (sensor
  hardware is a deliberate non-goal; manual entry keeps it standalone).
- **Market & findability**: ~500k independent restaurants in the US, plus cafés, food trucks,
  and ghost kitchens. All on Google Maps. Buyer is the owner/GM.
- **The agent-built preview**: a pre-built checklist pack for their cuisine/format ("food-truck
  opening checklist," "coffee-shop closing list") ready to use on first tap.
- **Competition & the gap**: Jolt (sales-led, reportedly ~$100+/location, contracts), Xenia,
  FreshCheq, and paper. Fragmented, over-featured, sold top-down. Wedge: $39 self-serve,
  one location, live tonight.
- **Pricing / path**: $39–$49/mo. 5,100 customers ≈ **$3.0M ARR** at $49. Daily use = the
  stickiest habit loop on this list alongside queues and waivers.
- **Support taxonomy**: template edits, staff-access questions, export/history, billing.
- **Risks & tensions**: adoption depends on staff actually tapping the checklist — sell to the
  owner as visibility, keep staff friction near zero. The product logs; it never certifies
  compliance — that framing keeps regulatory burden at zero.
- **The test**: independent restaurants run food-safety logs on paper they don't trust; a $49
  QR-checklist app replaces the clipboard with no integration or training, and every prospect in
  every city is listed publicly with owner contact info.

### 8. PunchPass — digital punch-card loyalty for cafés and counter-service shops

**One-liner**: the paper punch card, digitized: customer scans a QR at checkout, staff taps
approve (or enters a 4-digit PIN), tenth coffee free. Works with any register because it doesn't
touch the register.

- **Problem it replaces**: physical punch cards — printed, lost, forgotten, and fraud-prone —
  and the fact that the shop learns nothing about its regulars from them.
- **How it stays standalone**: the explicit differentiator. Square Loyalty ($45+/location)
  requires Square POS; most loyalty apps demand POS integration. PunchPass runs beside any
  register: QR + staff PIN. Optional Apple/Google Wallet passes for polish.
- **Market & findability**: 100k+ US coffee shops, boba shops, ice-cream parlors, juice bars,
  nail salons, car washes. **Delightful targeting signal**: agents can often *see the paper
  punch card* in the shop's own Google/Yelp photos, or confirm no loyalty program is mentioned
  anywhere — observable problem, perfect opener.
- **The agent-built preview**: a branded digital punch card for the shop, pre-made from their
  public logo and colors: "scan this — your loyalty program already exists."
- **Competition & the gap**: Loopy Loyalty, Stamp Me, and a dozen forgettable apps; nobody owns
  the niche, nobody does outbound, and the POS-integrated players exclude every shop not on
  their POS. Fragmentation is exactly the desirable kind.
- **Pricing / path**: $29/mo. 8,600 shops ≈ **$3.0M ARR**. Every customer's customers see the
  QR — a built-in referral surface for "powered by" growth.
- **Support taxonomy**: PIN resets, QR reprints, reward edits, billing.
- **Risks & tensions**: lowest price point on the list, so volume matters more; some owner
  apathy ("cards are fine"). Counter-position on fraud (photocopied stamps) and regulars data.
- **The test**: counter-service shops still hand out paper punch cards — visibly, in their own
  photos — and a $29 QR loyalty card replaces them with no POS integration, while agents build
  the lead list and the branded demo straight from public profiles.

### 9. BounceBook — booking, contracts & deposits for party-rental operators

**One-liner**: bounce houses, tables/chairs, photo booths: a booking page with real-time
availability, digital rental agreement, and deposit collection — replacing phone tag, texted
Venmo requests, and printed contracts.

- **Problem it replaces**: the entire awkward booking dance — availability by phone, contracts
  by PDF, deposits by Venmo, damage waivers on paper — for operators running six figures of
  rentals from a garage.
- **How it stays standalone**: operator lists inventory with photos and prices; customers book a
  date window, e-sign the agreement, pay the deposit (Stripe). Delivery-day checklist included.
  No external systems touched.
- **Market & findability**: ~10–20k US party-rental operators — the smallest TAM here, offset
  by the highest willingness to pay. Perfectly identifiable on Google Maps ("bounce house
  rental" + every metro). **Strong visible signal**: their websites say "call or text to
  reserve" — the absence of online booking is public.
- **The agent-built preview**: a working booking page pre-populated with inventory photos
  scraped from their own site. "Your rental shop, already online — claim it."
- **Competition & the gap**: Inflatable Office and Event Rental Systems are the definition of
  overpriced legacy software — dated UX, setup projects, some percentage-of-revenue pricing.
  Goodshuffle Pro targets bigger event companies. The one-truck operator is unserved.
- **Pricing / path**: $79/mo flat (undercuts percentage pricing dramatically at any volume).
  3,100 customers ≈ **$2.9M ARR**.
- **Support taxonomy**: Stripe onboarding, calendar rules (delivery windows, buffers), contract
  edits, refund mechanics, billing.
- **Risks & tensions**: most product surface area on the list (payments, refunds, seasonal
  churn in winter — push annual plans); Stripe Connect onboarding is the one semi-fiddly step.
  Accept the complexity in exchange for the weakest competition and highest ARPU.
- **The test**: party-rental operators run bookings by phone and paper because the legacy tools
  are awful and expensive; a $79 standalone booking-plus-contract page fixes it in an afternoon,
  and agents can find every operator — and see their missing online booking — on Google Maps.

### 10. ProfileKeeper — Google Business Profile upkeep for local businesses

**One-liner**: keeps a business's Google profile alive — scheduled posts, fresh photos, alerts
for new reviews and unanswered questions, and a weekly "here's how you looked to searchers"
digest.

- **Problem it replaces**: the stale profile nobody at the shop owns: last post 14 months ago,
  wrong holiday hours, unanswered public questions — all quietly costing local ranking.
- **How it stays standalone**: one Google sign-in by the owner (a single OAuth connect — the
  closest thing to an "integration" on this list, flagged below). Everything else is
  browser-only.
- **Market & findability**: every local business; the buyer is the owner. The signal is the
  best-in-class part: *staleness is completely public and computable* — agents can score
  thousands of profiles per city and email each owner their own audit with specifics.
- **The agent-built preview**: the audit itself ("last post: March 2025 · 3 unanswered
  questions · competitors post weekly"), plus a mocked-up "your next 4 weeks of posts."
- **Competition & the gap**: generic social schedulers treat GBP as an afterthought; local-SEO
  agencies charge $300–$500/mo for light-touch work; niche tools (Localo, Merchynt) exist but
  the category is fragmented with weak self-serve.
- **Pricing / path**: $29/mo. 8,600 customers ≈ **$3.0M ARR**.
- **Support taxonomy**: reconnect Google account, post scheduling, review-alert settings,
  billing.
- **Risks & tensions**: ranked last deliberately — it lives on Google's API and policies
  (access reviews, quota, product changes), which violates the spirit of "no live operational
  dependency." Include only with eyes open; the audit-outreach playbook, however, is reusable
  for idea 1.
- **The test**: local businesses let their most important public listing rot; the rot is
  visible to agents at scale; a $29 tool fixes it self-serve — but the product's dependency on
  Google's platform is a real strategic caveat.

---

## Comparison matrix

Scored 1–5 (5 best). "Signal" = can agents see the specific problem in public data?
"Purity" = how completely standalone/no-integration. "Gap" = weakness of competition.
"WTP" = willingness to pay. "Sticky" = usage frequency/retention. "Low-risk" = platform,
legal, and stakes risk (higher = safer).

| # | Idea | Signal | Purity | Gap | WTP | Sticky | Low-risk | Total /30 |
|---|------|:-----:|:------:|:---:|:---:|:------:|:--------:|:---------:|
| 4 | VaxTrack (pet vaccine records) | 5 | 5 | 5 | 4 | 4 | 4 | **27** |
| 2 | QueueLine (barber waitlist) | 4 | 5 | 4 | 4 | 5 | 4 | **26** |
| 3 | WaiverPad (activity waivers) | 5 | 5 | 4 | 4 | 5 | 3 | **26** |
| 8 | PunchPass (QR loyalty) | 5 | 5 | 4 | 3 | 5 | 4 | **26** |
| 9 | BounceBook (party rentals) | 5 | 4 | 5 | 5 | 4 | 3 | **26** |
| 1 | Review Engine | 5 | 5 | 3 | 4 | 4 | 4 | **25** |
| 7 | LineCheck (restaurant checklists) | 4 | 5 | 3 | 4 | 5 | 4 | **25** |
| 6 | QuoteNudge (quote follow-up) | 3 | 5 | 4 | 4 | 4 | 4 | **24** |
| 5 | CertChase (COI tracking) | 3 | 4 | 4 | 5 | 4 | 3 | **23** |
| 10 | ProfileKeeper (GBP upkeep) | 5 | 3 | 3 | 3 | 4 | 2 | **20** |

(Scores weigh the criteria, not the upside — BounceBook's small TAM and CertChase's higher
ARPU, for example, sit outside the matrix and are noted in the write-ups.)

---

## Categories considered and rejected — and why

The criteria did real work here; these are the near-misses:

- **General appointment booking** (salons, tutors, clinics): dominated by huge free/cheap
  incumbents (Square Appointments, Calendly, Booksy). Fails the "avoid one-or-two universally
  recognized products" rule.
- **Invoicing / payment chasing**: free incumbents (Wave, QuickBooks tier creep) and it pulls
  toward accounting integrations. Fails standalone + competition rules.
- **QR restaurant menus**: post-2020 gold rush, near-zero willingness to pay, Canva-and-PDF is
  good enough. Fails the $20–$100 value bar.
- **Missed-call text-back**: real problem, but it touches the customer's phone configuration
  (forwarding/porting) — an implementation step in disguise. Fails "works immediately."
- **Tip-pooling calculators**: wage-law adjacency means an arithmetic bug becomes a payroll
  dispute. Fails "failure is inconvenient, not legally dangerous."
- **Employee shift scheduling**: Homebase gives it away free at the low end. Fails competition.
- **Team-sports communication**: TeamSnap et al., entrenched and cheap. Fails competition.
- **HOA violation/notice tools**: trust-heavy, quasi-legal notices, committee buying. Fails the
  quick-owner-decision rule.
- **Photographer client galleries**: Pixieset and Pic-Time are dominant *and good*. Fails
  competition.
- **Vacation-rental guidebooks**: mostly one-time setup, weak recurring usage → churn. Fails
  the recurring-usage economics.

---

## Recommendation

All ten pass the concise test; they differ in which strength they maximize. Three ways to
choose:

1. **Cleanest overall wedge — VaxTrack (#4).** Weakest competition of the ten, a publicly
  provable problem (the prospect's own requirements page), zero-integration purity, correctly
  low stakes, and AI usefully inside the product. The quietest lane with the clearest story;
  its only real question is niche TAM, and the same engine extends to camps, gyms, and youth
  sports if needed.
2. **Biggest market with the best outbound loop — Review Engine (#1).** The most competitive,
  but the audit-driven acquisition motion is tailor-made for agents, the TAM is effectively
  unbounded, and low-end fragmentation leaves room for a cheap, focused, self-serve winner.
3. **Best product habit and demo — QueueLine (#2).** Used every working hour of every day,
  demonstrable in five seconds with a pre-built branded page, and beloved-category potential
  (the shop's own customers experience the product).

**If forced to pick one: start with VaxTrack**, with Review Engine as the fast-follow — the
two share the same outreach machinery (scrape → personalize → preview → self-serve), so the
agent infrastructure built for the first is directly reusable for the second.
