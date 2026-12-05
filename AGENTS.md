# Working in Agent Patterns

## Find a reference

Start at the [subject index](patterns/index.md) when you know the area, or the [problem index](wiki/index.md) when you have a question or symptom. A known direct link can take you straight to a reference. Read only the pages relevant to the task and check the project's existing decisions, supported versions, and constraints before applying them. Use the reference's check against the project's actual implementation.

## Maintain references

- Keep each reference in its owning subject under `patterns/`. Give each subject directory an `index.md`. Use `wiki/` to link from questions and symptoms to the same pages.
- One recipe solves one problem. If a reader could reasonably look for either half independently, split it and link to both from the relevant index. Indexes route to recipes; they do not repeat their guidance.
- Lead with the recommended solution and when it applies. Show **Avoid** and **Use** with the smallest accurate example that makes the difference clear. Finish with a quick review check and primary sources where applicable.
- Keep prose brief. Put complete walkthroughs and shared setup in [`examples/`](examples/index.md) and link them from the relevant references. Add version sections only when the solution changes; label each version and its applicability.
- Use original examples. Verify code with the relevant stack when available, and distinguish reviewed examples from examples you compiled or ran.

## Publish only public-safe material

This repository is public. Publish only reusable patterns, original synthetic examples, and public references. Keep private notes, real project or customer data, internal code and links, local paths and configuration, licensed source files, and secrets out of commits. Use the owning private project or approved private records for context; put credentials in an approved secrets store.

Before pushing, review the full staged diff, including filenames, links, and attachments. `.gitignore` keeps common local files out of Git; it is not a security check.
