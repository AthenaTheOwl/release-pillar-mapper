# release-pillar-mapper

A frontier model ships on a Tuesday. By Wednesday the news has been absorbed as
mood. This repo refuses the mood: it turns one release into nine ranked rows that
each say which thing you own it touches, which direction, and what to do about it.

## What it does

You run three coupled systems at once: a build portfolio, a brief corpus you've
already published, and an investing book with named thesis pillars. Every release
nudges some subset of all three, and the nudges arrive as ambient news that's gone
by Friday. Nothing gets written down. Nothing gets revisited when the claim turns
out wrong.

This takes one typed release event and scores it against three local registries:
which repos it strengthens, invalidates, or leaves alone; which already-published
briefs it confirms or refutes; which pillars it touches. Each row carries a
direction, a confidence, and a recommended action: add a scenario, append a
sentence, keep the hedge. Actionable rows sort above the ones that change nothing,
because the unchanged rows are the ones you want to skip. Releases below the
significance threshold in `config/significance.yaml` never get mapped; without that
gate, release-noise floods the queue and every Tuesday looks urgent.

It does not fetch the web. Release claims are treated as user-supplied evidence
with source anchors. The tool maps what you checked in, it doesn't go quote vendor
copy and pretend it's fact.

## Try it

```bash
python -m release_pillar_mapper show
```

If you compare Claude Sonnet 5.5 with 5.6 and set no effort level, you are testing two changes. The model that launched on December 21 runs at medium by default, down from high. Its price per token stayed the same. Opus 5.6 adds a replay problem: when a request sends reasoning back, a changed earlier message returns an error by default. The [newest map](releases/2026-12-21-claude-opus-sonnet-5-6.md) turns those into a setting to fix and a history to save before you score either model. [Release notes](https://platform.claude.com/docs/en/release-notes/overview) · [Sonnet guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide) · [Opus guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)

The December 15 Claude Agent SDK release changes what a reader can infer from the first result in a trace. Its Python client can opt in to wait for a later subagent result. In the maintainer's test that wait let a delayed subagent finish. A background shell command still stopped. The [SDK map](releases/2026-12-15-claude-agent-sdk-background-results.md) turns those two outcomes into separate checks for the replay tools. [SDK release](https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194) · [Maintainer’s test](https://github.com/anthropics/claude-agent-sdk-python/pull/1620)

The earlier [Copilot Fusion map](releases/2026-12-07-github-copilot-fusion.md) compares benchmark cost and accepted work. None of these releases gives a serving-margin observation.

To reproduce the published Markdown from the annotated decisions:

```bash
python -m release_pillar_mapper render --id 2026-12-21-claude-opus-sonnet-5-6 --report reports/2026-12-21-claude-opus-sonnet-5-6.jsonl
```

## Live demo

The same impact map as a page you can poke. Pick which axes to show
(repo / brief / pillar), watch the ranked table, the actionable-vs-unchanged
counts, and the top finding. It reads the committed `reports/*.jsonl` directly, with
no network, no secrets.

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Deploy on Streamlit Community Cloud: New app -> repo
`AthenaTheOwl/release-pillar-mapper`, branch `main`, main file
`streamlit_app.py`.

<!-- live-url: https://<your-app>.streamlit.app -->

## How it connects

The three registries it scores against aren't hypothetical. They're the other
repos in the portfolio. This is the thing that watches all of them at once:

- [thesis-pillar-tracker](https://github.com/AthenaTheOwl/thesis-pillar-tracker):
  the investing pillars this mapper reads from `config/thesis_pillars.yaml` and
  recommends trims and hedges against.
- [ai-field-brief](https://github.com/AthenaTheOwl/ai-field-brief): the published
  brief corpus a release can confirm or refute, with a correction hook per item.
- [portfolio-manifest](https://github.com/AthenaTheOwl/portfolio-manifest): the
  build portfolio whose repos get the strengthens / invalidates / unchanged verdict.

## Run it in full

Validate the bundled v0.1 artifact first:

```bash
python -m release_pillar_mapper validate
```

Then walk the canonical example release from event to rendered Markdown:

```bash
python -m release_pillar_mapper validate-event examples/_events/2026-04-01-example-frontier-agent-model.json
python -m release_pillar_mapper significance --id 2026-04-01-example-frontier-agent-model
python -m release_pillar_mapper render --id 2026-04-01-example-frontier-agent-model --output releases/2026-04-01-example-frontier-agent-model.md
```

The v0.1 artifact is `reports/2026-04-01-example-frontier-agent-model.jsonl`.

## Layout

```
release_pillar_mapper/   schema, scoring, significance, model, mapper, render, cli
config/                  repo_index, brief_corpus, thesis_pillars, significance.yaml
schemas/                 release_event, impact_map, backscore JSON schemas
examples/_events/        the canonical release event JSON
reports/                 the committed impact-map artifact (jsonl)
releases/                one rendered Markdown file per significant release
scripts/  specs/  docs/  tests/
```

## Method update

[October method update: A release claim becomes a work order through a measured gap](docs/release-evidence-tiers.md).

## License

MIT. See `LICENSE`.
