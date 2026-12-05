# Phase 10 — Broader language coverage (split plan)

Roadmap Phase 10 expands Integrator support feature-by-feature. **We are at the start of Phase 10A** (foundation after Phases 3–9 core path).

## Status snapshot

| Slice | Topic | Status |
|-------|--------|--------|
| **10A.1** | Core data + operators + control + functions (pre-10 baseline) | **Done** on Integrator |
| **10A.2** | Host/shell, abs/min/max/exit, list.pop | **In progress / this drop** |
| **10A.3** | Richer collections (map ops, list helpers) | Next |
| **10A.4** | Exception lowering (try/raise/handlers) | Planned |
| **10B** | Classes / methods / fields | Planned (roadmap “classes”) |
| **10C** | Closures / lambdas | Planned |
| **10D** | Generators | Planned |
| **10E** | Pointers / unsafe surface | Planned |
| **10F** | Stdlib ops on Integrator | Planned |

## 10A detailed parts (implementation order)

### 10A.1 — Language core (completed baseline)
Syntax, comments, variables, operators, if/while/for, `def`, strings, lists, `in`, modules, `.vye`.

### 10A.2 — Numeric & list helpers + process (current)
- `abs` / `min` / `max` / `exit`
- `shell` / `system` / `run_command`
- `list.append` / `list.pop`

### 10A.3 — Collections depth
Map get/set completeness, list length edge cases, tuple/set where AST allows.

### 10A.4 — Exceptions
Lower try/except/finally/raise to VIR control + runtime error objects; parity with tree/VM only when tests pass.

## Rules
Each slice: design → lower → interp → tests → capability matrix → docs section update (no full doc rewrite).
