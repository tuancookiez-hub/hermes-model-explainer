# Model Explainer for Hermes Desktop

[![MIT license](https://img.shields.io/github/license/tuancookiez-hub/hermes-model-explainer)](LICENSE)
[![JavaScript](https://img.shields.io/github/languages/top/tuancookiez-hub/hermes-model-explainer)](https://github.com/tuancookiez-hub/hermes-model-explainer/search?l=javascript)
[![Hermes plugin](https://img.shields.io/badge/Hermes-plugin-5865F2)](https://hermesagent.com)
[![data check](https://img.shields.io/github/actions/workflow/status/tuancookiez-hub/hermes-model-explainer/data-check.yml?branch=main&label=data%20check)](https://github.com/tuancookiez-hub/hermes-model-explainer/actions/workflows/data-check.yml)
[![last commit](https://img.shields.io/github/last-commit/tuancookiez-hub/hermes-model-explainer/main)](https://github.com/tuancookiez-hub/hermes-model-explainer/commits/main)

![Model Explainer](docs/banner.png)

A **Models** page for Hermes Desktop built around your real model picker. The left
column is Hermes' own menu, so provider sections, names, `-fast` grouping, favorites
and your Edit Models shortlist are exactly what the composer shows. Choosing a row
explains that model, and **Use this model** switches your chat to it:

- **In plain terms**, first: one sentence on what the model is best and weakest at, then
  a plain level (Among the best, Strong, Fair, Weak) for coding and terminal work,
  science and data tasks, everyday agent work, and using skills and tools. Each line
  is one Hermes Index test, so the words stay tied to sourced scores. Compare says
  the same in sentences: which model is better at what, and which is cheapest.
- **Hermes Index** score and rank, with the per-suite breakdown (Hermes Bench,
  TerminalBench 4, TerminalBench Science, SkillsBench)
- **Epoch ECI**, Epoch AI's general capability score (built from over 50 benchmarks),
  shown beside the Hermes Index and never mixed into it. It covers newer models the
  Hermes Index has not run yet, such as Claude Fable 5.2, GPT 6.2 and Gemini 4
- **Cost per task** on the Hermes Index, with its place among scored models in bold
  ("the 14th cheapest of 18"); click it for every scored model cheapest first, with what
  you pay for each on your providers
- A **score-against-cost frontier chart**: every indexed model plotted and named, with the
  Pareto line joining models that score higher than everything cheaper. Switch the
  score (Hermes Index, Epoch ECI or any one suite) and the cost (cost per task, input price,
  output price, or a 3:1 blended token price) to see a different frontier, show only some makers, or turn on **Only my providers**
  to see the frontier among models you can actually use. Each
  model says whether it is on the line and, if not, which model beats it. Click
  a dot to open that model.
- **Context window, max input, max output**
- **Price** per million tokens: what you pay on the provider you picked, as Hermes
  reports it (discounts and cached-input price included), with the list price beside it;
  the list price alone when Hermes has no price for that provider
- **Abilities** (reasoning, tool calls, vision, PDF, audio, video, fast mode)
- **Your measured speed and spend**: average tokens per second and cost, taken
  from Hermes' own usage stream while you chat. Nothing is estimated.
- A **one-line explanation** for each model
- A **ranking** of every scored model beside the picker; click one to open it. Filter it
  by model, maker or provider name, group it **by maker** under collapsible headings,
  keep only models your connected providers serve (**Mine**), or sort it **By cost**,
  cheapest per task first. Below it, **Not on the Hermes Index yet** lists newer models
  by their Epoch ECI
- **Compare** up to four models side by side, with the strongest value in each row
  marked and all four highlighted on the frontier chart
- A **performance-by-reasoning-effort chart**, shown only for models whose data
  includes a sourced curve (none do yet; see [Data](#data))

Every value shows its source and date. Hover a source to read it, click it to open
the page it came from. Figures measured on your machine are dated by your last run.

The picker also gets a small `HI 63` badge on rows that have a Hermes Index
score. The badge goes through the Desktop SDK's model-menu decoration slot, so
the picker itself is untouched.

| | |
|---|---|
| ![Details](docs/screenshots/01-details.png) | ![Frontier and suites](docs/screenshots/02-frontier-and-suites.png) |
| ![Sources](docs/screenshots/03-sources.png) | ![Compare](docs/screenshots/04-compare.png) |
| ![Hover card in a chat](docs/screenshots/05-hover-card.png) | ![Pop-up in a chat](docs/screenshots/06-popup-in-chat.png) |

Screenshots show the redesigned Desktop (Hermes v0.23.6, with the Ultramarine skin)
in a test build of the real app components, with a sample provider list.

In a chat, a **graph button in the composer, next to the model pill**, shows the
chat's current model at a glance when you hover it: what you pay, Hermes Index
score, rank, cost per task, the plain-terms sentence and a meter per area, then the
usage on the provider this chat runs on, as percent used the way Claude Code shows
it (a Nous plan's allowance, or a subscription's windows such as Claude's session
and weekly limits) and the active provider's balance: the Nous balance on a Nous
chat, or the provider's own credit balance where Hermes reports one (DeepSeek,
OpenRouter), never another account's. A ring around the button fills as that
provider nears its tightest limit. Where a provider has no plan window and reports
only a balance, a small corner badge on the button shows that balance once it drops
under a warning amount you set on the Models page (amber, red under a third of it);
above the amount the button stays plain.
Click it and the same
explainer opens as a pop-up: read up on a model, compare, press **Use this model**,
and the pop-up closes with your chat switched. Or open the full page from the
sidebar (**Models**) or ⌘K → **Model Explainer: Open** /
**Explain current model**.

It follows the Desktop's look: in the redesigned interface it uses the redesign's
colours, card shapes and heading font, and in the classic interface the classic ones,
so it fits any theme or skin.

## What it touches (disclosure)

| | |
|---|---|
| Network | **One GET of [`data/models.json`](data/models.json) from `raw.githubusercontent.com`**, at most once a day (an hour after a failed try) and only when you open the page or the pop-up, plus the check button. It sends no cookies, no referrer and nothing about you or your models; GitHub sees your IP address, as with any download. Turn it off with **Check daily when this page opens**. The bundled copy keeps working offline. |
| Reads | `model.options`, through Hermes' own picker component (and directly from the composer button: when it appears, when the chat or its model changes, and at most once a minute while it is on screen and the window is visible, for its usage ring), including each provider's prices and the usage Hermes reports for it (a Nous plan's allowance, or the subscription windows of a provider such as Claude or Codex); the focused session's model, profile and usage figures (`host.state.model`, `focusedSessionId`, `focusedSessionProfile`, `focusedUsage`; the chat's model comes from that chat's `model.options` read, since `host.state.model` can lag a switch in the chat); and the route's account block via the read-only `session.account_usage` (the provider's balance line, used for the hover card and the low-balance badge, or `billing.state` on a Nous route, or on a Nous draft outside a chat), while the composer button is on screen or the hover card is open, at most once a minute per chat and model. A balance is shown, never stored or sent anywhere. |
| Writes | Your chat model, only when you press **Use this model**: it sends the same `config.set model` request as Hermes' own picker, scoped to the open chat (`--session`) so your default is left alone, and a guarded switch asks through Hermes' confirm dialog. Otherwise plugin storage only (`ctx.storage`, namespace `hermes.plugin.model-explainer.*`): your measured speed/spend per model (capped at 40 sessions × 200 models), the latest valid data file, when it was last checked, the daily-check switch, the low-balance warning amount, your compare list, and your ranking and chart filters. Stars, the Edit Models shortlist and collapsed sections are Hermes' own picker settings, so changing them here changes them in the composer too. |
| Background work | One listener on the usage stream; storage is saved at most every 5 seconds while you chat. While the page is open, Hermes' picker re-reads prices the way it does in the composer (a few times over about 10 seconds, only while they are warming). The composer button re-reads `model.options` and the route's account block at most once a minute while it is on screen and the window is visible, to keep its usage ring and low-balance badge current; Hermes answers from its cache and may refresh provider usage in the background, as it does when its own picker opens. Nothing else runs in the background. |
| Costs | None from the plugin: it makes no model calls. A model you switch to is billed by its provider as usual. |
| Credentials | None read or stored. |
| Agent side | None: no tools, hooks, middleware, slash commands or env vars. |

Measured speed is Hermes' rolling average over recent calls, so the first
two calls after a model switch are not counted. It reflects whichever provider
you used for that model.

## Data

All model facts live in [`data/models.json`](data/models.json), which is plain
data checked against [`data/schema.json`](data/schema.json). Each value has the
form `{ "v": <value>, "src": "<source id>" }`, and each source records a URL,
retrieval date, license note and caveats.

Current sources:

- **Hermes Index** ([hermesagent.com/bench](https://hermesagent.com/bench)):
  score, per-suite scores and cost per task. Every run is at high reasoning
  effort, so the index has no reasoning-level breakdown. The page has no
  snapshot date, so the retrieval date is used.
- **Epoch AI** ([epoch.ai/benchmarks/eci](https://epoch.ai/benchmarks/eci), CC BY 4.0):
  the Epoch Capabilities Index and its 90% range, from Epoch AI's published
  benchmark data. Epoch AI, ‘Capabilities & benchmarking’, epoch.ai. A general
  capability score on its own scale, not a Hermes test, with no cost per task.
- **models.dev** ([models.dev](https://models.dev), MIT): context, input and
  output limits, price, abilities. Prices are for the named host; others differ.
- **Maintainer**: the one-line explanations, written from the values above.

Not used: Artificial Analysis (its terms forbid republishing) and OpenRouter
(its terms forbid scraping, and it lists resale prices).

**Models not on the Hermes Index** but listed on models.dev by their maker (GPT 6.3 Astra, GPT 6.2, Claude Fable 5.2,
DeepSeek V4.1 Flash 1214, Gemini 4, GLM 5.4, Qwen4, MiniMax M4 and others; 37 models
as of 2026-12-15, beside the 18 scored ones) show their
limits, price and abilities with no Hermes Index score, plain-terms rating or cost per
task. Most have an Epoch ECI, which puts them on the chart when you pick that score. **Models with no data at all** are listed like any other, with whatever
Hermes itself reports, plus a button to suggest them.

The picker column is Hermes' own model menu, so its provider sections collapse and its
search matches provider names, as in the composer.

### Reporting a correction

Use **Report a correction** on any model, or open a
[correction report](../../issues/new?template=correction.yml). Include a
public source link. Accepted corrections change `data/models.json` only, and
reach users the next time their daily check runs.

### Updating the data (maintainers)

```bash
# edit data/models.json, then:
node scripts/embed-data.mjs          # validates and embeds the data and validator into desktop/plugin.js
node scripts/embed-data.mjs --check  # what CI runs
```

Pushing `data/models.json` to `main` publishes it: installed copies pick it up
without a new plugin version. Re-embedding keeps the offline copy current for the
next release.

The downloaded file is data, never code. It is parsed with `JSON.parse`, checked
against the rules in [`scripts/validate-data.mjs`](scripts/validate-data.mjs) (the
same rules CI runs), and shown as plain text. A file that is invalid, too large or
older than the one in use is ignored and the last good copy stays. Source links must
be `https://`. The plugin never fetches or replaces its own code. The worst a bad
data commit can do is show wrong numbers or link to the wrong page, so review data
changes like any other.

## Install

```bash
hermes plugins install model-explainer
```

That name works once the catalog entry is merged. Until then, install from the repository:

```bash
hermes plugins install tuancookiez-hub/hermes-model-explainer
```

Then enable **Model Explainer** in Desktop → Capabilities → Plugins.

Requires Hermes ≥ 0.23.0.

## License

MIT. Data from models.dev is MIT (sst/models.dev). Hermes Index figures are
quoted with attribution to Nous Research. Epoch Capabilities Index figures are CC BY 4.0,
Epoch AI, ‘Capabilities & benchmarking’, published online at epoch.ai.

## Support

<a href="https://ko-fi.com/tuandev"><img src="https://raw.githubusercontent.com/tuancookiez-hub/.github/main/assets/kofi.png" width="640" alt="Buy me a coffee: scan the code or click to open ko-fi.com/tuandev"></a>
