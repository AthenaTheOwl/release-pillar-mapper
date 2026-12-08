---
{
  "brief_impacts": [
    {
      "confidence": "medium",
      "direction": "confirms",
      "evidence_anchor": "https://ai-field-brief.vercel.app/briefs/2026-W49",
      "recommended_action": "Add a follow-up linking GitHub\u2019s December 4 price comparison. Keep its coding index separate from W49\u2019s Terminal-Bench runs.",
      "target_id": "ai-field-brief/2026-W49"
    }
  ],
  "pillar_impacts": [
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/",
      "recommended_action": "Measure cost per accepted patch and reviewer time on held-out tasks before adopting a routing mode.",
      "target_id": "eval-infrastructure"
    },
    {
      "confidence": "low",
      "direction": "unchanged",
      "evidence_anchor": "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/",
      "recommended_action": "Retain the current view. The benchmark discloses neither serving margin nor customer volume.",
      "target_id": "infra-consolidation"
    }
  ],
  "release_id": "2026-12-07-github-copilot-fusion",
  "repo_impacts": [
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/",
      "recommended_action": "Record the routing mode beside the fixed-model baseline and rerun the same cases at matched budget.",
      "target_id": "modelswap-replay"
    },
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/",
      "recommended_action": "Keep the agent configuration with the trace. Mark the underlying model unknown when the export omits it.",
      "target_id": "trace-to-eval-harness"
    }
  ]
}
---

# GitHub releases per-turn model routing in the Copilot coding agent runtime

- Release id: `2026-12-07-github-copilot-fusion`
- Vendor: GitHub
- Kind: framework
- Source: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- Ingested at: 2026-12-08T16:23:41Z

## Source claims

- https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/: GitHub announced general availability across Copilot plans on December 7. The user selects an effort level. Fusion selects models and reasoning effort at each turn.
- https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/: In the December 4 Coding Agent Index v2.1 snapshot reproduced by GitHub, Fusion Max scored 60 at $4.13 per task. Claude Code with Opus 5.5 Max scored 58 at $12.61. These are benchmark list-price estimates.

## Repo impacts

### modelswap-replay

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- Recommended action: Record the routing mode beside the fixed-model baseline and rerun the same cases at matched budget.

### trace-to-eval-harness

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- Recommended action: Keep the agent configuration with the trace. Mark the underlying model unknown when the export omits it.

## Brief impacts

### ai-field-brief/2026-W49

- Direction: `confirms`
- Confidence: `medium`
- Evidence: https://ai-field-brief.vercel.app/briefs/2026-W49
- Recommended action: Add a follow-up linking GitHub’s December 4 price comparison. Keep its coding index separate from W49’s Terminal-Bench runs.

## Pillar impacts

### eval-infrastructure

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- Recommended action: Measure cost per accepted patch and reviewer time on held-out tasks before adopting a routing mode.

### infra-consolidation

- Direction: `unchanged`
- Confidence: `low`
- Evidence: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- Recommended action: Retain the current view. The benchmark discloses neither serving margin nor customer volume.
