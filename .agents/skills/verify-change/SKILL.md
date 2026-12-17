---
name: verify-change
description: Independently test a completed change against acceptance criteria and platform-specific risks.
---

Start with the acceptance brief and pinned SHA/snapshot. Read docs/agent-team/PROJECT.md's QA lens and choose tests that could falsify the intended behavior. Verify primary behavior, meaningful negative cases, regressions and data/permission boundaries. Use rendered artifacts for UI/visual claims and real target/device evidence for claims that require it. Report each criterion as passed, failed or unverified with evidence. Findings need severity, reproduction, expected/actual and affected path. Do not label mocked/API/local evidence as device, production or packaged validation.
