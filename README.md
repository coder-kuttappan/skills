# Skills

Free, reusable skills (instruction files) for AI assistants, by [Coder Kuttappan](https://coderkuttappan.com).

Each skill is a folder under `skills/` with a `SKILL.md` file. It follows the [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) format, so Claude can load it as a skill. Any other assistant can use it too: paste the file's contents in as instructions.

## Skills

| Skill | What it does |
|---|---|
| [renegotiate-home-loan](skills/renegotiate-home-loan/SKILL.md) | Get a lower interest rate on an existing Indian home loan: benchmark your rate, pick the right request, draft the emails, track paperwork, escalate if it stalls. |

## How to use

- **Claude (app or claude.ai):** zip the skill folder (the folder itself, named like the skill) and upload it. Follow Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- **Claude Code:** copy the skill folder into `~/.claude/skills/` (or `.claude/skills/` in a project).
- **ChatGPT or others:** open `SKILL.md`, copy everything, and paste it into custom instructions or at the start of a chat.

These skills draft and advise. They never act for you: nothing gets sent, filed or paid without your say-so. Rules and rates change, so check anything important against the official source.

## License

MIT
