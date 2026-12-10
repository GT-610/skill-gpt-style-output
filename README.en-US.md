[中文](README.md)

# gpt-style-output

A skill for Chinese-language DeepSeek responses. Lead with a conclusion or recommendation, then explain the evidence, what to do first, and any conditions that affect the decision.

## Install

Clone the repository so the directory matches the skill name:

```bash
git clone https://github.com/GT-610/skill-gpt-style-output.git gpt-style-output
```

Run the command for your host from the directory containing `gpt-style-output`.

| Host | Command |
|---|---|
| DeepSeek Harness | `mkdir -p ~/.dsh/skills && cp -R gpt-style-output ~/.dsh/skills/` |
| Codex | `mkdir -p ~/.codex/skills && cp -R gpt-style-output ~/.codex/skills/` |
| Claude Code | `mkdir -p ~/.claude/skills && cp -R gpt-style-output ~/.claude/skills/` |

## Usage

Name the skill in your request, for example, “Use `gpt-style-output` to explain why the API's P99 latency increased.” Once loaded, the skill follows the user's requested tone, genre, and output format.

[SKILL.md](SKILL.md) contains the full instructions and one fictional release update. See [rewrite examples](references/patterns.md) for prioritization and acceptance criteria, form filling, tail latency, staged rollout, corrections, and delivery. See [design references](references/evidence.md) for the research scope and sources.

## License

[CC BY-SA 4.0](LICENSE)
