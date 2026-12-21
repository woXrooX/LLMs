# LLMs

My helper files for work with LLMs and agents.

| File | How to use it | When the model reads it |
|---|---|---|
| [my_style.md](my_style.md) | Paste it into the app settings. In Claude: Settings › Your Claude. | In every chat |
| [helpers.md](helpers.md) | Copy a prompt from it when you need one. | Only when you paste a prompt |
| [Skills/](Skills/) | Zip each skill folder and upload it. In Claude: the Plugins page › Add › Upload plugin. | Only when a request matches the skill |

## Where a new rule goes

- A rule for every chat goes in `my_style.md`. Keep this file short, because the model reads all of it every time.
- A long procedure for one type of task goes in a skill.
- A prompt that you use only sometimes goes in `helpers.md`.

## Skills

- [ste-writing](Skills/ste-writing/SKILL.md): write explanations and documentation in ASD-STE100 Simplified Technical English.
- [counter-positioning-strategist](Skills/counter-positioning-strategist/SKILL.md): find a counter-positioning strategy for a business.

Each skill is a folder with a `SKILL.md` file. The folder name must be the same as the `name` field in `SKILL.md`.

To upload a skill to Claude, make a ZIP of the skill folder itself, not of the files in it. For example, run this command in the `Skills` folder:

```sh
zip -r ste-writing.zip ste-writing/
```

## Coding agents

- Coding agents such as Claude Code, Codex and Gemini CLI read the same skill format. For Claude Code, copy the skill folder into `~/.claude/skills/`.
- Do not give `my_style.md` to a coding agent as it is. Its rule "Do NOT write code unless I explicitly ask" is for chat only. Give the agent only the code-style sections, in its global instructions file (`CLAUDE.md` or `AGENTS.md`).
