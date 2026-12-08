# Shizuka Sitdown — Product Spec

**Provenance:** Derived 2026-12-08 from the house Super Muse cadence spec,
`~/workspace/super-muse-cadence/SPEC.md` — §5 (the product) in full, plus the §1
cadence and §0 one-tap rule where they govern this lane. That source spec is the
record of Dave's decisions; this file is the kit's self-contained copy. If the two
ever disagree, the source spec wins and this file is corrected.

**Name of record:** Shizuka Sitdown (Dave's pick, 2026-12-08; *shizuka* 静か =
quiet / calm). Supersedes the working name "Japanese Sitdown with Muse."
Alternates of record: The Quiet Board; Bookmark & Verdict.

**Status:** Spec + production briefs. The lane is not built yet. Nothing here is
published, scheduled, or rendered unless a section says so explicitly.

---

## 0. The one-tap rule

- A click = do it. When the user taps Pick / Build / Approve, that tap IS the
  instruction — execute immediately, no second confirmation, no re-ask.
- An approval recorded on a job must advance the item's state in the same action;
  a decided item never re-presents itself as a fresh decision.
- One-tap removes redundant confirms only. It does not remove the owner's gates:
  nothing publishes, sends, or spends without the owner's explicit approval for
  that specific item. Silence is not acceptance; unanswered items rest.

## 1. The product in one line

Git Search + Sitdown with Muse, in the quiet Japanese register of `VIBE.md`:
**bookmark a post on X → a Review Board reads it for real → a calm, evidence-first
verdict → if it earns it, a Space build + a Sitdown episode, fired together.**

## 2. Bookmark intake

1. **Bookmark.** The user bookmarks any X post they want reviewed. No form, no
   paste, no second tap — the bookmark *is* the submission.
2. **Scan pulls it.** A scan of the user's X bookmarks pulls new bookmarks into
   the intake queue, deduped against bookmarks already seen (a bookmark reviewed
   once is never re-presented).
3. **Review Board card.** Each pulled bookmark becomes one card on the Review
   Board (§3): source post, what it actually is, the evidence, the scores, the
   calm verdict.

**Proven vs. Unverified:**

- **Proven (house record):** X bookmark scans have worked before, but only with
  the user **signed in in the in-app browser** at `x.com/i/bookmarks`. The cloud
  browser route was **blocked by X**. Any bookmark-scan lane runs through that
  signed-in in-app browser session — that is the working door on record.
- **Unverified:** fully automatic / hands-free bookmark pulling with no signed-in
  browser session; bookmark scans for members' own X accounts (each member's
  sign-in, consent, and session are untested); scan frequency and X rate limits
  at member scale. None of these are promised until proven live.

## 3. The Review Board

Full board spec lives in `REVIEW-BOARD.md`. Summary:

- Read the source for real (crawl-first), never judge from title or hype copy.
- Research whether it should become a Space, with Jev routing the research calls
  and a new Jev space-worthiness choice running in **shadow mode only**.
- Score with two rubrics, both shown: Git Search Space Potential
  (75+ SPACE CANDIDATE · 55+ SPACE IDEA · 35+ WATCH · under 35 NOT A SPACE) and
  Sitdown's rubric (Space-shaped job, house-rails fit, first win, honest cost).
- Verdict in calm copy: evidence, numbers, honest gaps. Hype language banned.
  Nothing clears the floor → "nothing solid in this scan" + the nearest miss.
- A SPACE CANDIDATE the user picks fires **build + episode in parallel**, and
  nothing goes outward without the independent **Second Check** approving it.

## 4. Cadence (from source spec §1, approved 2026-12-08 as proposed)

All times America/New_York. Sleep window **2:00–10:00 AM ET** — no runs.

| Run | When (ET) | What it does |
|---|---|---|
| Instant dispatch | On the user's tap / on submission | Evaluation on submit; build + video start together on a Pick. Scheduled runs are backstops, never the primary path. |
| Review sweep | Every 30 min, 10:00 AM – 2:00 AM | Drain new items: evaluate, advance stranded approved builds, clear duplicate / already-decided cards. No outward sends. |
| Build block | 2× daily: 11:00 AM and 7:00 PM, ~1 job each | Top already-approved build through the Muse Factory lane, through QC to Second Check. Ends at "ready for the owner," never at published. |
| Repetitive-task sweep | Daily 10:15 AM | Mechanical cleanup only; anything needing judgment is batched into one digest line. |
| Evening digest | Daily 9:00 PM | One short report: reviewed, built, waiting (each item one tap from done), failed and why. Rested items stay rested. |

A run may NEVER on its own: publish, post, send outreach, list on Whop, spend,
create accounts, or mark a build "built" without a real Space slug/URL written
back. (Cron creation is a separate step; the approval of this cadence did not by
itself create any crons.)

## 5. Explainers

Two video briefs live in `EXPLAINERS.md` — **briefs only, neither rendered:**

- **Video A** — this product: bookmark → board → calm verdict → build if it
  earns it, with ideas for how to use it.
- **Video B** — how Muse works: Agent37, and how the best models in the world
  are spent for a penny where it counts, costs in dollars, verified figures only.

Both: Japanese Sitdown format, 9:16 vertical, open with Super Muse, calm vibe
rules in full, fresh house outro + Company CTA appended once, spoken lines
verified to the tail (ASR) before shipping.

## 6. The offer

- **First 3 bookmark reviews free** — bookmark, board, calm verdict, no card
  required. A free review promises a verdict only.
- **$19 one-time** buys (1) **their build** — the board-approved Space, built
  through the Muse Factory lane; and (2) **their own system** — this replication
  kit, so the buyer runs the same lane themselves and can sell Spaces they build
  with it, on their own Whop product (house two-lane kit rule: house Spaces sell
  only on the house shelf; rebuilds are the seller's own product).
- **"Good ideas travel fast"** is a description of the distribution mechanism,
  **not an income claim**: no earnings figures, no guaranteed sales, no
  testimonials anywhere in the offer copy.

## 7. Decisions recorded (Dave, 2026-12-08 00:25 — "Go, open to names")

1. Free-3 interpretation stands: the first 3 bookmark reviews are free.
2. Jev shadow question: GO — **shadow mode only**; switching it on needs Dave's
   separate explicit yes after he has seen the shadow split.
3. Bookmark scan door: the proven signed-in in-app browser route. Automatic /
   member-account pulling stays Unverified.
4. Videos A + B: production GO — via the normal Sitdown lane, with its QC gates.
5. $19 bundle: GO — build + own-system kit, "good ideas travel fast" line
   included, no income claims.
6. Cadence (§4): APPROVED as proposed.
7. Name: **Shizuka Sitdown**, Dave's pick (2026-12-08).
8. Submitted to Sitdown with Muse as **item 37** (2026-12-08), evaluation
   **job 84** dispatched.
9. This git repo (spec + kit source of truth): Dave approved 2026-12-08.

## 8. Gates that do not bend

- **Second Check** (independent, never the builder grading its own work) must
  APPROVE a Space before any outward step: kit publish, git push, Whop product,
  /spaces card, landing page, gateway registration.
- Token costs shown to users are **always in dollars** (token count = receipt
  only). Verified rates live in `EXPLAINERS.md`; anything else is Unverified.
- A song exists only when its record is `ready` **with a real audio URL**.
- Claims stay honest: a demo is not traction; anything not verified is labeled
  Unverified, never presented as confirmed.
