# MyanmarEnglish — Sayar English

မြန်မာကျောင်းသုံးစာအုပ် အခြေခံ အင်္ဂလိပ်စာ သင်ကြားရေး ဝက်ဘ်ဆိုက် — free English-learning website for Myanmar students (Grades 1–7 + Grade 10), based on the Myanmar state-school English textbooks.

Live site: https://sayarenglish.vercel.app

## What it is

- **Single-page app:** one `index.html` (~11 MB) holds the whole site — all lesson data, the stepped lesson reader, Vocabulary / Grammar / Listening / Reading / Speaking / Writing tools, Games, Question Generator & Solver, Teacher Center, and a Support (KBZPay) button.
- **Lesson data** lives in `G<grade>_TB_EX` objects inside `index.html`: every textbook exercise, in book order, with `picture:` references.
- **Pictures:** AI-generated cartoon illustrations (never textbook scans) in `images/pictures/<grade>-u<unit>l<lesson>-<part>/`, wired to exercises through an `images` array aligned index-by-index with each part's `pictures` array (pad with `null` where an item has no picture).
- **Audio:** book audio in `audio/` — dialogues use book audio ONLY, never AI voices.
- **Videos:** animated dialogue videos in `videos/`.

## How the lesson reader works

- Hash routes: `#/grade-6/unit-1/lesson-1`, `#/grade-6/unit-1/lesson-1/exercise-l2`.
- **One exercise per view** ("View X of N", Previous/Next). A child sees only one exercise at a time.
- **Focus mode:** on lesson and exercise pages the site header, sidebar and unit list are hidden; the lesson sits at the top with a ☰ Menu.
- Exercises are named exactly as the book prints them (Listening 1, Reading 2 …). Lowercase-suffix sub-parts of one book exercise stay together (Reading 2a + 2b = "Reading 2").

## Locked rules — do not break these

- Group two exercises into one view **only** when the Teacher's Guide explicitly instructs teaching them together. Quote the exact TG wording (section + page) with the change. Period-sharing is scheduling, not pairing. Grades with no Teacher Guide get **zero** pairings.
- **Never** add lesson/unit locking or paywalls. The Support button is manual KBZPay only.
- **Textbook-faithful:** never renumber exercises, never invent exercises, never present website-written help as textbook text.
- Never delete lesson data. Keep every existing feature and route working.
- Pictures: free cartoon style only, never textbook scans.

## Verify before you ship

- Run `node --check` on every inline `<script>` block in `index.html` (extract them first; the `application/ld+json` block is JSON-LD, not JavaScript).
- From the deploy folder: `node check-deploy.js sayarenglish/index.html` (checks the JS blocks).
- Count views per lesson against the textbook exercise count; check menu labels against the book's skill headings.
- After deploying, curl the live index and compare its md5 with the local file, and check every referenced image returns HTTP 200 with the exact byte size.

## Hosting

- **Live now on Vercel** (`sayarenglish.vercel.app`), deployed with the Vercel CLI from this folder.
- **Cloudflare Pages: NOT usable on this account right now.** Deploys succeed via the API, but every `*.pages.dev` URL returns HTTP 500 with an empty body — confirmed Nov 14 and again Nov 27, 2026 on two different projects (including a minimal 1-file test). Do not switch hosting to Cloudflare until that is resolved with Cloudflare support.
- This repo is the collaboration copy: other AI assistants edit here, then the maintainer deploys. A push to this repo does not by itself update the live site.
