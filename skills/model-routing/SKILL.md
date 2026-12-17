---
name: model-routing
description: Use before spawning a subagent or when explicitly asked to choose a model or effort level.
---

# Model routing

Keep small lookups, dependent steps and final synthesis in the main thread. Filter verbose output locally first. Delegate only if the benefit outweighs briefing, extra context and review.

## Choose by risk and verification
Use available equivalents and respect model caps. Handle work above the cap directly.

- T1 (Haiku) for extraction, search and log summaries with cheap checks. Exclude production logic and final deliverables.
- T2 (Sonnet, medium) for bounded, testable changes and routine analysis.
- T3 (Opus, medium) for costly mistakes, weak verification, security, legal or financial judgment.
- T4 (frontier) only when complexity or a demonstrated T3 limitation justifies it. Explain briefly.

## Execute and verify
Give each agent a goal, scope, relevant evidence, acceptance check and short return format. Parallelize independent tasks only. Serialize writes.
Verify the result against the acceptance check. Reuse valid test results. Inspect the combined diff and key sources. For high-stakes deliverables, request independent T3 review when allowed. Disclose missing review. Report delegation and escalations briefly.

## Recover
Identify the cause first. Fix missing context or checks before raising effort. Allow one targeted correction. If it fails, change approach, escalate for reasoning gaps or take over. Report access blockers. Avoid switching the main model mid-session without a clear benefit.
