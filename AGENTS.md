# Working in Agent Patterns

## Find a reference

Start at the [README](README.md) and choose the area, language, or technology closest to your question. If you already have a reference link, open it directly. Read only the notes relevant to the task and check the project's existing decisions, supported versions, and constraints before applying them. Use the note's check against the project's actual implementation.

## Maintain references

- Keep one canonical note per topic in `references/`. Area, language, and technology are navigation in `overviews/`; any of them can link to the same note. Use questions and symptoms to help readers choose a note. Add a narrower overview when the current one is hard to scan.
- Keep each note focused. If two parts can be looked up independently, split them into linked notes. Link to the original public sources from the notes that use them, including a section or version when it matters.
- For a pattern, lead with the recommended solution and when it applies. Show **Avoid** and **Use** with the smallest accurate example that makes the difference clear. Finish with a quick review check.
- Put complete walkthroughs and shared setup in [`examples/`](examples/index.md) and link them from the relevant notes. Add version sections only when the solution changes; label each version and its applicability.
- Use original examples. Verify code with the relevant stack when available, and distinguish reviewed examples from examples you compiled or ran.

## Publish only public-safe material

This repository is public. Publish only reusable patterns, original synthetic examples, and public references. Keep private notes, real project or customer data, internal code and links, local paths and configuration, licensed source files, and secrets out of commits. Use the owning private project or approved private records for context; put credentials in an approved secrets store.

Before pushing, review the full staged diff, including filenames, links, and attachments. `.gitignore` keeps common local files out of Git; it is not a security check.
