# Revvel Dark Run


<!-- AUTO-PACKAGE-BADGES:START -->

<!-- AUTO-PACKAGE-BADGES:END -->
Temporary home while GitHub Actions is locked (Copilot billing ticket). Same OpenRouter + xAI keys. **No Actions, no Copilot, no Codex cloud.**

When the ticket closes, keep using this anytime GitHub-hosted jobs freeze. `revvel-twin-run` is the GitHub method; this is the off-GitHub method.

## Setup

```bash
git clone https://github.com/midnghtsapphire/revvel-dark-run.git
cd revvel-dark-run
cp .env.example .env
```

Put keys in `.env` on the machine (laptop or DigitalOcean). Not GitHub secrets.

```
OPENROUTER_API_KEY=...
XAI_API_KEY=...
```

## Run a WR

Copy `wr.example.md` into `inbox/`, edit the prompt, then:

```bash
node src/dark-run.mjs
```

Results: `out/`
Done: `inbox/done/`
Failed: `inbox/failed/`

Keep draining:

```bash
node src/dark-run.mjs --watch
```

Cron on a droplet:

```
*/15 * * * * cd /path/to/revvel-dark-run && /usr/bin/node src/dark-run.mjs >> out/dark.log 2>&1
```

One-shot:

```bash
node src/run.mjs --prompt-file wr.example.md --out out/manual.md
```

WR flags (own lines):

```
spend: cheap
uncensored: off
pair: fable-opus-grok
```

Pairs: `fable-opus-grok` · `fable-opus` · `fable-fable` · `opus-opus`

Cheap uses DeepSeek / Llama free / Hermes via OpenRouter, Grok Build if OpenRouter is dark. Premium needs `XAI_API_KEY`.

## What this repo will not do

- Start GitHub Actions
- Assign Copilot or Codex
- Read GitHub secrets
- Post issue comments

Paste `out/*.md` into a WR when GitHub is usable again.
