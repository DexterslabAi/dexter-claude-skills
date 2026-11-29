# Best Claude Skills

![Licence: MIT](https://img.shields.io/badge/licence-MIT-green) ![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757) ![Skills: 1](https://img.shields.io/badge/skills-1-blue)

A curated, growing collection of **Claude skills and guidelines** that I use across my AI builds: agents, dashboards, websites and automation tools. Each skill is packaged so it can be installed straight into Claude Code as a plugin, or dropped into any project as a `CLAUDE.md`.

The collection starts with the **Karpathy-inspired coding guidelines**, a compact set of behavioural rules that make Claude write simpler, safer and more focused code.

## Skills in this collection

| Skill | What it does | Source |
|-------|--------------|--------|
| [`karpathy-guidelines`](skills/karpathy-guidelines/SKILL.md) | Four principles that reduce common LLM coding mistakes: wrong assumptions, overengineering, drive-by edits and vague goals | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT) |

More skills will be added over time.

## Why these guidelines

Andrej Karpathy [observed](https://x.com/karpathy/status/2015883857489522876) that coding models tend to make silent assumptions, overcomplicate code and APIs, and change code they do not fully understand as a side effect of the task. The guidelines address each of those problems directly.

### The four principles

| Principle | In one line | Addresses |
|-----------|-------------|-----------|
| **1. Think Before Coding** | Do not assume, do not hide confusion, surface trade-offs | Wrong assumptions, missing clarifications |
| **2. Simplicity First** | Minimum code that solves the problem, nothing speculative | Bloated abstractions, unrequested features |
| **3. Surgical Changes** | Touch only what you must, clean up only your own mess | Unrelated edits, accidental refactors |
| **4. Goal-Driven Execution** | Define success criteria, then loop until verified | Vague tasks, unverified results |

**How to tell they are working:** smaller diffs with only the requested changes, fewer rewrites caused by overcomplication, and clarifying questions that come before implementation rather than after mistakes.

Worked before-and-after examples for each principle are in [EXAMPLES.md](skills/karpathy-guidelines/EXAMPLES.md).

## Install

### Option A: Claude Code plugin (recommended)

Inside Claude Code, add this repository as a marketplace:

```
/plugin marketplace add DexterslabAi/best_claude_skills
```

Then install the plugin:

```
/plugin install best-claude-skills@dexterslab-skills
```

The skills become available in every project.

### Option B: `CLAUDE.md` for a single project

New project:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/DexterslabAi/best_claude_skills/main/CLAUDE.md
```

Existing project (append to your current file):

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/DexterslabAi/best_claude_skills/main/CLAUDE.md >> CLAUDE.md
```

## Repository structure

```
best_claude_skills/
├── .claude-plugin/
│   ├── marketplace.json      # Marketplace definition for /plugin marketplace add
│   └── plugin.json           # Plugin manifest listing the skills
├── skills/
│   └── karpathy-guidelines/
│       ├── SKILL.md          # The skill Claude loads
│       └── EXAMPLES.md       # Before-and-after examples
├── CLAUDE.md                 # Drop-in project guidelines
├── LICENSE
└── README.md
```

To add a skill, create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter, then list its folder in `.claude-plugin/plugin.json`.

## Credits

- **Guidelines:** derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.
- **Original skill, `CLAUDE.md` and examples:** written by [Jiayuan Zhang (forrestchang)](https://github.com/forrestchang) and contributors at [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), released under the MIT licence. The skill content here is reproduced from that project with only minor formatting changes.
- **Curation and packaging:** [DexterslabAi](https://github.com/DexterslabAi).

This repository is not affiliated with or endorsed by Andrej Karpathy or the original authors.

## Licence

MIT. See [LICENSE](LICENSE), which retains the original copyright notice.
