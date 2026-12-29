---
name: Mermaid Adaptive Colors
description: Create Mermaid flowcharts and sequence diagrams that stay readable in both light and dark themes.
---

# Mermaid Adaptive Colors

Design Mermaid diagrams that render clearly in both light and dark viewing environments.

## Core Rules

1. Rely on default theme styling first.
2. Avoid hardcoded light or dark hex fills on nodes (`#fff`, `#000`, `#1a1a1a`, `#f8f9fa`).
3. Use translucent `rgba()` fills for tinted regions and sequence diagram rects.
4. Always set explicit high-contrast `stroke` and `color` whenever setting custom `fill`.
5. Verify text contrast on both pure white (`#ffffff`) and dark canvas (`#0d1117`).

---

## 1. Sequence Diagrams (`rect` Overlays)

Do not use opaque background colors for grouping boxes.
Use low-alpha `rgba` (opacity `0.10` to `0.18`):

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Service
    participant DB

    rect rgba(59, 130, 246, 0.12)
        Note over Client,Service: Request Flow
        Client->>Service: POST /resource
    end

    rect rgba(16, 185, 129, 0.12)
        Note over Service,DB: Persistence
        Service->>DB: INSERT record
        DB-->>Service: OK
    end

    rect rgba(239, 68, 68, 0.14)
        Note over Service,Client: Error Branch
        Service-->>Client: 500 Internal Error
    end
```

### Approved Sequence Rect Palette

| Intent | Safe RGBA |
| :--- | :--- |
| Neutral / Info | `rgba(59, 130, 246, 0.12)` (Blue) |
| Success / Primary | `rgba(16, 185, 129, 0.12)` (Green) |
| Warning / Pending | `rgba(245, 158, 11, 0.12)` (Amber) |
| Failure / Alert | `rgba(239, 68, 68, 0.14)` (Red) |
| Secondary / Batch | `rgba(139, 92, 246, 0.12)` (Purple) |

---

## 2. Flowcharts and Class Definitions

When grouping nodes by state or role, use `classDef` with medium-luminance pastel tints and explicit dark borders or adaptive CSS variables.

### Safe Flowchart Pattern (Translucent + Border)

```mermaid
flowchart TD
    classDef neutral fill:#3b82f61a,stroke:#3b82f6,stroke-width:2px,color:#0284c7
    classDef success fill:#10b9811a,stroke:#10b981,stroke-width:2px,color:#059669
    classDef alert fill:#ef44441a,stroke:#ef4444,stroke-width:2px,color:#dc2626

    A[Start]:::neutral --> B{Valid?}
    B -->|Yes| C[Process]:::success
    B -->|No| D[Reject]:::alert
```

### Anti-Patterns to Avoid

- **No dark text on dark fill:** `fill:#1e293b,color:#000000` (invisible in dark mode).
- **No white text on light fill:** `fill:#e2e8f0,color:#ffffff` (invisible in light mode).
- **No raw light gray borders:** `stroke:#f1f5f9` (invisible on white backgrounds).
- **No pure white or pure black node fills:** overrides user theme styling.

---

## 3. Subgraphs and Containers

Let subgraphs use default theme styling when possible.
If custom subgraph background is required, use translucent rgba styles:

```mermaid
flowchart LR
    subgraph Core[Core Engine]
        direction TB
        A[Ingest] --> B[Transform]
    end
    style Core fill:rgba(148,163,184,0.08),stroke:rgba(148,163,184,0.4),stroke-dasharray: 5 5
```

---

## Checklist Before Outputting Mermaid

1. [ ] Can every label be read against a white `#ffffff` canvas?
2. [ ] Can every label be read against a dark `#0d1117` canvas?
3. [ ] Are all `rect` blocks using low-alpha `rgba` (under 0.20)?
4. [ ] Did you avoid hardcoded solid white/black node fills?
