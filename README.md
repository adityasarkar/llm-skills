# LLM Skills

A collection of custom skills for [Claude Code](https://claude.ai/code).

## Skills

### /brain

A persistent project memory system for Claude Code. Set up a structured knowledge base in any project folder so that every Claude session picks up where the last one left off — no re-explaining, no lost context.

**Commands:**
- `/brain` — Set up a new project brain, or view status of an existing one
- `/brain check` — Audit the brain for stale info, gaps, and drift
- `/brain log` — Record what happened in the current session

[Full documentation](brain/README.md)

## Installation

Copy the skill folders to your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/adityasarkar/llm-skills.git

# Copy skills to Claude Code
cp -r llm-skills/brain ~/.claude/skills/
```

Or copy individual skills — each folder is self-contained.

## License

MIT
