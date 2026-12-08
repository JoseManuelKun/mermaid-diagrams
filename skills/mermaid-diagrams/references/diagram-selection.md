# Diagram selection and catalog

Use the diagram that matches the structure of the information, rather than forcing every problem into a flowchart. The official syntax reference is the source of truth for exact grammar and the current feature list. The list below reflects the official documentation index checked on 2026-12-08; verify it when updating this skill.

## Choose by information shape

| Need to communicate | Prefer |
| --- | --- |
| Steps, branches, dependencies, or process flow | [Flowchart](https://mermaid.js.org/syntax/flowchart.html) |
| Interactions between participants over time | [Sequence diagram](https://mermaid.js.org/syntax/sequenceDiagram.html) |
| States and transitions of one system or object | [State diagram](https://mermaid.js.org/syntax/stateDiagram.html) |
| Entities, fields, and cardinality | [Entity relationship diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) |
| Classes, attributes, methods, and relationships | [Class diagram](https://mermaid.js.org/syntax/classDiagram.html) |
| Services, dependencies, and deployment/system boundaries | [Architecture](https://mermaid.js.org/syntax/architecture.html), [C4](https://mermaid.js.org/syntax/c4.html), or [block diagram](https://mermaid.js.org/syntax/block.html) |
| Work items grouped into columns | [Kanban](https://mermaid.js.org/syntax/kanban.html) |
| Tasks across time, durations, and dependencies | [Gantt](https://mermaid.js.org/syntax/gantt.html) |
| Events in chronological order | [Timeline](https://mermaid.js.org/syntax/timeline.html) |
| A person's steps and sentiment | [User journey](https://mermaid.js.org/syntax/userJourney.html) |
| Hierarchical ideas | [Mindmap](https://mermaid.js.org/syntax/mindmap.html) or [tree view](https://mermaid.js.org/syntax/treeView.html) |
| Proportions in a small categorical set | [Pie chart](https://mermaid.js.org/syntax/pie.html) |
| Numeric values over categories or a continuous axis | [XY chart](https://mermaid.js.org/syntax/xyChart.html) |
| Flows between categories with weighted volumes | [Sankey](https://mermaid.js.org/syntax/sankey.html) |
| Priorities along two labeled dimensions | [Quadrant chart](https://mermaid.js.org/syntax/quadrantChart.html) |
| Set membership or overlap | [Venn](https://mermaid.js.org/syntax/venn.html) |
| Cause-and-effect analysis | [Ishikawa](https://mermaid.js.org/syntax/ishikawa.html) |
| Requirements and verification links | [Requirement diagram](https://mermaid.js.org/syntax/requirementDiagram.html) |
| Use cases and actor relationships | [Use case diagram](https://mermaid.js.org/syntax/usecase.html) |
| Branches, commits, merges, and tags | [GitGraph](https://mermaid.js.org/syntax/gitgraph.html) |
| Network packet fields and bit ranges | [Packet diagram](https://mermaid.js.org/syntax/packet.html) |
| A grid-like arrangement with explicit rows and columns | [Grid layout](https://mermaid.js.org/syntax/grid-layout.html) |
| Workflow with lanes for participants or teams | [Swimlanes](https://mermaid.js.org/syntax/swimlanes.html) |
| Components in an event-driven model | [Event modeling](https://mermaid.js.org/syntax/eventmodeling.html) |
| A hierarchy where rectangle area represents values | [Treemap](https://mermaid.js.org/syntax/treemap.html) |
| Compare profiles across shared dimensions | [Radar](https://mermaid.js.org/syntax/radar.html) |
| Components by visibility/evolution in a Wardley map | [Wardley map](https://mermaid.js.org/syntax/wardley.html) |
| Cynefin domains and constraints | [Cynefin](https://mermaid.js.org/syntax/cynefin.html) |
| Agent steps, tools, and branching agent execution | [Agentflow](https://mermaid.js.org/syntax/agentflow.html) |
| Text-first sequence definition with ZenUML notation | [ZenUML](https://mermaid.js.org/syntax/zenuml.html) |

When the fit is ambiguous, explain the distinction briefly and choose the most direct representation. Do not choose a chart merely because it looks attractive; use it only if the input provides the data or relationships it requires.

## Official catalog and maturity

The official index checked on 2026-12-08 lists the following diagrams and diagram-like syntaxes. A beta designation is retained where the official index labels the feature beta. Version availability still depends on the renderer embedding Mermaid.

| Family | Type | Official guide | Official maturity note |
| --- | --- | --- | --- |
| Process | Flowchart | [Guide](https://mermaid.js.org/syntax/flowchart.html) | — |
| Layout | Grid layout | [Guide](https://mermaid.js.org/syntax/grid-layout.html) | — |
| Process | Swimlanes | [Guide](https://mermaid.js.org/syntax/swimlanes.html) | Beta in documentation index |
| Interaction | Sequence | [Guide](https://mermaid.js.org/syntax/sequenceDiagram.html) | — |
| Software design | Class | [Guide](https://mermaid.js.org/syntax/classDiagram.html) | — |
| Software design | State | [Guide](https://mermaid.js.org/syntax/stateDiagram.html) | — |
| Data model | Entity relationship | [Guide](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) | — |
| Experience | User journey | [Guide](https://mermaid.js.org/syntax/userJourney.html) | — |
| Planning | Gantt | [Guide](https://mermaid.js.org/syntax/gantt.html) | — |
| Data | Pie | [Guide](https://mermaid.js.org/syntax/pie.html) | — |
| Data | Quadrant | [Guide](https://mermaid.js.org/syntax/quadrantChart.html) | — |
| Requirements | Requirement | [Guide](https://mermaid.js.org/syntax/requirementDiagram.html) | — |
| Software design | Use case | [Guide](https://mermaid.js.org/syntax/usecase.html) | Beta in documentation index |
| Version control | GitGraph | [Guide](https://mermaid.js.org/syntax/gitgraph.html) | — |
| Architecture | C4 | [Guide](https://mermaid.js.org/syntax/c4.html) | — |
| Hierarchy | Mindmap | [Guide](https://mermaid.js.org/syntax/mindmap.html) | — |
| History | Timeline | [Guide](https://mermaid.js.org/syntax/timeline.html) | — |
| Interaction | ZenUML | [Guide](https://mermaid.js.org/syntax/zenuml.html) | — |
| Data flow | Sankey | [Guide](https://mermaid.js.org/syntax/sankey.html) | — |
| Data | XY chart | [Guide](https://mermaid.js.org/syntax/xyChart.html) | — |
| Architecture | Block | [Guide](https://mermaid.js.org/syntax/block.html) | — |
| Networking | Packet | [Guide](https://mermaid.js.org/syntax/packet.html) | — |
| Planning | Kanban | [Guide](https://mermaid.js.org/syntax/kanban.html) | — |
| Architecture | Architecture | [Guide](https://mermaid.js.org/syntax/architecture.html) | Beta in documentation index |
| Data | Radar | [Guide](https://mermaid.js.org/syntax/radar.html) | Beta; guide says syntax may change |
| Domain modeling | Event modeling | [Guide](https://mermaid.js.org/syntax/eventmodeling.html) | — |
| Data | Treemap | [Guide](https://mermaid.js.org/syntax/treemap.html) | — |
| Data | Venn | [Guide](https://mermaid.js.org/syntax/venn.html) | Beta in documentation index |
| Analysis | Ishikawa | [Guide](https://mermaid.js.org/syntax/ishikawa.html) | — |
| Strategy | Wardley | [Guide](https://mermaid.js.org/syntax/wardley.html) | Beta in documentation index |
| Framework | Cynefin | [Guide](https://mermaid.js.org/syntax/cynefin.html) | Beta in documentation index |
| Hierarchy | TreeView | [Guide](https://mermaid.js.org/syntax/treeView.html) | Beta in documentation index |
| Agent workflows | Agentflow | [Guide](https://mermaid.js.org/syntax/agentflow.html) | — |

This catalog is a navigation aid, not a promise that every host supports every type. Check the host's Mermaid version and bundled plugins before using a newer diagram.
