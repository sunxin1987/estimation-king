# Estimation King — 物理估算王

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Live app:** https://sunxin1987.github.io/estimation-king/
**Demo round (no login):** append `?demo=1` to the app URL.

A game the AI judges: five rounds of wild Fermi estimation. How heavy is an
elephant? How much does the air in a classroom weigh? Type your estimate
**and your reasoning** — the AI judge scores your order of magnitude
(within ×1.5 = 100 pts, right order of magnitude = 60), critiques your
reasoning step by step, then reveals the true value and the neat way to
estimate it. English UI; write your reasoning in English or Chinese and the
judge replies in your language.

All 12 questions, true values, and estimation methods are **preset and
checked** in the page; the model is instructed to judge only against those
facts, so it cannot invent a different answer. Scoring by ratio is computed
deterministically in the browser; the AI delivers the verdict and feedback.

## How it works (BYOP — Bring Your Own Pollen)

- Click **Connect with Pollinations**: you sign in at enter.pollinations.ai and approve
  a small Pollen budget. The app receives a temporary scoped key in the redirect
  fragment, keeps it in `sessionStorage` for this tab only, and calls
  `https://gen.pollinations.ai/v1/chat/completions` with model
  `deepseek/deepseek-v4.1-flash-1017`, which runs on **Quest balance** — the complete
  default experience works on quest credit.
- Judging is billed to **your own** Pollen balance; the developer pays nothing.
- No backend, no accounts, no personal data collected. The only network calls go to
  Pollinations. The `pk_` publishable key in `index.html` (`APP_KEY`) is an app
  identifier, safe to ship; there is **no secret key** in the code.

## Run it yourself

Any static host works — it is a single `index.html` with zero dependencies:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/?demo=1
```

To enable live judging on your own deployment, create a publishable key at
https://enter.pollinations.ai (App URL = your page, BYOP on) and replace
`APP_KEY = "pk_REPLACE_ME"` in `index.html`.

Built for the Pollinations community quest
[#23939 A game the AI judges](https://github.com/pollinations/pollinations/issues/23939).
