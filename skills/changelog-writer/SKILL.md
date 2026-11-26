---
name: changelog-writer
description: Writes a user-facing changelog entry from recent git commits. Use when the user asks for release notes, a changelog, or "what changed" since the last tag.
---

# Changelog Writer

## Steps

1. Run `git log` from the last tag to HEAD and read the commit messages.
2. Group changes under Added, Changed and Fixed.
3. Write each item as one plain sentence a customer would understand.
4. Skip refactors and dependency bumps unless they change behavior.

## Output

Return Markdown with a version heading and the three groups. Do not invent changes that are not in the commits.
