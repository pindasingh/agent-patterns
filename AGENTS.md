# Working in Agent Patterns

## Find a recipe

When solving or reviewing a software design, architecture, or implementation problem, start at the [pattern index](skills/software-pattern-review/references/index.md). Pick the closest problem or stack, read the matching recipe, and check that it fits the project's versions and constraints. The [review skill](skills/software-pattern-review/SKILL.md) describes how to apply the recipes to a change.

## Write a recipe

- One recipe solves one problem. If a reader could reasonably look for either half independently, split it and link to both from the relevant index. Indexes route to recipes; they do not repeat their guidance.
- Lead with the recommended solution and when it applies. Show **Avoid** and **Use** with the smallest accurate example that makes the difference clear. Finish with a quick review check and primary sources where applicable.
- Keep prose brief. Put complete walkthroughs and shared setup in examples linked from the recipe. Add length to a recipe only when versions require materially different solutions; label each version and its applicability.
- Use original examples. Verify code with the relevant stack when available, and distinguish reviewed examples from examples you compiled or ran.

## Publish only public-safe material

This repository is public. Publish only reusable patterns, original synthetic examples, and public references. Keep private notes, real project or customer data, internal code and links, local paths and configuration, licensed source files, and secrets out of commits. Use the owning private project or approved private records for context; put credentials in an approved secrets store.

Before pushing, review the full staged diff, including filenames, links, and attachments. `.gitignore` keeps common local files out of Git; it is not a security check.
