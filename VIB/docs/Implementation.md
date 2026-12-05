# VIB / Vayu Implementation Brief — V0.2-Alpha

**CLI:** `vayu.exe` · **IDE:** Vayu-IDE V0.2-Alpha · **Repo:** https://github.com/NotY215/Vayu

Focus: **Integrator** path (`vayu file.vyu --native` → VIR). Tree interpreter and `--vm` may expose a wider surface; tables mark Integrator support unless noted.

---

## 1. Execution Model

| Stage | Role |
|-------|------|
| Lex / parse | `.vyu` → tokens → AST |
| Sema | TypeChecker (builtins, names, arity) |
| Lower | AST → **VIR** (Vayu IR) in VIB |
| Verify | Structural VIR checks |
| Run | In-process **VIR interpreter** (linear; not a tracing JIT) |

| Mode | Flag | Notes |
|------|------|--------|
| Tree interpreter | (default) | Broader language surface in C++ |
| Bytecode VM | `--vm` | Chunk + VM |
| Integrator | `--native` | VIR subset documented here |
| IR dump | `--dump-ir` | Print VIR module |
| Package | `--output` / `--emit-vye`, run `.vye` | Round-trip package |
| Host PE | IDE Compile → Create host .exe | PE launcher (no MSVC); ship with `vayu.exe` + `.vye` |

VIB is a **hybrid**: compile-to-IR once, execute linearly — aimed at predictable speed without JIT warmup.

---

## 2. Comments

```
# full-line comment
x = 1  # end-of-line comment
```

Comments are stripped by the lexer and do not appear in VIR.

---

## 3. Data Types (runtime / VIR)

| Kind | Examples | Notes |
|------|----------|--------|
| int | `42` | Bitwise and integer arithmetic |
| float | `3.14` | Mixed arithmetic promotes |
| bool | `true` / `false` | Truthiness in `if` / `while` / `and` / `or` |
| str | `"text"` | Methods on literals and variables |
| none | `None` | |
| list | `[1, 2]` | Index, `append`, `len`, `in` |
| map | `{ "k": 1 }` | `in` tests keys |
| tuple / set | frontend literals | Integrator coverage grows with collections |

---

## 4. Variables and Constants

```
x = 1
s = "hello"
b = true
x = x + 1
```

- Assignment rebinds the name in the current scope.
- Optional annotations where the frontend accepts them: `x: int = 1`.
- There is no separate `const` keyword on the Integrator path; treat “constants” as names you do not reassign by convention.
- Loop variables (`for i in …`) bind per iteration semantics of the frontend/lowering.

---

## 5. Operators

| Class | Operators |
|-------|-----------|
| Arithmetic | `+ - * / // % **` · unary `-` |
| Bitwise | `& \| ^ << >> ~` |
| Compare | `== != < <= > >=` |
| Logic | `and or not` |
| Membership | `x in xs` (list/tuple), substring (str), key (map) |
| String | `+` concat · `*` repeat |

**Examples**

```
print(2 + 3 * 4)
print(2 ** 10)
print(12 & 10)
print(2 in [1, 2, 3])
print("ab" in "xabz")
print("a" + "b")
print("ab" * 2)
```

---

## 6. Control Structures

```
if cond:
    ...
elif other:
    ...
else:
    ...

while n > 0:
    n = n - 1
    break      # also: continue

for i in range(5):        # 0..4
    print(i)
for i in range(2, 6):     # 2..5
    print(i)
for x in [10, 20, 30]:
    print(x)
```

Rules: use **`==`** (not `=`) in conditions; indent bodies; string compares need quotes.

---

## 7. Functions and Procedures

```
def add(a, b):
    return a + b

print(add(2, 40))
```

User-defined functions lower to VIR `Call` with parameter binding and `return` plumbing on the Integrator path for the supported subset.

### Builtins (Integrator)

| Name | Role |
|------|------|
| `print` | Print values |
| `input` / `read_int` | Read line / integer (optional prompt) |
| `len` | Length of str / list / … |
| `str` `int` `float` `bool` | Conversions |
| `range` | Used by `for i in range(...)` |
| `abs` | Absolute value (int/float) |
| `min` / `max` | Two numeric arguments |
| `shell` / `system` / `run_command` | Host command → exit code |
| `exit` | Terminate process with optional code |

```
print(abs(-7))
print(min(3, 9))
print(max(3, 9))
print(shell("cmd /c echo hello"))
```

### String methods

On any string expression (literal or variable):

`upper` `lower` `strip` `split` `join` `contains` `find` `starts_with` `ends_with` `replace` `char_at` `to_int` `is_digit` `is_alpha` `is_space`

```
print("a,b".split(","))
print(",".join(["x", "y"]))
print("Hi".upper())
```

### List methods

```
xs = [1]
xs.append(2)
print(xs)
```

---

## 8. Semantics (brief)

- Expressions evaluate left-to-right within an operation; control uses truthiness (`0` / `""` / `None` / empty containers are falsey as implemented).
- `in` is membership or substring, not a loop by itself.
- `shell` / `system` invoke the OS shell (`std::system`) and return an integer status.
- VIR register allocation uses watermarks so temporaries do not clobber named locals (important for `input` + later arithmetic).
- Modules: `import` / `from import` flatten top-level functions from sibling `.vyu` files on the Integrator path.

---

## 9. Programming Paradigms

| Paradigm | Integrator |
|----------|------------|
| Imperative | Yes (assignment, sequencing) |
| Procedural | Yes (`def`, call, return) |
| Structured control | Yes (if/elif/else, while, for) |
| Modular | Partial (flat import merge) |
| OOP / classes | Not yet on Integrator |
| Functional (lambdas, full closures) | Not yet on Integrator |
| Generators / async | Not yet on Integrator |

---

## 10. Libraries and Frameworks

| Piece | Role |
|-------|------|
| VIB / VIR | IR + interpreter inside `vayu.exe` |
| Vye packaging | `.vye` emit / run |
| Artifact cache | Opt-in `--enable-cache` |
| Vayu-IDE | Qt6 editor, Run, Terminal, Help |
| `tools/emit_exe` | Pure PE host launcher (no MSVC) |
| Namespace stubs (`math`, `fs`, `json`, …) | Present in sema as `Any`; full APIs deferred |

---

## 11. Gaps (Integrator)

Exceptions, classes/OOP lowering, generators, full generics, lambdas/closures, full AOT of VIR to native machine code (host `.exe` today is a **launcher PE**, not AOT of the program body).

---

## 12. CLI

```
vayu --version
vayu file.vyu
vayu file.vyu --vm
vayu file.vyu --native
vayu file.vyu --dump-ir
vayu file.vyu --output out.vye
vayu out.vye
vayu --vib-status
vayu
```

---

## 13. Examples on disk

See `examples/guide/`:

| File | Topic |
|------|--------|
| `01_comments_vars.vyu` | Comments, variables |
| `02_operators.vyu` | Operators |
| `03_control.vyu` | if / while / for |
| `04_functions.vyu` | def, abs, min, max |
| `05_strings_lists.vyu` | String methods, lists, `in` |
| `06_shell.vyu` | shell / system |

Run: `vayu examples/guide/02_operators.vyu --native`

---

## 14. Common mistakes

| Wrong | Right |
|-------|--------|
| `if c = x:` | `if c == x:` |
| `if c == name:` without quotes | `if c == "name":` |
| Missing indent under `if`/`for` | Indent body |
| PowerShell single-quoted `` `n `` when writing files | Use here-string `@' ... '@` |

---

*Sections reflect Integrator V0.2-Alpha including abs/min/max/exit builtins.*
