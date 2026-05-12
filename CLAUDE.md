# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page web app ("エナガ・SAPPORO 支援記録システム v3.5") that turns pasted LINE chat logs into a Japanese welfare support record by calling the OpenAI Chat Completions API. Deployed to Vercel.

The whole project is three files of source plus `vercel.json`:

- `index.html` — the entire frontend (HTML + inline CSS + inline JS, no framework, no build).
- `pages/api/generate-record.js` — Vercel serverless function that proxies to `https://api.openai.com/v1/chat/completions` (model `gpt-4`).
- `api/gpt-record.js` — **legacy / stale** copy of the same handler (see Gotchas).
- `vercel.json` — rewrites `/` to `/index.html`.

There is no `package.json`, no test runner, no linter, no bundler. Vercel auto-detects the `pages/api/` directory and serves each file as a serverless function.

## Commands

There is no local toolchain. Typical workflows:

- **Run/preview locally:** `npx vercel dev` (requires the Vercel CLI; spins up the static site and the `pages/api` function together). Plain `open index.html` works for the UI but `/api/generate-record` will 404.
- **Deploy preview:** `npx vercel`
- **Deploy production:** `npx vercel --prod`
- **Required env var:** `OPENAI_API_KEY` must be set in the Vercel project (and locally for `vercel dev`). The handler returns HTTP 500 with `APIキーが未設定です` if it is missing.

## Architecture

Request flow:

1. User pastes LINE text into the `<textarea id="lineData">` in `index.html` and clicks the button.
2. `generateRecord()` in `index.html` POSTs JSON to `/api/generate-record`.
3. `pages/api/generate-record.js` calls OpenAI Chat Completions with a fixed Japanese system prompt that instructs the model to act as a welfare support worker and produce a record covering 開始連絡 / 作業中連絡 / 終了連絡. Model: `gpt-4`, `temperature: 0.6`, `max_tokens: 1800`.
4. The handler returns `{ result: <assistant message content> }`; the frontend renders it into `#recordOutput`.

The system prompt is the product. Most meaningful changes are either UI tweaks in `index.html` or wording / model / parameter changes in the serverless handler.

## Gotchas (verified at time of writing)

These are real bugs in the tree, not hypotheticals — flag or fix as appropriate when touching this code:

- **Frontend/backend field-name mismatch.** `index.html:134` sends `{ lineData }`, but `pages/api/generate-record.js:9` destructures `lineText` from `req.body`. The handler therefore sends an `undefined` user message to OpenAI. Any change that touches the request payload should reconcile these two names.
- **Stale duplicate handler.** Commit `63a3068` is titled "Delete old api/gpt-record.js file" but `api/gpt-record.js` still exists on disk and is identical in behavior to `pages/api/generate-record.js`. Vercel will also expose it as `/api/gpt-record`. Prefer editing `pages/api/generate-record.js` (the path the frontend actually calls) and delete `api/gpt-record.js` outright rather than keeping them in sync.

## Conventions

- UI strings, comments in commit messages, and the OpenAI system prompt are all in Japanese — preserve that when editing user-facing text.
- No build step means changes to `index.html` ship as-is; keep the inline CSS/JS style rather than introducing a bundler unless the user asks.
- Branch naming used by recent automation: `claude/<topic>-<suffix>` (e.g. the current branch). Push with `git push -u origin <branch>` and do not open a PR unless explicitly asked.
