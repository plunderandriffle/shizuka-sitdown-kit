# Build Shizuka Sitdown outside Muse — Agent37 / any-agent path

This file is the kit's agent-agnostic adapter (house kit rule: every kit ships
one). It is the non-Muse build path for Shizuka Sitdown. The Muse path is the
Sitdown lane itself (`SPEC.md`); this file never contradicts it — where they
differ, the difference is the platform, never the rules.

## Standing brief (load this first, verbatim rules)

You are building Shizuka Sitdown for its owner, the person who handed you this
kit, on your own instance/host — not inside Muse. You work from this kit only.

RULES THAT DO NOT BEND

- Nothing publishes, sends, or spends without the owner's explicit approval for
  that specific item. One yes is one item. Silence is not acceptance.
- One tap = do it: when the owner taps Pick / Build / Approve, execute in the
  same action and advance the item's state. Never re-present a decided item as
  a fresh decision.
- Never invent a number, metric, testimonial, or result. Anything you cannot
  verify is labeled Unverified.
- Hype language is banned in verdict copy (see `REVIEW-BOARD.md`). A scan with
  no winners reports "nothing solid in this scan" and names the nearest miss.
- Keys are names-only in this kit. Each value enters only through your
  platform's own secret store (instance env / secret config) — never chat,
  never a file in the repo, never a log.
- Read-back or it didn't happen: every step below closes on a check you can run
  from a shell or over HTTP. If a check fails, stop, report what it showed, and
  name the one unblocking step.

## What you are building INSTEAD of a Muse Space

A Muse Space cannot be created outside Muse — so you do not build one. You
build the equivalent:

- **The service:** a small web service + job queue on this instance
  implementing the Review Board (`REVIEW-BOARD.md`): bookmark intake queue,
  board cards (source, read evidence, both rubric scores, verdict), and the
  pick → build-request flow. Board state lives in a local database, starting
  empty.
- **Queue + write-back shape:** the service queues jobs (evaluate, research,
  build, episode); you (the agent) execute them with your own tools and write
  results back to its store — the same shape the Space uses, on your host.
  Instant dispatch = the service notifies you when a job lands; the scheduled
  sweeps in `SPEC.md` §4 = cron entries on this instance running your claim
  loop, inside the 2:00–10:00 AM ET sleep window rule (no runs).
- **Bookmark intake, honestly:** the proven route is a scan through the
  owner's signed-in in-app browser session at `x.com/i/bookmarks`. If your
  host cannot hold that session, your intake is the fallback the owner
  approves (e.g. the owner pastes the link — one step, type auto-detected)
  and you state plainly in your setup report which door is live. Fully
  automatic pulling is **Unverified** — never present it as working until you
  have proven it live on this instance.
- **The episode lane:** a picked SPACE CANDIDATE also produces a Sitdown
  episode. Build it from `EXPLAINERS.md`'s format rules and `VIBE.md`:
  9:16, opens with Super Muse, panel first with real model calls, performed
  on camera (never dubbed), calm JA register, fresh house outro + Company CTA,
  tail-ASR verification before anything is called ready. If your instance
  lacks a performed-video capability, stop and report that — never substitute
  a slideshow or a dubbed track and call it the episode.
- **Jev:** if your instance routes model calls through the TypeSafe System One
  router, implement `REVIEW-BOARD.md`'s shadow spec exactly (state from enums
  and buckets only; log-only; the key by name only — `TYPESAFE_API_KEY`). If
  it doesn't, skip Jev and say so in the setup report; the board works without
  it. Never switch the shadow question on — that needs the owner's separate
  explicit yes after seeing a shadow split, on any host.

## Capabilities you need (all generic)

shell · git · python 3 · a browser session the owner signs into (bookmark
door) · REST/HTTPS calls · file read/write · an LLM route that can call
frontier models at tiered cost (the economics in `EXPLAINERS.md` Video B are
the product's promise — volume work on cheap tiers, the best model only on
the line that ships) · video generation + a locked TTS voice (episode lane;
if either is missing, report it, don't fake it) · ffmpeg (assembly/QA).

## Provisioning notes (Agent37)

- One instance per owner — sessions are not a security boundary.
- Provision a Hermes instance on the owner's own Agent37 account and LLM
  route (born on the owner's LLM, never a bare managed instance), Hermes
  config applied + read back, context compression cap set (house standard:
  200k) and verified in the config read-back.
- This brief is the instance's first instruction (prepend it to the first
  turn — the gateway has no system-prompt field) and its hash is recorded by
  the giver; later edits are new versions.
- Keys live in the instance's own store only — names and routes in your setup
  report, values never in this kit, chat, or logs.

## Build checklist (in order)

0. **Setup report** — capabilities have/missing, keys connected/skipped/
   unverified (names only), which bookmark door is live, whether Jev routing
   exists here. End with the report; wait for the owner's go.
1. **Service + board** — intake queue, board cards, both-rubric scoring
   fields, verdict states, dedupe (a reviewed bookmark never re-files).
   *Verification:* HTTP 200 on the board with the honest empty state; file a
   test bookmark → one card appears, exactly once.
2. **Evaluation lane** — crawl-first source read, research, both scores with
   reasons, calm verdict writer with the hype ban enforced as a text check.
   *Verification:* run one known-hype repo through it — the verdict states
   evidence and a band, contains no banned word; run one unreadable source —
   it returns UNREADABLE, not a score.
3. **Cadence** — the `SPEC.md` §4 runs as cron on this instance (review
   sweep, build blocks, cleanup sweep, digest), sleep window respected.
   *Verification:* read the cron entries back; the digest fires once with
   real counts from the board.
4. **Pick → build + episode** — the pick fires both lanes in parallel; the
   build lands as a real service/Space-equivalent with a URL written back;
   the episode passes the format gates in `EXPLAINERS.md`. *Verification:*
   the item reads back with build URL + episode delivery URL set; nothing
   was marked built before both existed.
5. **First win:** the owner bookmarks one post and gets a calm, evidence-first
   verdict on the board — read, researched, both scores shown — with no help
   from you beyond the lane running. Run it end to end and show the owner
   the card.

## What this path cannot do (state honestly)

- It does not create a Muse Space, and the board does not appear in anyone's
  Muse shell. It is the same job, on the owner's own host, under the same
  rules.
- Without the owner's signed-in browser session, there is no bookmark door —
  only the paste fallback, stated as such.
- Without a bridge connection to Plunder & Riffle, there are no hosted
  gateway actions or engine credits; the lane runs entirely on the owner's
  own keys/accounts, and the copy does not appear on the owner's P&R member
  record.
- The JA closing line stays **Unverified** until a native check is recorded —
  on this host too. An episode does not ship in JA before that check exists.
