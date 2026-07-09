# Agent Skills

A collection of [Agent Skills](https://skills.sh/) — reusable instructions that teach AI coding agents specialized workflows. Each skill lives in its own folder under `skills/` with a `SKILL.md` file.

## Skills

| Skill | Description |
|-------|-------------|
| [shit-mountain-navigator](skills/shit-mountain-navigator/SKILL.md) | Builds or defends against deliberately unmaintainable "shit mountain" code. Offense mode maximizes job-security programming through obscurity; defense mode detects those same patterns as code smells and refactors them into readable, modern code. |
| [llm-wiki](skills/llm-wiki/SKILL.md) | Karpathy's LLM Wiki: build and maintain a persistent, compounding knowledge base of interlinked markdown files. Ingest sources, query the wiki, and lint for health. |
| [commit](skills/commit/SKILL.md) | Create well-formatted git commits following conventional commit standards. Analyzes staged changes, generates a conventional commit message, and never adds Co-authored-by trailers. |

## Installation

Install all skills from this repo:

```bash
npx skills add siuma0x/agent-skills
```

Install a specific skill:

```bash
npx skills add siuma0x/agent-skills --skill shit-mountain-navigator
```

```bash
npx skills add siuma0x/agent-skills --skill llm-wiki
```

```bash
npx skills add siuma0x/agent-skills --skill commit
```

Add `-g` to install globally (available across all your projects).

## Repo structure

```
agent-skills/
├── README.md
├── LICENSE
└── skills/
    ├── shit-mountain-navigator/
    │   └── SKILL.md
    ├── llm-wiki/
    │   └── SKILL.md
    └── commit/
        └── SKILL.md
```

## License

[MIT](LICENSE)
