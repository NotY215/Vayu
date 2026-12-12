# Phase 10 — Broader language coverage (split plan)

## Status snapshot

| Slice | Topic | Status |
|-------|--------|--------|
| **10A.1** | Core data + operators + control + functions | **Done** |
| **10A.2** | shell, abs/min/max/exit, list.pop | **Done** |
| **10A.3** | Maps, list.clear, collection edge cases | **Done** (this bulk) |
| **10A.4** | try / raise / except (string exceptions) | **Done** (minimal) |
| **10B** | Classes: NewInstance + field get/set | **Done** (minimal; no methods yet) |
| **10C** | Closures / lambdas | Planned |
| **10D** | Generators | Planned |
| **10E** | Pointers / unsafe | Planned |
| **10F** | Stdlib on Integrator | Planned |

## 10B scope (minimal)

- `class Name:` registers field layout
- `Name()` → `NewInstance` (map-backed object)
- `obj.field` / `obj.field = value` via GetField/SetField
- Methods inside class body not yet mangled as `Class.method` (next slice)

## 10A.4 scope (minimal)

- `raise expr` → VIR `Raise`
- `try` / `except var:` with first handler only; optional `finally`
- Uncaught raise → runtime error message
