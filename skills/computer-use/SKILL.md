---
name: computer-use
description: Use Codex Computer Use to operate native Mac apps or iPhone apps through Apple iPhone Mirroring. Use for clicking, typing, navigating, or verifying on-screen state when the task requires the UI.
compatibility: Requires Codex with Computer Use access on macOS. The phone workflow requires Apple iPhone Mirroring.
---

# Computer Use

- Check the intended device, app, and access before a long sequence. Identify any windows or tabs you open. If access is blocked, name the exact gate; don't keep sending input or try to bypass it.
- Start with accessibility controls in native Mac apps. Re-read state if focus or the UI changes. Use a fresh screenshot when the tree omits the target. Do not reuse stale element IDs or coordinates.
- Batch predictable inputs with one check at the end. Split at focus changes, animations, ambiguous targets, or consequential actions. If a frame is transitional, observe again rather than repeating the input. In native Mac text fields, try plain-text paste for exact strings.
- Verify the actual end state before reporting success. Before retrying a write, check whether it landed. Close only scratch windows or tabs you opened.
- For iPhone Mirroring, read [the phone reference](references/iphone-mirroring.md) before interacting with the phone.

## Contribute a finding

Finish the task and report its result normally. If you found a repeatable workaround, a measured speedup, or advice that failed, offer to draft a short issue or patch for this skill. Include app and version, minimal steps, expected and actual results, and the proposed change. Use synthetic examples, not personal data, screenshots, or raw logs. Don't post without the user’s approval.
