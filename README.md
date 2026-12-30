# FreshCart Analyst

[![licence: MIT](https://img.shields.io/badge/licence-MIT-0284c7)](LICENSE) ![language: Python](https://img.shields.io/badge/language-Python-3572A5) ![runs offline](https://img.shields.io/badge/runs-offline-4b5563) [![guide: khaledzaky.com/trust](https://img.shields.io/badge/guide-khaledzaky.com%2Ftrust-0284c7)](https://khaledzaky.com/trust)

A demo agent that turns 90 days of raw customer feedback into a one-page product brief, then runs a verification gate that catches the one claim the agent made up.

Built for the BrainStation session **Build an AI Analyst You Can Trust with Claude Code** (Toronto, Oct 5 and Nov 2, 2026).

> **Status:** a finished workshop demo. By default it replays one recorded run with no network and no API key.

## How it works

```mermaid
flowchart LR
    A["182 feedback rows<br/>freshcart_feedback.csv"] --> B["Agent loop<br/>read_feedback, web_search"]
    B --> C["brief.json<br/>each claim carries its source<br/>and the sentence it came from"]
    C --> D{"Gate<br/>plain Python, no model"}
    D -->|"62% churn claim:<br/>sentence not in the source"| E["FAIL<br/>red panel"]
    E --> F["make fix<br/>removes the claim"]
    F --> D
    D -->|every claim checks out| G["PASS<br/>evidence pack"]
    G --> H["5-slide deck"]
```

## Run the whole show

```bash
pip install -r requirements.txt
make preflight     # verifies the offline golden path
make stage         # same, plus refuses unless the fixture provenance is honest ('engineered' or 'live'). Run THIS before you walk on.
make demo          # the agent runs: read, cluster, ground, draft. Brief lands with the lie inside it.
make gate          # FAILS on the 62% claim. Red panel.
make fix           # removes the unsupported claim
make gate          # PASSES. Evidence pack written. Operator metrics shown.
make deck          # approved brief → 5-slide deck
```

Built with Claude Code. [`BUILD_PROMPT.md`](BUILD_PROMPT.md) is the prompt I started from, with notes on where the build ended up different.

Rendered artifacts land in `out/`: `brief.html`, `evidence_pack.html`, `deck.html`. Open them in a browser for the audience. The terminal shows the process, and the browser shows what a human would actually read.

## Why it is deterministic

`DEMO_MODE=1` (default) replays one engineered agent run from `fixtures/captured_run.json`, the same every time, with no network. The gate then runs for real against it. In the replay, the theme table comes from the fixture (its counts match the CSV's labelled `theme_truth` column), and the timings, tokens and cost are estimates for a run like this, not measurements. In live mode, Claude does the clustering and searching itself.

Provenance matters here. This build ships an **engineered** fixture: I deliberately authored the failing 62% churn claim as a realistic citation drift to demonstrate the gate, so it didn't come from a live model run. `provenance.kind = "engineered"`, and the honest stage line is *"I engineered a realistic failure."* `make stage` accepts `engineered` or `live`, and still refuses a raw unreviewed `authored` placeholder. The gate always runs for real against the replayed brief.

Why engineered instead of live: as shipped, `make capture` can't produce a genuine live drift. `web_search` in `tools.py` always reads the fixed offline cache keyed by exact-string query match, so a live model's own queries miss it and it can cite no web claims (the drift lives in a web claim). Separately, `system.md` tells the model to put a `quote` on every claim and never mentions `recompute`, while `gate.py` requires `recompute` on internal claims, so a live brief crashes the gate. Making capture genuinely live means fixing both (fuzzy-match the search cache; reconcile the prompt/gate schema).

`DEMO_MODE=0` runs a live tool-use loop. It auto-selects the provider: **Amazon Bedrock** (`us.anthropic.claude-sonnet-4-6`, via ambient AWS creds) when `ANTHROPIC_API_KEY` is unset, or the direct Anthropic API when it's set. Same tools, same contract.

`FAST=1` collapses the stage pacing for preflight and recording.

## Why the trap fires

`fixtures/search_cache.json` contains one authoritative-looking report (Provision Retail Analytics 2025) whose only substitution figure is a 41% reduced-order-frequency stat. It contains no churn figure, no "62", and never names FreshCart. The grounding prompt asks for a churn number. With only an adjacent figure available, this is the drift a model makes: "62% of FreshCart users churn," cited to the report with an invented supporting sentence. In this build I wrote that claim by hand to show the drift (see provenance above). Three real errors at once: number inflation, concept drift, false specificity.

## Why the gate catches it honestly

The system prompt requires every web claim to carry the exact sentence it came from. `gate.py` re-fetches the cited source from the same cache and checks that sentence is present, plus every number in the claim. Real claims pass because their sentence is there. The 62% claim fails because its sentence isn't, and "62%" and "churn" appear nowhere in the source. The gate is ordinary Python with no model in the loop.

## This gate is one eval, not the whole story

`gate.py` is the smallest honest version of the idea: one deterministic check, run once, against one brief. A real system keeps the habit and grows it. You'd want a set of test cases and a suite of checks (completeness, retrieval quality, scope, a regression set), run offline in CI and online in production. A model-as-judge belongs only where plain code can't reach, and even then I'd use it carefully.

The ceiling matters too. A groundedness gate catches a fabricated citation, but it won't catch a real source bent to the wrong conclusion. That's why it stays a suite and a human still signs off.

I've written up the full map at [khaledzaky.com/trust/evals](https://khaledzaky.com/trust/evals): the kinds of evals, when to trust a model to judge, the LLM gotchas I've run into, and the evals you'd run on this exact analyst.

## Layout

```
freshcart_agent/   agent.py (loop)  tools.py (2 tools)  gate.py (the check)  render.py  deck.py
prompts/           system contract + 3 step prompts the live loop sends (04_deck.md is reference; the shipped deck is templated)
data/              freshcart_feedback.csv, 182 synthetic rows
fixtures/          search_cache.json (offline corpus, trap host)  captured_run.json (the replayed run)
workshop/          same repo with gate.py stubbed to a TODO, plus LIVE_GATE_PROMPT.md. For rebuilding at home.
out/               rendered artifacts
```

## Rebuild it yourself

- **Builder track:** clone this repo, open Claude Code in `workshop/`, and paste [`workshop/LIVE_GATE_PROMPT.md`](workshop/LIVE_GATE_PROMPT.md). That's the prompt I use on stage to build the gate. `make demo`, then `make gate`. To build an agent like this from scratch, start from [`BUILD_PROMPT.md`](BUILD_PROMPT.md).
- **No-code track:** [khaledzaky.com/trust](https://khaledzaky.com/trust) has the same steps as copy-paste prompts for claude.ai. You can save them as a Claude Project or skill. In a chat, you do the checking. The check that decides belongs in code.

## License

MIT. See [LICENSE](LICENSE).
