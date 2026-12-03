# The LYFE fork of LibreChat

This fork is the expanded view of the Familiar's chat head: LibreChat's working conversation
machinery, serving LYFE's own Familiar. The canon is `docs/engine/26` in the TriModus-Lyfe
repository. Upstream's licence and notices are kept as they are.

`lyfe/base` is the pinned upstream release (v0.8.9). `lyfe/main` is that release plus what is in
this folder. Nothing in upstream's own code has been changed yet.

## What is in this folder

| File | What |
|---|---|
| `librechat.ptonomy.yaml` | The LibreChat config: one endpoint, Ptonomy, and everything else off |
| `env.ptonomy.example` | The `.env` lines that go with it. No secrets |

## The rules it holds (doc 26 §12)

- **One Familiar.** The only endpoint is Ptonomy (Ptonomy Beru Meruem). There is no model picker
  and there are no provider keys in this fork: models sit behind the harness (L12).
- **The harness is the one record.** LibreChat's memory, agents, prompts, presets, uploads, code
  running, web search and titles are off. Its database is a cache of the conversation, never the
  truth (L5).
- **One transcript.** Each turn carries the conversation id to the harness as its thread (L3).
- **No citizen accounts here** until sign-in goes through LYFE identity (L7).

## How a turn travels

    this fork  ──bearer secret──▶  signing proxy  ──device signature──▶  harness  ──▶  model
    (LibreChat)                    (ai_harness.fork_proxy)               (/v1/chat/completions)

The harness answers only requests signed by a device its owner holds, and LibreChat cannot sign.
The proxy checks the fork's secret, signs, and serves two paths only. It lives in TriModus-Lyfe at
`services/ai-harness/src/ai_harness/fork_proxy.py`; its docstring says how to set it up.

## Running it on one machine

1. `cp .env.example .env`, then set the lines in `lyfe/env.ptonomy.example`.
2. A MongoDB for LibreChat's cache, at the `MONGO_URI` in `.env`.
3. `npm ci`, `npm run frontend`, `npm run backend`.
4. In TriModus-Lyfe's `services/ai-harness`: the harness, and the proxy with `FORK_PROXY_SECRET`
   set to this fork's `PTONOMY_HARNESS_KEY`. The proxy's device key must be named in the harness's
   `HARNESS_OWNER_DEVICES` first.
