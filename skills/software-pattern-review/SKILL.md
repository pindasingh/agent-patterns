---
name: software-pattern-review
description: Find and apply implementation-ready software design, architecture, and stack-specific patterns. Use when designing, implementing, or reviewing software, including your own changes. Start with the pattern index and choose by problem and by the project's supported versions.
---

# Software pattern review

Start at the [pattern index](references/index.md). Find the problem or stack, then read only the matching recipes. Each recipe solves one problem: what to avoid, what to use instead, and what to verify. Use it during design and again on the finished change.

## Establish the context

1. Identify the problem, its entry point and callers, and the behavior that must hold. Check local conventions and design decisions before adopting a pattern.
2. Confirm the relevant language, runtime, framework, package, and transport versions. Use the affected project's manifests, dependency resolution, CI, and deployment targets. A local runtime or SDK alone does not define supported versions.
3. Use the closest reference as a starting point. Adapt the code to the project, preserving the pattern's dependencies, lifetimes, or delivery semantics. If there is no matching page, say so when relevant and use primary sources for any version-sensitive recommendation. Keep the library focused: add a new pattern page only when the user asks for that topic.
4. When updating the library, keep one independently retrievable problem per recipe. Add version sections only when the solution changes. Link to complete examples and other recipes instead of repeating their content.

## Apply the patterns

- Trace the example's intent through the project's actual code or design. Check that the references point in the right direction, that runtime lifetimes match, or that the intended endpoint receives the message, depending on the pattern. Use existing targeted checks where available and distinguish what ran from what was inspected.
- Treat a code smell as a reason to investigate. Identify the behavior, dependency, or call sequence that makes the code hard to change. Choose the smallest refactoring that removes the problem and verify that callers still get the intended behavior.
- In implementation work, fix clear in-scope issues and recheck the affected path. For review-only requests, report findings without editing unless asked.

## Report

Lead with actionable findings in impact order. For each, give the location (`path:line` or design section), the scenario and consequence, and the smallest compatible correction. Cite version evidence and a primary source when a finding depends on version-specific behavior. Separate unresolved assumptions from confirmed defects. If there are no material findings, say so when review is requested, and name any material verification gaps. For implementation handoff, fold the result into the usual summary and checks.
