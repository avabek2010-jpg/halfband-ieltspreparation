# Project notes

freecode reads this file before every change. Add anything it should always remember about this project.

## Half Band (IELTS prep app)
- Live at https://s-prod-7595eb70-70ec-40d2-81a2-fdab2ff8a18f.freecode.page/ (Cloudflare, static `dist/`). Chosen public address: **halfbandprep.com** (canonical, og:url, robots.txt and sitemap.xml point there). WARNING: as of 2026-12-09 the .com registry (Verisign RDAP) returns 404 and DNS returns NXDOMAIN for BOTH halfbandprep.com and gethalfband.com, so the purchase is probably still pending at the registrar — check before promising the domain works. Also: the published host answers 403 to an unknown Host header, so a bare CNAME will not serve the app; either add the domain in Publish or use a registrar 301 forward to the publish URL (fragments survive a 301 — verified). **halfband.com is registered by someone else** (RDAP: registrar Cloudflare, created 2026-04-19, expires 2027-04-19, no DNS) — never tell the user they can have it. Available when checked: halfband.net, halfband.org, halfband.co, halfband.io, gethalfband.com, halfband.study; halfband.app is taken.
- Domain changes go through `bun run domain:set <domain>` (scripts/set-domain.ts), which rewrites index.html, src/lib/site.ts, public/robots.txt and public/sitemap.xml. It deliberately anchors on `/"` and `/og.png"` so the Google Fonts URLs in index.html are never touched — an earlier unanchored version broke the font links.
- `src/lib/logic.test.ts` (run `bun run test`) covers answer matching, unlock-code redemption, band conversion, plan maths and the content data. Keep it passing; it is the only automated check on the papers. Payment rules are pure functions in src/lib/payments.ts (`redeem`) so they can be tested without a browser.
- Payment is manual: students pay the owner on Telegram and the owner replies with an unlock code. `TELEGRAM_HANDLE` in src/lib/payments.ts is the owner's account, **@ibrkh1moff** (the pricing page shows a setup note instead of linking if it ever reverts to the `yourhandle` placeholder). Issue codes with `bun run code:new [count] [startSerial]`. Code checks are client-side by design (salt ships in the bundle) — do not describe them as tamper-proof. Serials map to a `codeGrants` expiry in localStorage, so a code cannot buy two months but can restore its own month.
- App name is **Half Band** (a band moves in half steps). Subtitle "IELTS preparation". Brand mark is a ticket with "½" and a four-colour strip.
- Vite + React + TS, Bun. No backend: progress, drafts and known words live in localStorage (`half-band-progress-v1`; the store also reads the old `band-nine-progress-v1` key).
- Design: exam-paper identity (oatmeal paper, ink, red marking pen, answer-sheet boxes) plus a **module colour system**: listening cobalt, reading violet, writing teal, speaking amber, vocabulary rose, guide slate. Accents are CSS vars set on `.shell[data-route="…"]`, so use `var(--accent)` / `--accent-deep` / `--accent-soft` instead of hardcoding a hue. Red stays reserved for marking and warnings. Fonts: Newsreader (serif), Archivo (UI), IBM Plex Mono (numbers). Page CSS lives in src/pages.css; tokens in src/index.css.
- Content lives in src/data/*.ts (reading, listening, writing, speaking, vocab, band descriptors). Listening uses two genuine public-domain LibriVox recordings in `public/audio/` (Pygmalion Act I, The Gift of the Magi), each with an `<audio>` player, a transcript from the Gutenberg text and a source link. Do not replace them with speechSynthesis; the user asked for real audio. Keep questions aligned with what is actually said in the recordings, and keep the LibriVox credit visible.
- Practice answers are graded client-side in src/components/Quiz.tsx; scores convert to bands via src/lib/types.ts.
- Monetisation: single-month plan, $10 paid once for 30 days, no auto-renewal (`src/lib/plan.ts`). Access is stored in localStorage as `progress.subscription` and checked against a 30s clock tick in the provider; expiry re-locks automatically. Checkout on #/pricing is simulated (no provider connected) and says so on the page.
- Free tier: reading passage 1, listening section 1, writing prompts w1-chart + w2-university, speaking test 1, first 20 vocab words, band guide. Gate new lists with `LockedItem` from src/components/Paywall.tsx.
- Preview must run with `--strictPort`: without it Vite falls back to another port because the platform proxy holds 127.0.0.1:3000.
- First-run intro (`src/views/Intro.tsx`) appears until `progress.onboarded` is true; it asks target band, test date, daily minutes, weakest module and reason, then shows a weekly split from `buildPlan`. Reopen it at #/goal (`editing` mode) from the sidebar or the dashboard goal strip. "Skip for now" completes with defaults so nobody is trapped.
- `todaysPlan(dailyMinutes, focus)` in src/lib/plan.ts sizes the dashboard's three sittings to the chosen daily minutes, so keep the plan copy in that file in sync with the modules.

## Writing assessment (added after launch)

- `src/lib/writing.ts` estimates a band on all four public criteria from the student's own text: Task Achievement/Response, Coherence & Cohesion, Lexical Resource, Grammatical Range & Accuracy. Every criterion returns evidence (`good: true/false`) and the overall is the mean of the four, rounded to the nearest half band.
- It is deliberately conservative and honest about its limits. It caps at 4.5 when the text is under a quarter of the required length or (Task 2 only) is mostly the question reworded. Short scripts are capped in vocabulary, cohesion and grammar because range cannot be demonstrated in 60 words.
- Task 1 and Task 2 use different measures: Task 1 is scored on data coverage/comparison and counts comparative structures as cohesive devices and participle clauses as grammatical range; Task 2 is scored on position, support, opposing view and conclusion.
- Visible in `src/components/WritingReport.tsx` (overall band, four criterion cards with expandable evidence, fixes, strengths, `bandGap`). The self-band `<select>` is gone. The first check auto-logs the band via `addResult`; rechecks after edits do not duplicate the log.
- `bun run calibrate` runs `scripts/calibrate-writing.ts`, a corpus of essays at known rough bands plus both model essays. Current mean absolute error ≈0.4 band. If you change the weights, run it and keep bands monotonic.
- Copy must never claim examiner accuracy. The report ends with a disclaimer saying it is an estimate, not an official IELTS score.

## Findability

- Title is "Half Band — IELTS practice tests with band marking". `index.html` carries WebApplication + FAQPage JSON-LD, an OG image, canonical, `robots.txt` and `sitemap.xml`.
- The dashboard has a visible FAQ section (also useful copy for search engines) and `index.html` has a `<noscript>` summary, since the app renders client-side.
- A hash-routed SPA only exposes the root URL to crawlers; deep links are fragments and are not separate pages. The public name still depends on **halfbandprep.com** being registered — as of 2026-12-10 the registry still returns 404 and DNS returns NXDOMAIN.
- A recheck of the same draft calls `amendResult` (not `addResult`) so the study log holds one sitting whose band is corrected, instead of stacking attempts the student never made. Route titles in `src/components/Shell.tsx` are also the search-facing titles; the root one is "Half Band — IELTS practice tests with band marking".
- The writing paper is 13 prompts: six Task 1 inputs, one per exam visual type (`src/data/writing-task1.ts` — bar, line, pie, table, process, map), and seven Task 2 prompts, one per question type (`src/data/writing-task2.ts`). `src/data/writing.ts` just concatenates them. Prompts carry the real exam rubric text in `prompt` (blank-line separated); `headline()` in Writing.tsx strips the rubric for cards, and `PromptText` styles rubric lines small.
- Task 1 figures are a discriminated union `WritingFigure` in src/lib/types.ts, rendered by `src/components/WritingFigure.tsx`. Every figure has a "read as table/list" `<details>` fallback for accessibility, so do not drop it. Adding a visual type means: extend the union, render it, and add the fallback.
- All 13 model answers land between 7.0 and 7.5 under the assessor (`bun run test` asserts 6.5–8.5). Figure data invariants (pie slices sum to 100, line series lengths match x, table row widths) are also tested — keep them true if you edit the data.

## Owner panel (added 2026-12-10)

- `#/owner` is the seller's panel, gated by an entrance code (`OWNER_CODE` in `src/lib/owner.ts`, currently `sadiya`). It sits outside the student flow in `App.tsx` (no intro, no rail). Entry points: the "Owner panel" tiny link in the rail footer (desktop) and a line on #/pricing (phones hide `.rail-foot`).
- Three tabs: issue a code (records buyer, serial, amount, note and prints a paste-ready Telegram message), sales ledger (search, refund, remove, CSV export/copy), and support & revoke (code lookup + generated `REVOKED_SERIALS` line for payments.ts).
- The ledger is localStorage-only (`half-band-owner-v1`) and never published. Panel serials start at 1001 so they cannot collide with `bun run code:new` serials. Pure helpers live in `src/lib/owner.ts` and are covered by tests — keep tests passing if you change the shape.
- Never claim the panel can open or close a student's papers: access is per-browser. Do not add a student-facing admin route or a server dependency.

## Owner panel: Google sign-in (2026-12-12)

- `src/lib/ownerAuth.ts` verifies a Google ID token before the panel opens: RS256 signature against Google's JWKS, `aud` = our OAuth client, Google issuer, `email_verified`, unexpired, and the email on an allowlist. Tests mint a real RSA key and sign tokens, so the signature path is exercised (forged payloads fail).
- Config is build-time and public: `VITE_GOOGLE_CLIENT_ID` and `VITE_OWNER_EMAILS` (comma list) — see `.env.example`. Build with them set (`VITE_...=… vp run build`), then publish. With either value missing, `#/owner` falls back to the entrance code so a local build never locks the owner out.
- The OAuth client's authorised JavaScript origin must include the publish origin (and halfbandprep.com once live), or Google refuses to render the button.
- A verified session is cached in `half-band-owner-session-v1` until the token expires (~1 hour); "Lock panel" clears it. Expect a fresh sign-in after that.
- Ceiling to state honestly: this is a client-side gate in a static bundle. It stops other people signing in, but someone editing the JavaScript on their own machine can still reach the panel. Real enforcement would need a server that holds the code salt.

## Word lists (2026-12-12)

- `src/data/word-lists.ts` holds six themed lists of fifteen words (environment, education, technology, health, society, economy = 90 entries), kept separate from the original fifty in `src/data/vocab.ts`. `wordListTotals.words` feeds the header count (140 words with access).
- Vocabulary has a deck strip above the topic chips: "Core fifty" plus the six themes. Each card shows known/total from `progress.knownWords`, so progress is per list without a new storage shape.
- Free accounts still get 20 core flashcards. A themed list is visible but locked (with a $10 chip) and clicking it shows an upgrade panel; the topic chips are hidden inside a theme because the list is already themed.
- On phones the deck strip is a horizontal swipe row (`.deck-row` flex, 154px cards) so the flashcards start sooner; desktop is 4 columns with the core card spanning two.
- `bun run test` asserts every list has 15 words, unique across lists, with a meaning, example containing the word, and synonyms.

## 300-question practice bank (2026-12-12)

- `src/data/reading-bank-a.ts` + `reading-bank-b.ts` = 10 original passages (`bank-a-1..5`, `bank-b-1..5`, numbered 3–12), 20 questions each = 200. `src/data/listening-bank.ts` = 10 drill sets (`l3..l12`) over the two existing LibriVox recordings, 10 questions each = 100.
- All prose is original and written for this app; the listening answers are drawn from the published public-domain transcripts, never from a real IELTS paper.
- Loading: `reading-bank.ts` and `listening-bank-load.ts` dynamic-import the data on demand (same pattern as the writing bank), so the first paint stays small. Counts live in `bank-size.ts` and are asserted in tests, so printed copy cannot drift from the data.
- Pages show a "Practice bank" section behind an ordinary button (not loaded until opened) with search and paging. Free accounts see the cards locked.
- Drill sets carry `transcript: []`; the Listening view borrows the transcript of the section sharing their `audio` path.
- `bun run test` asserts 300 questions, unique ids/numbers, 1–20 numbering, mcq/match answers present in options, text answers findable in the passage, and listening text answers present in the real transcript. Keep those true when editing content.
- `.transcript` is capped at 420px with its own scrollbar; the full Shaw scene is thousands of words and would otherwise push the questions thousands of pixels down.

## Public launch on the freecode.page host (2026-12-12)

- The site is publicly readable at the publish URL — an anonymous browser load returns 200 and renders the app; nothing needs signing in.
- Until `halfbandprep.com` is registered, that host is the canonical one: `bun run domain:set s-prod-7595eb70-70ec-40d2-81a2-fdab2ff8a18f.freecode.page` rewrote `SITE_URL`, `index.html` (canonical, og/twitter, JSON-LD), `robots.txt` and `sitemap.xml`. Before this, link previews asked for an `og.png` on a domain that does not exist, so shared links had no card.
- One script flips everything back when the domain is bought: `bun run domain:set halfbandprep.com`, then rebuild and republish. Owner payment messages use `SITE_URL`, so they follow the same switch.
- Verified live after publish: anonymous load returns 200, home/reading/listening/pricing/vocabulary render on a 390px phone with no horizontal overflow and no console errors, and `/og.png` serves 1200×630 so shared links get a card.

## Speaking question bank (2026-12-13)

- `src/data/speaking-bank.ts`: 200 original questions in exam format — Part 1: 20 topics × 5 = 100; Part 2: 40 cue cards; Part 3: 12 topics × 5 = 60. Types `SpeakingTopicQuestions` and `SpeakingCuePrompt` live in `src/lib/types.ts`.
- Nothing is copied from an official paper (real IELTS questions are never published). The topics and wording follow the exam; the page says so, and the copy should keep saying so.
- The bank is small enough to import directly — unlike the reading/listening/writing banks there is no dynamic loader.
- Speaking page: a collapsed "Practice bank · 200 questions" section with Page 1/2/3 tabs, search and paging (six items at a time). Free accounts get a locked panel, not the questions.
- Any Part 2 card opens a standalone trainer (`cueIndex` state) with the 1-minute prep / 2-minute talk dial and previous/next navigation, reusing the full test's `mode` state.
- `speakingBankSize` is asserted in tests alongside exact topic/question counts, cue-card shape and no in-bank duplicates (63 tests).
- Verified live after publishing the speaking bank (2026-12-13): the deployed bundle carries the Part 1/2/3 tabs, the 40-card cue trainer and locked state for free accounts; a paid code opens the bank and the cue clock starts at 01:00.
- 2026-12-17: republished to a new, shorter host: https://halfband-ieltspreparation.freecode.page/ (the old s-prod-7595eb70… address still answers 200). `bun run domain:set halfband-ieltspreparation.freecode.page` now points SITE_URL, canonical, og/twitter, JSON-LD, robots and sitemap at the new host; it needs one more Publish to go live.

## Study league (2026-12-17)

- "Study league" is a weekly, device-only game over real practice — there are no accounts and no other students. The page says so in plain words; keep it that way and never imply a leaderboard of real people. The "pace" rows on the board are fixed division targets filling evenly across the seven days (today counts as banked), not simulated rivals.
- Pure rules in `src/lib/league.ts`: `XP` awards, `DIVISIONS` (Bronze 0 / Silver 60 / Gold 140 / Platinum 260 / Diamond 420, weekly XP), `localDay`, `weekStart` (Monday, local time), `weekDayKeys`, `weekXp`, `lastWeekXp`, `totalXp`, `streak`, `xpForResult`, `backfillActivity`, `divisionFor`, `paceLanes`, `XP_RULES`.
- XP awards: reading/listening sitting 10 + 2 per correct answer; writing check 40 (first check of a prompt only — `addResult` skips XP when a writing result with the same id is still in the recent list); word marked known 1 (once; unticking keeps the point, re-ticking earns nothing); a Part 2 cue card whose 2-minute talk timer reaches zero 15 (`finishCue`, once per card, tracked in `cueCards`).
- `Progress` gained two additive fields: `activity: Record<"YYYY-MM-DD", number>` (local day → XP) and `cueCards: number[]`. `read()` backfills `activity` from older `results` once when the field is absent, so pre-league sittings appear on the board. Same `half-band-progress-v1` key, no version bump.
- `DialTimer` (`src/components/Timer.tsx`) takes an optional `onFinish`, fired once each time the countdown reaches zero (never on reset); the cue trainer passes it only in the 2-minute "talk" mode.
- Route `/league` (`src/views/League.tsx`), rail item under Study desk with box `XP`, dashboard sidebar `league-mini` card and an FAQ entry. The league is free for everyone (it rewards study rather than gating content).
- Ladder rungs narrow by 8% per division toward Diamond and widen at the bottom; the rung you are on always spans the full column as the landing. Below 640px every rung is full width.
- Tests in `src/lib/logic.test.ts` cover XP awards, week boundaries (month/year crossing, Sunday vs Monday), week/last-week sums, streaks, division thresholds, pace lanes and backfill (70 tests total).

## Reading review — find the mistake in the passage (2026-12-17)

- After a reading sitting is submitted, a review card lists the mistakes (default tab) or all answers. Each row shows your answer, the correct answer, the explanation, the paragraph the explanation names, and a button that scrolls to and highlights the proof sentence in the passage. Wrong answers are also marked inside the passage itself: a red `Q{id}` badge floated at the paragraph (`para-flags`) that jumps back to the question, and a yellow highlight on the sentence (`mark.ev-hit`) with a `Q{id}` superscript. Choosing a review row gives that mark `.is-focus`.
- No per-question evidence data was added. `src/lib/evidence.ts` derives it: `namedParagraphs()` reads "Paragraph B" (also "Paragraphs B and C") out of `q.explanation`; `quotedSentence()` prefers a sentence containing text quoted in single quotes; `bestSentence()` otherwise scores sentences in that paragraph by shared content tokens (stemmed, stop words removed; needs ≥2 hits or returns -1 = whole paragraph). `locateEvidence()` falls back to searching all paragraphs for a quote when no letter is named, and returns `null` when there is nothing to point at (NOT GIVEN). Measured on the current 226 questions: 191 resolve to a sentence, 31 to a whole paragraph, 4 are NOT GIVEN with no spot. The test asserts every non-NOT-GIVEN question resolves and spot labels/sentences stay in range.
- `sentence: -1` renders the paragraph tinted (`.para-whole`) instead of a sentence mark. `noEvidenceNote()` explains the NOT GIVEN case in the row.
- Review state lives in `Reading.tsx` only (`focus`, `showAll`, `pendingScroll`); Retake clears it. Highlighting only ever appears after submit. `QuestionField` is untouched, so listening is unaffected.
- Explanation text in the bank was not rewritten; if an explanation names a paragraph by nothing but paraphrase the matcher falls back to whole-paragraph tint (never wrong, just less precise). When authoring new questions, name the paragraph letter and quote a short phrase when possible.
- Tests: 72 total. CSS block "Reading review" at the end of `src/pages.css`.

## Unlock codes live on the "Unlock everything" page (2026-12-18)

- There is no separate unlock page. `/pricing` — rail item "Unlock everything" (label becomes "Full access" when active) — is both the plan chooser and the place to enter a code. The page heading is "Unlock everything." and the unlock panel sits directly under the header, above the three plan cards ("Three ways to buy the same access", `#plans`): a student who has paid sees the box without scrolling past prices.
- Layout of `src/views/Pricing.tsx`, top to bottom: header → unlock panel → plans heading + plan grid → "How paying works" → free strip → two help cards ("If the code does not go through", "What a code does and does not do") → feature table → month/payment cards → owner link.
- Unlock panel states: free → kicker "ALREADY PAID ON TELEGRAM?", h2 "Enter your unlock code.", large form + "Where do I get a code?" steps (handle, three prices, reply) with the Telegram button; just unlocked → `.unlock-done` "Access unlocked." with expiry and two buttons (local to the page, shows until you leave); active → "ACCESS IS OPEN" / "You are already unlocked until …", "Add this code" button, and a "Remove on this device" link in the panel head. Re-entering the same code never doubles days (store behaviour unchanged).
- The shared form is `src/components/UnlockForm.tsx`: `tone="dark"` is the original dark styling still used by the owner gate; default light with `large` is the big input on Pricing, with a Paste button that reads the clipboard and falls back to a hint. Input is forced uppercase on change; `normaliseCode` forgives lowercase, spaces, missing dashes and O/0, I/1. Error is `role="alert"` with `aria-invalid`/`aria-describedby`, focus returns to the input.
- `#/unlock` is an alias: `aliases` in `Shell.tsx` `useRoute()` maps it to `/pricing` so older links and shared hashes land on the right page with the rail item highlighted. No `/unlock` nav item and no `Unlock.tsx`.
- Entry points all point at `#/pricing`: the dashboard free-plan card ("Already paid? Enter your unlock code →", `.plan-mini-code`), each `LockedItem`'s single "Unlock" button, `UpgradeNote` ("… or enter your unlock code"), and the FAQ answer for "How do I get access after paying?".
- Never link to an element id with a bare `href="#…"` inside this app — the router reads `location.hash`. Scroll-to instead (`scrollIntoView`), as the "Back to the code box ↑" button does.
- Tests: the unlock round-trip test also checks a messy pasted code (`"  hb1yhq3zgpn76 "`) redeems. CSS: "Enter unlock code page" block plus `.plans-head` / `.plan-mini-code` at the end of `src/pages.css`.
