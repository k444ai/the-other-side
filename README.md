# The Other Side

An interactive virtual Ouija board. Ask a question and a heart-shaped planchette glides across an antique board, spelling a short, witty answer one letter at a time. For entertainment only.

## Run locally

Requires Node 18 or newer. No dependencies to install.

```bash
cp .env.example .env     # then paste your Anthropic API key into .env
npm start
```

Open http://localhost:3000.

Without an API key the board still works, using a built-in set of 200+ witty answers sorted by topic.
With a key, `server.js` asks Claude for an answer tailored to each question. The key stays on the server and questions are never stored or logged.

## How it works

- `public/index.html` is the whole front end: SVG board, spring-style planchette motion, candlelight and dust, optional chimes, session history (in memory only).
- `server.js` serves that page and exposes `POST /api/reading` (`{ "question": "...", "recent": [] }` returns `{ "answer": "..." }`). It validates input, rate-limits to 20 requests a minute per IP and rejects self-harm and violence questions; the page then shows a supportive message instead.
- If the API call fails, the page falls back to its local keyword-based answer engine.

## Deploying

Any Node host works (Render, Railway, Fly.io): set `ANTHROPIC_API_KEY` as an environment variable and use `npm start`. Never commit `.env`.
