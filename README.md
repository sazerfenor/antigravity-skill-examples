# Antigravity skill examples

Short `SKILL.md` examples for Google Antigravity and other AI coding agents that read agent skills.
Maintained by [Antigravity Skills](https://antigravityskills.com/), an independent directory. Not affiliated with, endorsed by, or sponsored by Google, Anthropic or any other AI platform.

These examples come from the site's free guides. They have not been test-run in Antigravity; read them before you use them.

## Examples

| Skill | What it asks the agent to do | Guide |
|---|---|---|
| [changelog-writer](skills/changelog-writer/SKILL.md) | Turn recent git commits into a user-facing changelog entry | [How SKILL.md works](https://antigravityskills.com/docs/skill-md) |
| [python-tutor](skills/python-tutor/SKILL.md) | Teach Python one step at a time | [Python tutorial guide](https://antigravityskills.com/docs/python-programming-tutorial) |

## Install

A skill is a folder with a `SKILL.md` file. Copy the folder into your agent's skills directory and start a new conversation.

- Google Antigravity and Codex, per project: `.agents/skills/`
- Claude Code, per project: `.claude/skills/`

```bash
mkdir -p .agents/skills
cp -R skills/changelog-writer .agents/skills/
```

You should end up with `.agents/skills/changelog-writer/SKILL.md`. Global paths and older Antigravity paths are in the [install guide](https://antigravityskills.com/docs/install-skills).

## A common YAML mistake

An unquoted colon inside `description` fails with `mapping values are not allowed in this context`.

```yaml
# Broken
description: Generates notes: formats changelog entries
# Fixed
description: "Generates notes: formats changelog entries."
```

More cases: [Antigravity skills not working](https://antigravityskills.com/docs/antigravity-skills-not-working).

## More

- [Browse skills](https://antigravityskills.com/skills)
- [Best Antigravity skills](https://antigravityskills.com/best-antigravity-skills)
- [What are Antigravity skills?](https://antigravityskills.com/docs/what-is-antigravity-skills)

## License

MIT, covering the files in this repository only.
