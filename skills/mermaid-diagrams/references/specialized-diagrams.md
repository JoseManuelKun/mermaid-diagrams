# Specialized diagram families

Use these when the information has a more specific structure than a general process or relationship chart. The official guide for each type is authoritative for grammar and version requirements. Treat a feature marked beta as experimental and confirm the target host can render it.

## Architecture and system context

- [Architecture diagram](https://mermaid.js.org/syntax/architecture.html): architecture components and relationships. The documentation index currently marks it beta.
- [C4](https://mermaid.js.org/syntax/c4.html): system context and container/component views. Match the abstraction level to the audience; avoid mixing levels in one view.
- [Block diagram](https://mermaid.js.org/syntax/block.html): blocks arranged to explain structure. Prefer it when explicit block topology is more important than UML semantics.
- [Grid layout](https://mermaid.js.org/syntax/grid-layout.html): use when row and column placement is central rather than incidental to an auto-laid-out graph.
- [Swimlanes](https://mermaid.js.org/syntax/swimlanes.html): use to separate responsibility or process lanes; check current maturity and host support.

## Requirements and behavior models

- [Requirement diagram](https://mermaid.js.org/syntax/requirementDiagram.html): requirements and trace relationships; preserve identifiers and relationship types from the source.
- [Use case diagram](https://mermaid.js.org/syntax/usecase.html): actors and use cases; the documentation index currently labels it beta.
- [GitGraph](https://mermaid.js.org/syntax/gitgraph.html): commits, branches, merges, and tags; use actual branch history or describe a clearly labeled conceptual model.
- [Event modeling](https://mermaid.js.org/syntax/eventmodeling.html): components and event flows in event modeling; preserve the distinction among commands, events, and views when supplied.
- [Agentflow](https://mermaid.js.org/syntax/agentflow.html): agent steps, tools, decisions, and loops; use only when the intended subject is agent execution.
- [ZenUML](https://mermaid.js.org/syntax/zenuml.html): textual sequence-style diagrams with ZenUML syntax; use when explicitly requested or when the target understands that syntax.

## Data, prioritization, and strategy

- [Sankey](https://mermaid.js.org/syntax/sankey.html): weighted flows. Every flow value must come from supplied data.
- [Treemap](https://mermaid.js.org/syntax/treemap.html): nested categories whose relative values are meaningful.
- [Radar](https://mermaid.js.org/syntax/radar.html): compare a small number of entities across shared dimensions. The official guide marks it beta; check minimum version and use comparable scales.
- [Quadrant](https://mermaid.js.org/syntax/quadrantChart.html): items positioned by two dimensions. State axis directions and labels clearly.
- [Venn](https://mermaid.js.org/syntax/venn.html): set overlap; the documentation index marks it beta. Avoid implying precise counts unless provided.
- [Wardley map](https://mermaid.js.org/syntax/wardley.html): value chain versus evolution. Preserve user-provided positioning and assumptions; the documentation index marks it beta.
- [Cynefin](https://mermaid.js.org/syntax/cynefin.html): map situations into the Cynefin framework; the documentation index marks it beta. Do not infer a domain assignment where the user has not supplied one.
- [Ishikawa](https://mermaid.js.org/syntax/ishikawa.html): cause-and-effect branches. Label causes as hypotheses unless validated by the source.

## Technical structure and hierarchy

- [Packet](https://mermaid.js.org/syntax/packet.html): bit fields and packet layouts. Validate offsets and field widths against the provided specification.
- [TreeView](https://mermaid.js.org/syntax/treeView.html): compact hierarchical data view; the documentation index marks it beta.
- [Mindmap](https://mermaid.js.org/syntax/mindmap.html): free-form nested concepts. For strict tree data, consider TreeView instead.
- [ER diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html): entities and cardinality.
- [Class diagram](https://mermaid.js.org/syntax/classDiagram.html): types and typed relationships.
- [State diagram](https://mermaid.js.org/syntax/stateDiagram.html): lifecycle states and transitions.

## Experience and schedule

- [User journey](https://mermaid.js.org/syntax/userJourney.html): ordered steps, actors, and qualitative scores; do not synthesize sentiment scores.
- [Timeline](https://mermaid.js.org/syntax/timeline.html): dated milestones or events.
- [Gantt](https://mermaid.js.org/syntax/gantt.html): tasks with durations, dates, and dependencies.
- [Kanban](https://mermaid.js.org/syntax/kanban.html): tasks grouped by status or column.
