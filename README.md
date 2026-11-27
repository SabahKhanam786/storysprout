# StorySprout — AI Bedtime Stories for Kids

**SLAY HACKS 2026 entry** · Single-page static web app · **$0 to run** · No sign-up, no server, no login.

A parent types a child's name + a theme (e.g. "a brave little goat") + a moral →
the app produces a short **illustrated** bedtime story in **6 languages —
English, Roman Urdu, Italian, French, Spanish, Arabic**,
with **read-aloud** (browser speech) and a **printable** page.

## Run it

```bash
cd slay-storysprout
python3 -m http.server 8123
# open http://localhost:8123/index.html
```

Or just double-click `index.html` — it works from `file://` too.

## Features

- **Personal stories:** name, boy/girl pronouns, theme (with one-tap idea chips),
  6 morals (kindness, courage, honesty, sharing, patience, helping), 6 languages
  (English, Roman Urdu, Italian, French, Spanish, Arabic), short (~1–2 min) or medium (~3–4 min).
- **Real AI text:** Pollinations text API (free, no key) — see "AI providers".
- **Real AI picture:** one Pollinations cover illustration per story (seeded, so the
  same story gets the same picture); a hand-drawn SVG night scene appears if the
  picture service is busy.
- **Read aloud:** Web Speech API, with Stop. Each story reads in its own
  language (Italian, French, Spanish, Arabic voices; Roman Urdu reads with an
  English voice, noted in the app). Arabic stories read right-to-left.
- **Print:** clean print stylesheet — story only, no form or buttons.
- **Copy story / Another version:** one-click copy; re-rolls a new version.
- **Honest source labels:** every story card says who wrote it
  ("AI story · Pollinations" / "AI story · Hugging Face" /
  "A StorySprout tale — written offline").

## AI providers — and an honest correction

The original plan assumed a free Hugging Face Inference API tier. **That no
longer exists.** Checked 23 Nov 2026: Hugging Face replaced the old free
serverless Inference API with Inference Providers (pay-as-you-go); a free
account gets **no inference credits**, and calls need purchased credits or a
PRO plan. So Hugging Face is an **optional upgrade** in this app, not the free
path — and the app says so on the page.

| Provider | Role | Cost | Key needed? | Verified live 23 Nov 2026 |
|---|---|---|---|---|
| **Pollinations text** (`text.pollinations.ai/openai`, model `openai` / GPT-OSS 20B) | Story text (primary) | $0 | No | ✅ HTTP 200, sensible reply in ~6 s |
| **Pollinations image** (`image.pollinations.ai/prompt/…`) | Cover illustration | $0 | No | ✅ HTTP 200, real 768×768 JPEG — after one 503 "at its limit, retry after 10 s" |
| **Hugging Face** (`router.huggingface.co/v1/chat/completions`) | Story text (optional, tried first *only* if a token is saved in Settings) | Credits / PRO | Yes — token + credits | Not tested live (needs a token + credits) |

**Rate limits (Pollinations free lane):** about one request per IP every 45 s
for text, same for images; past the limit it returns **402** with a
`Retry-After` header. The app catches 402, tells the user the wait, and falls
back to an offline tale immediately — the app never shows an error page.

**Fallbacks (all automatic):**
1. If a Hugging Face token is saved: HF → Pollinations → offline tale.
2. Without a token: Pollinations → offline tale.
3. If the picture fails: hand-drawn SVG night scene (9 keyword scenes:
   goat, dragon, star, moon, sea, forest, bear, robot, default).
4. The offline tale generator is deterministic per (name + theme + moral +
   language + attempt), with correct boy/girl forms in all 6 languages and a
   theme-flavour line.

**Privacy:** no accounts, no tracking, no uploads. The child's name leaves the
browser only inside the story request to the AI service in use. An optional
Hugging Face token is stored only in the user's own browser
(`localStorage`) and can be cleared from Settings.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app — HTML + CSS + JS, single file, no CDN, no build step |
| `README.md` | This file |
| `demo-video-script.md` | 2–4 min demo-video outline for the submission |

## Tests run (23 Nov 2026)

- **Live API checks:** Pollinations text GET → HTTP 200 (~6 s); Pollinations
  image → first call HTTP 503 (rate limit), retry after 50 s → HTTP 200,
  real 768×768 JPEG (107 KB). Confirms the fallback design is necessary.
- **Logic tests** (Node): **240/240 passed 27 Nov 2026** — all 6 languages ×
  boy/girl × short/medium × all 6 morals, titles, prompt building, AI-text
  parsing, image URL + SVG scenes. (Earlier run 23 Nov: 36/36 for English +
  Roman Urdu.) Two real bugs found and fixed by the tests: a capital `{Wo}`
  slot in one Roman Urdu ending, and the English article ("a lost star")
  sounding wrong inside Roman Urdu dialogue.
- **HTML validation:** no unclosed/mismatched tags.
- **Serve check:** `python3 -m http.server` → `index.html` HTTP 200 (42 KB).
- **Real-browser click-through (26 Nov 2026, headless Chromium via Playwright, app served on localhost:8123):** page loads, form renders, Roman Urdu story (Aya, brave little goat, Courage, Short) + English story both generate, Copy works, Another version works, print stylesheet renders to PDF. **Found + fixed the same night:** the offline Roman Urdu templates used hardcoded masculine verbs for the child ("kehta thi", "kar raha thi") — 5 new gender slots added to the pronoun tables (`raha`, `kehta`, `dekhta`, `chahta`, `rakhta`) and 6 template lines fixed; re-tested 26 Nov — girl stories now read "kehti thi" / "kar rahi thi" correctly. Also added an inline SVG favicon (killed a 404). **Live AI could NOT run from this test machine:** the browser cannot open proxy tunnels here (even example.com fails), and Pollinations' free lane returned HTTP 402 "Free limit reached: 100 replies a day per IP" (resets 00:00 UTC = 05:00 PKT 27 Nov) — the app handled it exactly as designed (offline tale + honest "written offline" label + SVG night scene). **Read-aloud not verifiable in headless** (0 voices installed; the app's onerror handler resets the buttons gracefully — code reviewed, correct). Live-AI round-trip still needs one check from a normal browser (Sabah's laptop) or after the quota resets.
- **Pollinations status 26 Nov evening:** text + image APIs return HTTP 402 (daily free limit for this shared IP exhausted); quota resets 00:00 UTC (05:00 PKT 27 Nov). Record the demo video after the reset, or honestly with the offline tale (the video script allows this).

## Still needed for the SLAY submission (not done here)

- [ ] GitHub account + public repo with this code (repo link is a required field)
- [ ] Live demo link — free hosting (GitHub Pages is the obvious $0 choice)
- [ ] Devpost account + submission (title, overview, problem & solution,
      AI implementation write-up, screenshots, demo video 2–4 min)
- [ ] Demo video recorded from the app (see `demo-video-script.md`) — record AFTER the Pollinations quota resets 05:00 PKT 27 Nov, or honestly with the offline tale (script allows this)
- [x] Screenshots of the app (26 Nov click-through: `ss-1-form.png`, `ss-2-story-ru.png`, `ss-3-story-en.png`, `ss-print.pdf`)
- [x] Browser click-through test (26 Nov — see "Tests run" above; test script `../reddit-daily-souq/spike/storysprout-clickthrough.mjs`, results `clickthrough-results.json`)
- [ ] Confirm how SLAY pays winners — the contest page does not publish a
      payment method ("communicated to winners"); ask before counting on the $2,000

Deadline: **Tue 8 Dec 2026, 03:00 PKT** · Target submit date: **Thu 27 Nov 2026**.
