# Common diagram patterns

These original, compact starting points illustrate common grammar. They are not substitutes for the linked type-specific syntax pages. Confirm exact syntax with the selected renderer, especially for newer features.

## Flowchart

Use for process steps, decisions, branches, and dependency paths.

```mermaid
flowchart TD
    Start([Start]) --> Input[Collect request]
    Input --> Valid{Complete?}
    Valid -->|Yes| Process[Process request]
    Valid -->|No| Clarify[Ask for details]
    Process --> Done([Done])
    Clarify --> Input
```

Use `TD`/`TB` for top-to-bottom and `LR` for left-to-right. Quote complex labels. Avoid lowercase `end` as a flowchart node label, as it is a documented parser pitfall. See [flowchart syntax](https://mermaid.js.org/syntax/flowchart.html).

## Sequence diagram

Use when order, actor, and message direction matter.

```mermaid
sequenceDiagram
    actor User
    participant App
    participant API
    User->>App: Submit request
    App->>API: Validate request
    API-->>App: Result
    App-->>User: Show response
```

Use an `actor` or `participant` for each distinct party. Choose solid, dashed, synchronous, or asynchronous arrow syntax only when the distinction is meaningful. See [sequence syntax](https://mermaid.js.org/syntax/sequenceDiagram.html).

## Entity relationship diagram

Use when entities, attributes, and cardinality are central.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : appears_in
    CUSTOMER {
        int id PK
        string name
    }
    ORDER {
        int id PK
        date created_at
    }
```

Only mark keys, cardinalities, and attributes when the input provides or implies them. Do not infer a physical database schema from a conceptual description. See [ER syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html).

## Class diagram

Use for types, members, inheritance, and associations.

```mermaid
classDiagram
    class Account {
        +string id
        +deposit(amount)
    }
    class SavingsAccount
    Account <|-- SavingsAccount
```

Relationship arrows encode different meanings; choose them from the actual design. See [class syntax](https://mermaid.js.org/syntax/classDiagram.html).

## State diagram

Use for states and transitions of one entity or process.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: send
    Submitted --> Approved: accept
    Submitted --> Draft: return for edits
    Approved --> [*]
```

Use guards/actions only when specified. Do not treat this as a timeline of multiple independent actors. See [state syntax](https://mermaid.js.org/syntax/stateDiagram.html).

## Gantt chart

Use for duration-based plans with dates or dependency links.

```mermaid
gantt
    title Release plan
    dateFormat YYYY-MM-DD
    section Preparation
    Scope       :done, scope, 2026-01-05, 3d
    Build       :active, build, after scope, 5d
    section Review
    Validation  :review, after build, 2d
```

Use a date format matching the supplied dates. Never invent start dates or durations. See [Gantt syntax](https://mermaid.js.org/syntax/gantt.html).

## Timeline

Use discrete events in chronological order; use Gantt when duration or dependency is important.

```mermaid
timeline
    title Product milestones
    2024 : Prototype
    2025 : Public beta
    2026 : General release
```

See [timeline syntax](https://mermaid.js.org/syntax/timeline.html).

## Mindmap

Use for a hierarchy of related topics rather than a strict process.

```mermaid
mindmap
  root((Service))
    Users
      Sign in
      Manage profile
    Platform
      API
      Storage
```

Keep branches at a consistent level of detail. See [mindmap syntax](https://mermaid.js.org/syntax/mindmap.html).

## Pie and XY charts

Use pie only for a small set of parts that form a meaningful whole. Use XY for values across a numeric or categorical axis.

```mermaid
pie showData
    title Requests by channel
    "Web" : 52
    "Mobile" : 31
    "Other" : 17
```

```mermaid
xychart-beta
    title "Monthly signups"
    x-axis [Jan, Feb, Mar, Apr]
    y-axis "Users" 0 --> 100
    bar [32, 48, 61, 73]
    line [29, 44, 58, 70]
```

Use only data provided by the user. Make units and time ranges explicit. Consult the [pie guide](https://mermaid.js.org/syntax/pie.html) and [XY guide](https://mermaid.js.org/syntax/xyChart.html); verify type identifiers and host support.

## Kanban

Use for work items grouped by workflow column.

```mermaid
kanban
  Backlog
    task1[Clarify scope]
  In Progress
    task2[Draft diagram]
  Done
    task3[Collect requirements]
```

See [Kanban syntax](https://mermaid.js.org/syntax/kanban.html).
