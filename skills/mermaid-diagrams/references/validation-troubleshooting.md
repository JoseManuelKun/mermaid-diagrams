# Validation and troubleshooting

## Validation checklist

1. Confirm the first declaration matches the intended diagram type, except where the documented format begins with frontmatter.
2. Check IDs, references, indentation, punctuation, quoting, delimiters, and any required terminators against that type's official guide.
3. Check unusual labels for reserved words and syntax characters. Quote or simplify labels as the diagram grammar permits.
4. Confirm the requested feature exists in the Mermaid version embedded by the destination; an up-to-date standalone Mermaid site does not prove an older host supports it.
5. Render with a local CLI, project preview, or the [Mermaid Live Editor](https://mermaid.live/) only when those tools are available and suitable for the user's content. Do not send private or sensitive diagram content to a hosted renderer without authorization.
6. Inspect the rendered result for clipped labels, ambiguous arrows, unreadable density, and accessibility.
7. State whether the result was rendered. If no renderer is available, describe it as syntax-reviewed, not render-verified.

## Common failures

| Symptom | Check |
| --- | --- |
| Parse error near a node or label | Verify type-specific quoting and bracket balance; simplify the label and consult the syntax page for that diagram. |
| Valid-looking option has no effect | Mermaid documents that unknown parameters can fail silently. Check spelling, casing, configuration scope, and version support. |
| A new diagram type is not recognized | Confirm exact declaration and host Mermaid version; newer and beta types may not be bundled. |
| A flowchart renders as a different edge or breaks around a label | Check reserved edge tokens and the documented lowercase `end` pitfall; add quotes or spaces where the grammar requires. |
| Styling/config behaves inconsistently across hosts | Check per-host integration configuration, version, supported layouts, and frontmatter policy. |
| Output is visually dense | Reduce nodes, split the diagram, orient it for the output width, shorten labels, or choose a more appropriate type. |
| Accessible title or description is missing | Confirm `accTitle`/`accDescr` placement and the host's Mermaid version/output handling. |

Mermaid docs: [syntax reference](https://mermaid.js.org/intro/syntax-reference.html), [configuration](https://mermaid.js.org/config/configuration.html), [usage](https://mermaid.js.org/config/usage.html), [CLI](https://mermaid.js.org/config/mermaidCLI.html).
