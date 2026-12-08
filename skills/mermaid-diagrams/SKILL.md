---
name: mermaid-diagrams
description: Creates, edits, explains, and troubleshoots Mermaid diagrams from requirements or existing source. Use when a request involves Mermaid syntax, choosing a diagram type, documenting software or processes, or fixing a Mermaid rendering error.
license: MIT
compatibility: Compatible with Agent Skills implementations in Codex, Claude Code, and Google Antigravity. No runtime dependency is required; use the host's available rendering tools when validation is needed.
metadata:
  author: JoseManuelKun
  version: "1.0.0"
---

# Mermaid Diagrams

Create diagrams that represent the user's information faithfully and render in the target environment. Mermaid syntax and renderer support evolve; consult the linked official documentation for version-sensitive or unfamiliar features.

## Workflow

1. Identify the audience, purpose, facts, relationships, sequence, direction, and output destination. Preserve the user's terminology and do not invent missing facts.
2. Select the smallest diagram type that expresses the information. Use [references/diagram-selection.md](references/diagram-selection.md); if the requested type is experimental, flag that and check the target renderer's version.
3. Read only the relevant syntax guide in the catalog and, for common patterns, [references/common-patterns.md](references/common-patterns.md). Consult [references/specialized-diagrams.md](references/specialized-diagrams.md) for newer or less common diagram families.
4. Write a complete Mermaid definition with its diagram declaration. Use stable, distinct IDs and concise labels. Use quoted labels for punctuation, spaces, or Unicode when required by that diagram's grammar.
5. Add an accessible title and concise description for diagrams intended for documentation or a broad audience. See [references/accessibility-configuration-security.md](references/accessibility-configuration-security.md).
6. Check syntax against the official guide and target Mermaid version. If a Mermaid renderer or CLI is available, render the diagram; otherwise state that syntax was reviewed but not rendered. See [references/validation-troubleshooting.md](references/validation-troubleshooting.md).
7. Return the diagram in a `mermaid` fenced code block. Briefly state the chosen type and any meaningful assumptions, compatibility limits, or verification status.

## Editing existing diagrams

- Preserve the existing diagram type, IDs, and conventions unless the request calls for changing them.
- Make the narrowest change that achieves the requested result and retain unrelated content.
- When fixing a parse error, identify the faulty construct and use the exact grammar documented for that diagram type; do not guess at unsupported syntax.

## Source and license

The Mermaid syntax recommendations in this skill are original guidance based on the linked Mermaid documentation. Link to the official pages rather than copying substantial documentation text. Mermaid is an independent project; this skill is not endorsed by Mermaid. The original materials in this repository are distributed under the MIT License at the repository root.

## References

- [Diagram selection and full catalog](references/diagram-selection.md)
- [Common diagram patterns](references/common-patterns.md)
- [Specialized and newer diagram families](references/specialized-diagrams.md)
- [Accessibility, configuration, and security](references/accessibility-configuration-security.md)
- [Validation and troubleshooting](references/validation-troubleshooting.md)
- [Official documentation links and maintenance notes](references/official-sources.md)
