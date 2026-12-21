# Skills

Free, reusable skills (instruction files) for AI assistants, by [Coder Kuttappan](https://coderkuttappan.com).

Each skill is a folder under `skills/` with a `SKILL.md` file. It follows the [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) format, so Claude can load it as a skill. Any other assistant can use it too: paste the file's contents in as instructions.

## Skills

| Skill | What it does |
|---|---|
| [renegotiate-home-loan](skills/renegotiate-home-loan/SKILL.md) | Get a lower interest rate on an existing Indian home loan: escalate to the nodal officer, keep every piece of evidence in one thread, and follow through on the paperwork. [**Download for Claude (.zip)**](https://github.com/coder-kuttappan/skills/releases/latest/download/renegotiate-home-loan.zip) |
| [before-i-buy](skills/before-i-buy/SKILL.md) | A skeptical second opinion before you buy something: it forms its own view before hearing your case, flags the biases at play (hyperfocus, research as justification, lifestyle fantasy), then gives a verdict from "buy it" to "hard no". [**Download for Claude (.zip)**](https://github.com/coder-kuttappan/skills/releases/latest/download/before-i-buy.zip) |

## How to use

- **Claude (app or claude.ai):** download the skill's zip from the table above (or from [Releases](https://github.com/coder-kuttappan/skills/releases)) and upload it as it is. Don't unzip it, and don't use GitHub's green "Download ZIP" button, because that zips the whole repo in a layout Claude won't accept. Follow Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
- **Claude Code:** copy the skill folder into `~/.claude/skills/` (or `.claude/skills/` in a project).
- **ChatGPT or others:** open `SKILL.md`, copy everything, and paste it into custom instructions or at the start of a chat.

These skills draft and advise. They never act for you: nothing gets sent, filed or paid without your say-so. Rules and rates change, so check anything important against the official source.

## License

MIT
