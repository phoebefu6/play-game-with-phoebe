# Billionaire Blowout — Design Doc

## Overview
A colorful, cute time-attack shopping frenzy: pick one of the world's 20 richest people (real Forbes net worths, July 2026) and race the clock to spend their **entire fortune** on real goods at real market prices — from a $5.99 Big Mac to an $80M Gulfstream. For anyone with a shareable link; one round is 1–3 minutes; the hook is beating your best time and completing the 20-billionaire trophy shelf.

## Core loop
1. Pick a billionaire from the roster (their real net worth becomes your wallet; cartoon avatar icons in `icons/`).
2. Timer starts; a clean shop list shows 10 items spanning the price range ($5.91 Big Mac → $106B rail line), each with instant +1 / +10 / MAX buy buttons.
3. Type in the search bar to fuzzy-match anything in the catalog — prices auto-populate in the same list.
4. Wallet visibly hemorrhages; receipt line scrolls your purchases; exhausted items rotate out of the shelf.
5. Hit $0 (a pulsing Tip Jar row catches the last cents) → confetti, final time + fun stats; beat your best time; trophy lights up on the shelf.

## Tech stack
Single self-contained `index.html`, inline CSS + JS, no external requests, no build step (repo convention). **DOM rendering, not canvas**: goods are absolutely-positioned buttons animated with CSS transforms — easier touch targets, accessibility, and responsive layout; no physics needed.

## Architecture
One file, organized as modules-by-section:
- `DATA` — const JSON: `BILLIONAIRES[20]`, `GOODS[~100]` (embedded snapshot of DATA.md).
- `state` — current run object (see schema).
- `screens` — menu (roster grid) / play / results; toggled by a tiny `showScreen(id)` router.
- `spawner` — keeps 6–9 goods bubbles alive, weighted by price tier vs. remaining wallet (cheap goods early-game clutter is trimmed as fortune shrinks so the endgame is finishable).
- `buy(goodId, qty)` — validates affordability, animates wallet, appends receipt, checks win.
- `search` — input box with fuzzy match (subsequence + prefix scoring) over goods names + aliases.
- `persistence` — load/save best times + trophies.
- rAF loop only for the timer display and bubble drift; all game logic is event-driven.

## Data schema
```js
state = {
  billionaireId: "musk",
  startWorth: 1053000000000,   // integer dollars
  remaining:  1053000000000,
  startedAt: 0, elapsed: 0,    // ms
  purchases: [{ goodId, qty, unitPrice, total }],
  qtyMode: "x1" | "x10" | "x100" | "max",
}
// localStorage key "pgwp:billionaire-blowout":
{ bestTimes: { musk: 94200, buffett: 61000 }, trophies: ["buffett"], settings: { sound: true } }
```
All localStorage reads wrapped in try/catch with `{}` defaults.

## End-to-end flow
Load → hub-styled menu with 20 billionaire cards (AI-generated cartoon avatar from `icons/<id>.png`, inline-SVG chibi fallback, net worth, personal-best time) → tap card → 3-2-1 countdown → play screen (wallet bar, timer, search bar, 10-row shop list with +1/+10/MAX buttons, receipt line) → wallet hits $0 → results screen (time, best-time delta, silliest stat lines, trophy) → replay same billionaire or back to roster. Persistence: read once on load; write on run end and settings change.

## MVP cut (MoSCoW)
- **Must**: 20 real billionaires + net worths; ~100-good catalog with real prices; floating tap-to-buy bubbles; x1/x10/x100/MAX multiplier; live wallet + timer; win screen with time + stats; best time per billionaire persisted; mobile playable; arcade palette + back link.
- **Should**: trophy shelf on roster; fuzzy type-to-buy search; receipt tape; confetti on win; per-item purchase caps so MAX-spam on one good can't trivially finish a run.
- **Could**: sound effects; daily-seeded goods rotation; "weirdest cart" share text; pass-the-phone versus.
- **Won't (this version)**: live price/net-worth APIs (static site — snapshot data with as-of date shown in-game); global leaderboard; real photos (cartoon icons via Midjourney, added as assets later).

## Data provenance
Net worths: Forbes Real-Time Billionaires via forbes.com top-10 article (July 1, 2026) and aggregated top-20 (July 2, 2026). Goods prices: researched July 13, 2026 via anysearch (FRED median home $403,200 Q1 2026; gold $4,166/oz; BTC ~$64,000; Rolex Daytona steel $16,900 MSRP; Ferrari SF90 ~$530,000; 100m superyacht ~$240M; Gulfstream G700 ~$80M; full list in DATA.md). Shown in-game as "Prices & fortunes as of July 2026".

## Open assumptions (flagged for feedback checkpoint)
- Names/likenesses used in a clearly parodic cartoon game with public Forbes figures — kept playful, no negative traits.
- Musk at $1.053T is the intentional "final boss"; roster sorted richest-last so Buffett/Gates side is the on-ramp.
- Bubbles drift slowly (not twitchy) — game tests shopping strategy + speed, not reflexes.
