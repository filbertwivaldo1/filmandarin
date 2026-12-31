# FillMandarin AI

A complete HSK 1–6 Mandarin learning platform: vocabulary database, clickable flashcards,
six quiz modes, an AI tutor, a typing trainer, placement test, weakness analysis and full
local progress tracking. Vanilla HTML/CSS/ES modules on the front end, a zero-dependency
Node proxy for AI on the back end.

## Requirements

- Node.js 18+ (no npm packages needed — the server uses only the standard library)
- A modern browser (Chrome, Edge, Firefox, Safari)

## Quick start

```bash
node api/server.js
# open http://localhost:8787
```

The server does two things:

1. Serves this folder as static files (ES modules and `data/*.json` need real HTTP, so do not
   open `index.html` via `file://`).
2. Proxies AI requests to an OpenAI-compatible provider via `POST /api/chat`.

## Built-in AI (works with no key and no env)

The app ships with `js/ai-local.js`, an on-device AI engine that runs entirely in the
browser. It is used automatically whenever the server AI is not configured or unreachable,
so writing/translation grading and the chat tutor keep working:

- Flexible "abstract answer" grading: synonyms, paraphrase, number/measure-word
  equivalence and edit-distance fuzzing mean a correct answer phrased differently from the
  reference still scores well. Works for Mandarin and for id/en/es/fr targets.
- Writing feedback: length, hint usage, punctuation, connectors, vocabulary variety and
  common error patterns (是+adjective, repeated particles, Latin text, etc.).
- Tutor replies: explains a word, its characters, grammar patterns and study advice straight
  from the vocabulary database.

The token/key-based server AI (below) still takes priority when it is reachable; the local
engine is the guaranteed fallback. No API key ever needs to reach the browser.

## AI configuration

The API key lives **only on the server** (never in the browser). Configuration is read from
`api/.env` (gitignored), falling back to real environment variables:

```ini
AI_API_KEY=your-key
AI_BASE_URL=https://your-provider.example.com/v1   # OpenAI-compatible base
AI_MODEL=the-exact-model-name-the-provider-offers
PORT=8787
```

- `GET /api/health` → backend status; `GET /api/health?ping=1` also pings the provider.
- `GET /api/models` → lists the model names the provider actually exposes.
  In the app: **Settings → AI → “List provider models”**, then put a real name into `AI_MODEL`.
- `node tools/probe-provider.js` → tries a list of candidate endpoints with your key, prints
  which one answers, its model list, and verifies a real chat completion.

**Honesty rule:** the app never pretends the AI is available. If the provider is unreachable
or the key is invalid, the status chip shows *AI offline / AI limited*, writing and translation
answers fall back to a clearly-labelled basic word-level check, and chat shows the real error.

> Note (DeadCode / `deadcode.ai`): as probed during development, `api.deadcode.ai` does not
> resolve, `deadcode.ai` serves a placeholder page, and its `/v1/chat/completions` returns
> HTTP 403 to non-browser clients. Until you have the provider's real base URL + model name,
> keep the app running without AI — everything else works — or point `AI_BASE_URL` at any
> OpenAI-compatible provider.

## Project structure

```
index.html            app shell
style.css             design system (light/dark themes, responsive)
js/
  app.js              boot, router, theme, global 1-hour session timer
  store.js            IndexedDB (progress, sessions, history, chat) + localStorage (settings)
  i18n.js + i18n/     UI languages: English, Bahasa Indonesia, 简体中文, 繁體中文
  vocab.js            vocabulary engine, search, sentence segmentation
  ai.js               AI client (talks only to /api/*; key never reaches the browser)
  ai-local.js         built-in on-device AI: flexible answer grading + tutor (no key needed)
  chat.js             chat UI with the 500-message cap
  analysis.js         stats, streaks, weakness analysis
  quiz/               session engine (timer, randomization), generators, local checkers
  views/              home, flashcards, panel, quiz, ai-assistant, typer, profile, settings, onboarding
api/server.js         static server + /api/chat, /api/models, /api/health
data/                 vocabulary parts + question banks + manifest.json
tools/                validate-data.js, probe-provider.js
```

## Vocabulary data format

`data/manifest.json` lists the part files per HSK level. Each word:

The database currently holds ~1,160 words with example sentences (about 1.5x the standard
HSK set per level), split across the part files listed in the manifest.

```json
{
  "t": "关系", "p": "guānxi", "m": "hubungan; relasi",
  "pos": ["n"], "n": "catatan penggunaan",
  "x": [{ "t": "我们之间的关系很密切。", "p": "…", "m": "Hubungan kami sangat dekat." }],
  "d": [{ "k": "n", "m": "…", "x": [ /* contoh per kelas kata, jika multi-POS */ ] }],
  "c": [{ "t": "关", "p": "guān", "m": "…", "n": "…" }]
}
```

- Words with multiple parts of speech use `d` (one entry per POS, each with its own meanings and
  example sentences).
- Every character in every example sentence is clickable in the app; the right panel explains
  the character vs the compound and hosts the per-word AI chat.

Question banks: `reading.json` (passages with MCQ + ordering questions), `grammar.json`
(fill-the-blank patterns), `writing.json` (prompts + hints + min chars), `translation.json`
(zh/id/en/es/fr), `paragraphs.json` (shuffled sentences + explanation), `placement.json`.

Validate everything (structure, duplicates, example coverage per level):

```bash
node tools/validate-data.js
```

## Quiz engine

- **Timer:** wall-clock, 1 hour maximum. There is no `setInterval` dependency for correctness —
  each session stores `startedAt`/`endsAt`, survives navigation and reloads, and shows a floating
  widget on other pages. On expiry a non-closable modal returns the learner to Home; unsubmitted
  answers score 0.
- **Randomization:** question ids are recorded per quiz type + level in IndexedDB. New sessions
  prefer unseen ids; when a pool is exhausted it resets but excludes the previous session's ids,
  so you never get the same set twice in a row.
- **AI grading:** writing and translation answers are graded by the AI when available, otherwise
  with a clearly-labelled basic check. Every quiz result feeds the profile and weakness analysis.

## Storage & backup

Profile, placement, quiz sessions, question history, flashcard states, chat and activity live in
IndexedDB; theme and UI language live in localStorage — per device and browser, never merged.
Settings → Data → Export/Restore moves a JSON backup between devices.

## Troubleshooting

- **Vocabulary fails to load:** serve via `node api/server.js` (or any static server). `file://`
  will not work.
- **AI chip says offline:** that is accurate — the provider is unreachable or the key is invalid.
  Check Settings → AI (Test connection / List provider models) and `api/.env`.
- **Wrong answers to quiz banks:** run `node tools/validate-data.js` to catch structural issues.
