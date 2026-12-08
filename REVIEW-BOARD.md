# REVIEW BOARD — Flow, Scoring, and the Jev Shadow Spec

Every bookmarked item goes through the same board, in the same order. The board's
job is a calm, evidence-first verdict on one question: **should this become a
Space?**

## Board flow

1. **Intake.** A bookmark on X is the submission (one-tap rule — see `SPEC.md`
   §0/§2). A scan pulls new bookmarks into the queue, deduped: a bookmark
   reviewed once is never re-presented. Each pulled bookmark becomes one board
   card: source post, what it actually is, the evidence, the scores, the verdict.
2. **Read the source for real.** The linked post / repo / page is actually read
   (crawl-first per house rules) — never judged from its title, its star count
   alone, or its hype copy. A source that cannot be read returns UNREADABLE,
   honestly, instead of a guessed score.
3. **Research.** Should this become a Space? Research runs through the normal
   lanes (landscape, claims check, stack comparison against what already
   exists). Jev's role is specified in §5 below.
4. **Score.** Two rubrics, both shown on the card (§2). No blended mystery
   number.
5. **Verdict.** Calm copy (§3), hype banned (§4). The card states: what the
   thing is, what the evidence shows, what it would cost to build, what is
   unknown.
6. **The pick.** A SPACE CANDIDATE the user picks fires **build + Sitdown
   episode in parallel** through the Muse Factory lane. Nothing goes outward
   without the independent **Second Check** approving the built Space.

## Scoring — two rubrics, one verdict

**Git Search Space Potential Score (0–100):**

| Score | Band |
|---|---|
| 75+ | **SPACE CANDIDATE** |
| 55–74 | **SPACE IDEA** |
| 35–54 | **WATCH** |
| under 35 | **NOT A SPACE** |

**Sitdown's rubric** runs alongside it — four criteria, 25 points each:
Space-shaped job · house-rails fit · first win · honest cost.

The board shows both scores and both sets of reasons. Where they disagree, the
verdict says so and says why, in plain terms.

## Verdict copy rules

- Evidence, numbers, honest gaps. Nothing else.
- Token / build costs are stated **in dollars**; a token count is a receipt,
  never the headline.
- Anything not verified is labeled **Unverified** on the card.
- A verdict is short. If a point can't be supported from the read source and
  the research, it doesn't go on the card.

## Hype is banned in verdict copy

No "awesome," "revolutionary," "game-changer," "incredible," "mind-blowing,"
"the future is here," or their Japanese equivalents — in EN or JA output, on
cards, in episodes, in listing copy. Adjectives are not evidence. The banned
register is the thing this product exists to replace: everything in Git is not
"this is awesome, blah blah blah."

## The nothing-solid rule

If nothing in a scan clears the floor, the board says **"nothing solid in this
scan"** and names the **nearest miss** (the closest item, its score, and the one
reason it missed). The list is never padded to a top-N. A quiet scan with no
winners is a valid result and is reported as one.

## Jev — shadow-mode spec

Jev in this system is the **TypeSafe System One model-tier router**
(`jev-latest`) — not a person, not an agent. It answers one multiple-choice
question per call. Two roles on this board:

**(a) Routing the research calls.** Research / evaluation calls run through the
normal Jev tier routing (volume for scouting and summaries, mid for drafts).
The **verdict line that ships** is forced to the **final tier** by the caller —
Jev is not asked to tier it, and no verdict rides a volume model.

**(b) A NEW Jev choice question for space-worthiness — SHADOW MODE ONLY.**

- **One question, four options:** `space_candidate / space_idea / watch /
  not_a_space`, with a one-line criterion per option tied to the score bands
  above.
- **State is built only from enums and buckets the code controls** — score band,
  source type, lane. **Never** prompt text, item content, a URL, an email, or
  an id. Nothing from the bookmark itself enters the Jev state.
- **Shadow means log-only:** the choice is logged next to the board's actual
  decision, with its confidence. It changes nothing — no routing, no scoring,
  no verdict reads it.
- **Switch-on gate:** a new Jev decision is never switched on without Dave's
  **separate explicit yes**, given after he has seen the shadow split (Jev's
  choices vs. the board's actual decisions over a real run of items). Dave
  approved creating this question in shadow mode on 2026-12-08; that approval
  does **not** cover switching it on.
- **Failure behavior:** short timeout, fail open to the board's normal
  behaviour, never throw into the caller. Answers may be cached per state
  string, since the state is coarse.
- **Secrecy:** the TypeSafe API key is referred to by name only
  (`TYPESAFE_API_KEY`) — never printed, logged, or placed in any file.

## What the board never does

- Never re-presents a decided item as a fresh decision.
- Never marks a build "built" without a real Space slug/URL written back.
- Never publishes, posts, sends, spends, or creates accounts on its own.
- Never lets a rested item nag its way back — an item the user passed on
  stays passed.
