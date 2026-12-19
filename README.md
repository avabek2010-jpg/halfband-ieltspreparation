# Half Band

An IELTS study desk: timed listening and reading papers, thirteen writing prompts (every
Task 1 visual type and every Task 2 question type) marked against the four band criteria,
speaking tests with cue-card timers, an academic vocabulary deck and the band
descriptors. Everything is marked in the browser and saved on the device.

## Run it

```sh
bun install
bun run dev --port 3000 --host 0.0.0.0 --strictPort
```

`--strictPort` matters in this workspace: the preview proxy holds `127.0.0.1:3000`, so
without it Vite silently moves to another port and the preview panel shows the wrong app.

Other scripts: `bun run build`, `bun run lint`, `bun run test` (30 tests over answer
marking, unlock codes, band conversion, the study plan, the writing assessor and the
content files), and `bun run calibrate`, which scores a corpus of essays at known bands
and prints the mean error so the writing assessor stays calibrated.

## How it is put together

- React + TypeScript, built with Vite. No backend.
- `src/data/` holds all the content — passages, listening transcripts, prompts, speaking
  tests, vocabulary and band descriptors. Add new material there.
- `src/lib/store.tsx` keeps progress in `localStorage` under `half-band-progress-v1`
  (it also reads the older `band-nine-progress-v1` key so existing progress survives).
- `src/lib/plan.ts` turns the student's goal answers into a weekly split and today's
  sittings.
- `src/views/Intro.tsx` is the first-run goal-setting flow; reopen it at `#/goal`.
- `src/views/Pricing.tsx` holds the $10 single-month plan. Payment happens on Telegram:
  the student messages the handle, sends $10, and pastes back an unlock code.

## Putting it on a real domain

`halfband.com` is already registered by someone else, so it is not available. This build is
set up for **gethalfband.com** (`bun run domain:set gethalfband.com` has already been run).
To switch to another address:

```sh
bun run domain:set halfband.net
bun run build
```

That rewrites the canonical URL in `index.html`, `src/lib/site.ts`, `public/robots.txt` and
`public/sitemap.xml` together (fonts and other third-party URLs are left alone). Then
republish and, at your DNS host, either attach the domain to the published site or set a
redirect from it to the publish URL. `public/robots.txt` and `public/sitemap.xml` tell
search engines what to index; submit the sitemap once the domain resolves.

## Taking payment

1. The Telegram username lives in `TELEGRAM_HANDLE` in `src/lib/payments.ts` (without the @); it
   is currently `ibrkh1moff`. If it is ever set back to the `yourhandle` placeholder, the pricing
   page shows a setup note and links nowhere.
2. When someone pays, run `bun run code:new` and send them one code. `bun run code:new 25 100`
   issues 25 codes starting at serial 100 — keep a note of which serial went to whom.
3. The student pastes the code on the pricing page. It opens 30 days on their browser.

Codes are checked in the browser, so the salt in `payments.ts` ships in the bundle. That
stops typos, guessing and casual sharing, but it is not server-grade enforcement: a
determined person could read the bundle and mint codes. Changing `CODE_SALT` invalidates
every code already issued. The same code can be re-entered and restores the month it
already paid for, so a cleared browser is recoverable, but it cannot buy two months.

## Design notes

The interface is built to look like an exam paper: warm paper, dark ink, a red marking
pen, answer-sheet boxes and numbered questions. Colour is used as information rather
than decoration — each paper owns one hue, and that hue follows the student everywhere
inside it.

| Route | Paper | Accent |
| --- | --- | --- |
| `/listening` | Listening | Cobalt `#2a56c6` |
| `/reading` | Reading | Violet `#6d43a8` |
| `/writing` | Writing | Teal `#0f7b6c` |
| `/speaking` | Speaking | Amber `#b8600c` |
| `/vocabulary` | Vocabulary | Rose `#b5336b` |
| `/guide` | Band guide | Slate `#3c5a7a` |

Per-page accents live on `.shell[data-route="…"]` in `src/index.css`, so any new element
can simply use `var(--accent)`, `var(--accent-deep)` or `var(--accent-soft)`. Red is
reserved for marking and warnings, and the highlighter yellow for revision notes.

Typefaces: Newsreader (reading and headings), Archivo (interface), IBM Plex Mono
(numbers, labels, timers).
