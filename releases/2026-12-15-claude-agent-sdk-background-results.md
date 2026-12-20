---
{
  "brief_impacts": [
    {
      "confidence": "high",
      "direction": "confirms",
      "evidence_anchor": "https://github.com/AthenaTheOwl/ai-field-brief/blob/d809bf4490f8c3dd1cbc4efce0fffc8f2d0d86da/briefs/2026-W51/brief.md#framework-runtime-scout",
      "recommended_action": "Use the release-tagged scripted tests to check the client event boundary. Keep live workload and shell-command outcomes separate from that test count.",
      "target_id": "ai-field-brief/2026-W51"
    }
  ],
  "pillar_impacts": [
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://github.com/anthropics/claude-agent-sdk-python/pull/1620",
      "recommended_action": "Add one delayed-child fixture to a runtime acceptance suite and retain the event that proves completion.",
      "target_id": "eval-infrastructure"
    },
    {
      "confidence": "low",
      "direction": "unchanged",
      "evidence_anchor": "https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194",
      "recommended_action": "Retain the previous reading until a disclosure supplies serving cost, volume or margin.",
      "target_id": "infra-consolidation"
    }
  ],
  "release_id": "2026-12-15-claude-agent-sdk-background-results",
  "repo_impacts": [
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://github.com/anthropics/claude-agent-sdk-python/pull/1620",
      "recommended_action": "Capture the parent result and the later child result as separate events. For a required child, check that its recorded result arrives before the client closes.",
      "target_id": "trace-to-eval-harness"
    },
    {
      "confidence": "medium",
      "direction": "strengthens",
      "evidence_anchor": "https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194",
      "recommended_action": "Keep the SDK version and wait setting fixed when comparing agents that delegate work. Put shell-command completion in a separate test.",
      "target_id": "modelswap-replay"
    }
  ]
}
---

# Claude Agent SDK Python makes waiting for background agent results an opt-in agent runtime setting

- Release id: `2026-12-15-claude-agent-sdk-background-results`
- Vendor: Anthropic
- Kind: framework
- Source: https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194
- Ingested at: 2026-12-20T18:17:43Z

## Source claims

- https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194: Version 0.2.194 shipped December 15. With wait_for_background_agents enabled, receive_response() can yield a later subagent result after the first result message.
- https://github.com/anthropics/claude-agent-sdk-python/pull/1620: The Python client defaults the wait option to false. In the maintainer’s controlled CLI test a delayed background subagent finished with the option on, but a background shell command was stopped in both settings.

## Repo impacts

### trace-to-eval-harness

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://github.com/anthropics/claude-agent-sdk-python/pull/1620
- Recommended action: Capture the parent result and the later child result as separate events. For a required child, check that its recorded result arrives before the client closes.

### modelswap-replay

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194
- Recommended action: Keep the SDK version and wait setting fixed when comparing agents that delegate work. Put shell-command completion in a separate test.

## Brief impacts

### ai-field-brief/2026-W51

- Direction: `confirms`
- Confidence: `high`
- Evidence: https://github.com/AthenaTheOwl/ai-field-brief/blob/d809bf4490f8c3dd1cbc4efce0fffc8f2d0d86da/briefs/2026-W51/brief.md#framework-runtime-scout
- Recommended action: Use the release-tagged scripted tests to check the client event boundary. Keep live workload and shell-command outcomes separate from that test count.

## Pillar impacts

### eval-infrastructure

- Direction: `strengthens`
- Confidence: `medium`
- Evidence: https://github.com/anthropics/claude-agent-sdk-python/pull/1620
- Recommended action: Add one delayed-child fixture to a runtime acceptance suite and retain the event that proves completion.

### infra-consolidation

- Direction: `unchanged`
- Confidence: `low`
- Evidence: https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194
- Recommended action: Retain the previous reading until a disclosure supplies serving cost, volume or margin.
