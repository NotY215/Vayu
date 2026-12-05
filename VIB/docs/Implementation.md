# VIB / Vayu Implementation Brief — V0.2-Alpha

**CLI:** `vayu.exe` · **Repo:** https://github.com/NotY215/Vayu

Integrator path (`--native`) unless noted. See also `VIB/Docs/Phase10_Plan.md`.

---

## Phase position

**Now: Phase 10A.2** (helpers after completed core 10A.1).  
Not yet: 10A.3 collections depth, 10A.4 exceptions, 10B classes, 10C–10F.

---

## 1. Execution Model

Lex → parse → sema → lower to **VIR** → verify → VIR interpreter.  
Modes: default tree interp, `--vm`, `--native` (VIR), `--dump-ir`, `--output` / `.vye`, host PE launcher (IDE).

Hybrid: lower once, execute linearly (not a tracing JIT).

---

## 2. Comments

`# line` and end-of-line `#` comments. Stripped by lexer.

---

## 3. Data Types

int, float, bool, str, none, list, map (tuple/set: partial).  
Conversions: `int` `float` `str` `bool`.

---

## 4. Variables and Constants

`name = expr` rebind. Optional annotations where frontend allows. No Integrator `const` keyword.

---

## 5. Operators

Arithmetic `+ - * / // % **` unary `-` · bitwise `& | ^ << >> ~` · compare · `and or not` · `in` · str `+` / `*`.

---

## 6. Control Structures

`if` / `elif` / `else` · `while` · `break` / `continue` · `for` in `range(N)` / `range(a,b)` / list.  
Use `==` in conditions; indent bodies.

---

## 7. Functions and Procedures

`def` / `return` · builtins: `print` `input` `read_int` `len` `range` `abs` `min` `max` `shell` `system` `run_command` `exit` · string methods · `list.append` / **`list.pop`**.

```
xs = [1, 2]
print(xs.pop())   # 2
print(xs)         # [1]
print(abs(-3))
print(min(1, 4), max(1, 4))
```

---

## 8. Semantics

Truthiness in control; `in` membership/substring; shell = OS `system`; VIR register watermark avoids temp/local clobber; import flat-merge.

---

## 9. Programming Paradigms

Imperative + procedural + structured control: yes. Modular: partial. OOP / closures / generators: not on Integrator yet (Phase 10B+).

---

## 10. Libraries and Frameworks

VIB/VIR, `.vye`, cache, Vayu-IDE, `tools/emit_exe`. Sema stubs (`math`, `fs`, …) are `Any` placeholders.

---

## 11. Gaps

Exceptions, classes, lambdas, generators, full AOT native codegen (Phase 12). Host `.exe` = launcher PE.

---

## 12. CLI

`vayu file.vyu [--vm|--native|--dump-ir|--output out.vye]` · `vayu out.vye` · `vayu --version` · `vayu --vib-status` · REPL.

---

## 13. Guide examples

`examples/guide/01`–`06` plus list pop in functions/lists demos.

---

## 14. Common mistakes

`=` vs `==` in `if`; quote strings; indent; PowerShell here-strings for multi-line test files.
