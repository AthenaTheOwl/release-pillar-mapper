---
{
  "brief_impacts": [
    {
      "confidence": "medium",
      "direction": "confirms",
      "evidence_anchor": "https://github.com/AthenaTheOwl/ai-field-brief/blob/a3210a7d60f0f4e5713d4b45386d5b49432da714/briefs/2026-W50/brief.md",
      "recommended_action": "Beside the finding that lower effort cut recorded cost, note that Sonnet 5.6 now starts at medium. Measure completion on your own tasks before counting the lower bill as a gain.",
      "target_id": "ai-field-brief/2026-W50"
    }
  ],
  "pillar_impacts": [
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://platform.claude.com/docs/en/models/opus-5-6/migration-guide",
      "recommended_action": "Rehearse a rollback in the middle of a conversation. Check the first answer after the switch, because the earlier model cannot read Opus 5.6 reasoning.",
      "target_id": "eval-infrastructure"
    },
    {
      "confidence": "medium",
      "direction": "unchanged",
      "evidence_anchor": "https://platform.claude.com/docs/en/release-notes/overview",
      "recommended_action": "Keep the current reading. An unchanged token price gives no cost per accepted task, and the default effort change moves token use separately.",
      "target_id": "agent-economics"
    }
  ],
  "release_id": "2026-12-21-claude-opus-sonnet-5-6",
  "repo_impacts": [
    {
      "confidence": "high",
      "direction": "strengthens",
      "evidence_anchor": "https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide",
      "recommended_action": "Set the effort level explicitly on both sides of a Sonnet 5.5 to 5.6 comparison and store it with each run. If both rely on the default, the swap also moves effort from high to medium.",
      "target_id": "modelswap-replay"
    },
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://platform.claude.com/docs/en/models/opus-5-6/migration-guide",
      "recommended_action": "Save the instructions, tools and every message exactly as sent. Record a 400 for a changed earlier turn as a replay fault, separate from a failed answer.",
      "target_id": "trace-to-eval-harness"
    }
  ]
}
---

# Claude Opus 5.6 and Sonnet 5.6 keep their token prices and change what an agent replay must hold fixed

- Release id: `2026-12-21-claude-opus-sonnet-5-6`
- Vendor: Anthropic
- Kind: model
- Source: https://platform.claude.com/docs/en/release-notes/overview
- Ingested at: 2026-12-25T21:00:00Z

## Source claims

- https://platform.claude.com/docs/en/release-notes/overview: Both models launched December 21. Opus 5.6 costs $4 per million input tokens and $20 per million output tokens. Sonnet 5.6 costs $2 and $10.
- https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide: The Sonnet guide says the price per token matches Sonnet 5.5, thinking can no longer be disabled, and a request that sets no effort level runs at medium, down from high.
- https://platform.claude.com/docs/en/models/opus-5-6/migration-guide: The Opus guide says the price matches Opus 5.5. When a request sends a thinking block back, changed instructions, tools or earlier messages return a 400 error by default. Reasoning from Opus 5.6 does not carry over to another model, including in a rollback.

## Repo impacts

### modelswap-replay

- Direction: `strengthens`
- Confidence: `high`
- Evidence: https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide
- Recommended action: Set the effort level explicitly on both sides of a Sonnet 5.5 to 5.6 comparison and store it with each run. If both rely on the default, the swap also moves effort from high to medium.

### trace-to-eval-harness

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- Recommended action: Save the instructions, tools and every message exactly as sent. Record a 400 for a changed earlier turn as a replay fault, separate from a failed answer.

## Brief impacts

### ai-field-brief/2026-W50

- Direction: `confirms`
- Confidence: `medium`
- Evidence: https://github.com/AthenaTheOwl/ai-field-brief/blob/a3210a7d60f0f4e5713d4b45386d5b49432da714/briefs/2026-W50/brief.md
- Recommended action: Beside the finding that lower effort cut recorded cost, note that Sonnet 5.6 now starts at medium. Measure completion on your own tasks before counting the lower bill as a gain.

## Pillar impacts

### eval-infrastructure

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- Recommended action: Rehearse a rollback in the middle of a conversation. Check the first answer after the switch, because the earlier model cannot read Opus 5.6 reasoning.

### agent-economics

- Direction: `unchanged`
- Confidence: `medium`
- Evidence: https://platform.claude.com/docs/en/release-notes/overview
- Recommended action: Keep the current reading. An unchanged token price gives no cost per accepted task, and the default effort change moves token use separately.
