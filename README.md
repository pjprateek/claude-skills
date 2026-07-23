# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills.

## Skills

### [`4r-workflow-designer`](./4r-workflow-designer)

Turn a business problem or bottleneck into an AI/automation solution design using the 4R framework — **Record, Reason, Route, Review** — plus an honest impact-vs-complexity verdict on whether it's worth building, ending in a step-by-step execution brief (and, if useful, a separate implementation-ready spec).

Use it when someone describes a manual process, a repetitive task, or asks "can AI help with...".

### [`project-initializer`](./project-initializer)

Bootstrap a new coding project: interviews you about the project and its tech stack, then generates a `CLAUDE.md` (operational guide for Claude Code) and a `project.md` (detailed spec — goals, scope, stack decisions, open questions).

## Installing a skill

Claude Code loads skills from `~/.claude/skills/<skill-name>/`. To install one from this repo:

```bash
git clone https://github.com/<your-username>/claude-skills.git
cp -R claude-skills/4r-workflow-designer ~/.claude/skills/
cp -R claude-skills/project-initializer ~/.claude/skills/
```

Each skill is a self-contained folder (`SKILL.md` + optional `references/`) — copy in only the ones you want.

## Structure

Each skill folder follows the same layout:

```
<skill-name>/
  SKILL.md          # the skill definition (frontmatter + instructions)
  references/       # supporting templates the skill loads as needed
```

## License

MIT — use, copy, modify freely.
