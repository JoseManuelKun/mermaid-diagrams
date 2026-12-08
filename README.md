# Mermaid Diagrams Agent Skill

An open community skill for creating, editing, explaining, and troubleshooting Mermaid diagrams from requirements and existing source. It aims to work with **OpenAI Codex**, **Claude Code**, and **Google Antigravity** using the shared Agent Skills `SKILL.md` format.

## Install

Copy the folder `skills/mermaid-diagrams` from this repository into the destination agent's skill directory:

| Agent | Project-level folder | User-level folder |
| --- | --- | --- |
| Codex | `.agents/skills/mermaid-diagrams/` | `~/.codex/skills/mermaid-diagrams/` |
| Claude Code | `.claude/skills/mermaid-diagrams/` | `~/.claude/skills/mermaid-diagrams/` |
| Antigravity | `.agents/skills/mermaid-diagrams/` | `~/.gemini/config/skills/mermaid-diagrams/` |

Keep `SKILL.md` and its `references/` directory together. For project use, commit the copied folder to that project's repository if appropriate. Restart or reload the agent's skills if its interface does not discover the new skill automatically.

## Contents

- [`skills/mermaid-diagrams/SKILL.md`](skills/mermaid-diagrams/SKILL.md): shared entrypoint and workflow.
- [Diagram selection](skills/mermaid-diagrams/references/diagram-selection.md): chart chooser and official catalog, including documented beta labels.
- [Common patterns](skills/mermaid-diagrams/references/common-patterns.md): original examples for frequent diagram types.
- [Specialized diagrams](skills/mermaid-diagrams/references/specialized-diagrams.md): guidance for architecture, requirements, data, and newer types.
- [Accessibility, configuration, and security](skills/mermaid-diagrams/references/accessibility-configuration-security.md).
- [Validation and troubleshooting](skills/mermaid-diagrams/references/validation-troubleshooting.md).
- [Official sources and license policy](skills/mermaid-diagrams/references/official-sources.md).

## Scope and licensing

The original materials in this repository are distributed under the MIT License; see [LICENSE](LICENSE). The examples are original and the guides link to Mermaid's official documentation instead of reproducing it. Mermaid is a separate project and does not endorse this skill. Keep upstream copyright and license notices with any Mermaid software or substantial third-party material that is redistributed.

## Contribute

Open an [Issue](https://github.com/JoseManuelKun/mermaid-diagrams/issues) for suggestions and corrections, or submit a Pull Request. See [CONTRIBUTING.md](CONTRIBUTING.md). For Mermaid syntax changes, cite the relevant official page and identify version assumptions.

## Official references

- [Mermaid syntax reference](https://mermaid.js.org/intro/syntax-reference.html)
- [Mermaid source license](https://github.com/mermaid-js/mermaid/blob/develop/LICENSE)
- [Agent Skills specification](https://agentskills.io/specification)
