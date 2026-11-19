# VIB / Vayu Implementation Brief — V0.2-Alpha

**CLI:** `vayu.exe` · **IDE:** Vayu-IDE V0.2-Alpha (Qt6) · **Repo:** https://github.com/NotY215/Vayu

This document describes what is implemented in the Integrator path (`vayu file.vyu --native` / VIR) and related toolchain pieces. Tree interpreter and `--vm` may support a wider surface; rows below focus on **Integrator + shared language surface**.

---

## 1. Execution Model

| Stage | What happens |
|-------|----------------|
| Lex / parse | `.vyu` → tokens → AST |
| Sema | TypeChecker builtins + name resolution |
| Lower | AST → **VIR** (VIB) |
| Run | In-process **VIR interpreter** (linear execute; not a tracing JIT) |

**Modes**

| Mode | Flag | Notes |
|------|------|--------|
| Tree interpreter | (default) | Fuller surface in C++ interp |
| Bytecode VM | `--vm` | Chunk + VM |
| Integrator | `--native` | VIR subset below |
| IR dump | `--dump-ir` | Print VIR |
| Package | `--output` / `--emit-vye`, run `.vye` | Serialize / execute package |
| Host PE | IDE Compile → Create host .exe | PE32 launcher via `tools/emit_exe` (no MSVC) |

Hybrid design: lower once, execute VIR — intended to stay fast on large supported programs without JIT warmup.

---

## 2. Syntax (Integrator)

### 2.1 Comments
```
# full-line comment
x = 1  # end-of-line comment
```

### 2.2 Variables and assignment
```
x = 1
s = "hello"
b = true
n = None
x = x + 1
```
Optional type annotations where the frontend accepts them: `x: int = 1`.

### 2.3 Data types (runtime / VIR)
| Kind | Examples |
|------|----------|
| int | `42`, arithmetic, bitwise |
| float | `3.14` |
| bool | `true` / `false` |
| str | `"text"`, methods below |
| none | `None` |
| list | `[1, 2]`, index, `append`, `len` |
| map | `{ "k": 1 }` (membership on keys with `in`) |
| tuple / set | literals where frontend allows; Integrator support grows with collections |

### 2.4 Operators
| Class | Operators |
|-------|-----------|
| Arithmetic | `+ - * / // % **` · unary `-` |
| Bitwise | `& \| ^ << >> ~` |
| Compare | `== != < <= > >=` |
| Logic | `and or not` |
| Membership | `x in xs` (list/tuple), substring for str, keys for map |
| String | `+` concat · `*` repeat |

### 2.5 Control structures
```
if cond:
    ...
elif other:
    ...
else:
    ...

while cond:
    ...
    break   # / continue

for i in range(5):       # 0..4
    print(i)
for i in range(2, 6):    # 2..5
    print(i)
for x in [10, 20, 30]:
    print(x)
```
Use **`==`** in conditions (not `=`). Indent the body.

### 2.6 Functions and procedures
```
def add(a, b):
    return a + b

print(add(2, 40))
```
Nested calls and returns are lowered on the Integrator path for the supported subset.

### 2.7 Builtins (Integrator)
| Name | Role |
|------|------|
| `print` | Print values |
| `input` / `read_int` | Read line / integer (optional prompt) |
| `len` | Length of str/list/… |
| `str` `int` `float` `bool` | Conversions |
| `range` | Used by `for i in range(...)` |
| `shell` / `system` / `run_command` | Host command string → exit code (`std::system`) |

```
print(shell("cmd /c echo hello"))
```

### 2.8 String methods
Work on **variables and literals** (e.g. `"a,b".split(",")`):

`upper` `lower` `strip` `split` `join` `contains` `find` `starts_with` `ends_with` `replace` `char_at` `to_int` `is_digit` `is_alpha` `is_space`

### 2.9 Collections
```
xs = [1, 2]
xs.append(3)
print(xs[0])
print(2 in xs)
print(len(xs))
```

### 2.10 Modules
`import` / `from import` — flat merge of top-level functions from sibling `.vyu` files on the Integrator path.

### 2.11 Packages and host exe
```
vayu file.vyu --output out.vye
vayu out.vye
```
IDE **Create host .exe**: writes PE32 launcher (no MSVC / no intermediate `.c`). Ship `program.exe` + `program.vye` + `vayu.exe` together.

---

## 3. Semantics (brief)

- Assignment rebinds names in the current scope; loops introduce iteration bindings.
- `if` / `while` conditions are truth-tested after expression evaluation.
- `in` is membership (container) or substring (str), not iteration by itself.
- `shell`/`system` run a host shell command and return an integer status; side effects are OS-level.
- VIR registers are allocated with watermarks so temps do not clobber named locals (critical for `input` + arithmetic sequences).

---

## 4. Programming paradigms (what Vayu supports today)

| Paradigm | Status on Integrator |
|----------|----------------------|
| Imperative | Supported (stmts, loops, assignment) |
| Procedural | Supported (`def`, calls, return) |
| Structured control | Supported (if/elif/else, while, for) |
| Modular | Partial (`import` flat merge) |
| OOP / classes | Not on Integrator yet (planned later phase) |
| Functional (lambdas, full closures) | Not on Integrator yet |
| Generators / async | Not on Integrator yet |

Tree/`--vm` may exercise more OOP and exception examples than `--native`.

---

## 5. Libraries and frameworks

| Piece | Role |
|-------|------|
| VIB / VIR | IR + interpreter inside `vayu.exe` |
| Vye packaging | Content-addressed package round-trip |
| Artifact cache | Opt-in `--enable-cache` |
| Vayu-IDE | Qt6 editor, Run, Terminal, Help |
| `tools/emit_exe` | Pure PE host launcher writer |
| stdlib / GUI / tensor / threads | Mostly interpreter-side or deferred on native |

---

## 6. Not yet on Integrator (honest gaps)

Classes/OOP lowering, exceptions, generators, full generics, lambdas/closures, full PE AOT of VIR to machine code (Phase 10–12). Host `.exe` today is a **launcher PE**, not full AOT of the program body.

---

## 7. CLI quick reference

```
vayu --version
vayu file.vyu
vayu file.vyu --vm
vayu file.vyu --native
vayu file.vyu --dump-ir
vayu file.vyu --output out.vye
vayu out.vye
vayu --vib-status
vayu                 # REPL
```

---

## 8. IDE notes (V0.2-Alpha)

- **▶ Run** (F5) → `--native`
- Terminal: interactive `cmd` session; select text + **Ctrl+C** to copy
- Ctrl+` (QuoteLeft) focuses Terminal
- Open Folder multi-file tabs; AppData recents under `%AppData%/VayuIDE`
- Git activity: Coming soon
- Compile → `.vye` / host `.exe` (PE, no MSVC)

---

## 9. Common mistakes

| Wrong | Right |
|-------|--------|
| `if c = x:` | `if c == x:` |
| unquoted string compare | `if c == "name":` |
| no indent under `if`/`for` | 4-space body |
| PowerShell `` `n `` inside single quotes when writing test files | use here-string `@' ... '@` |

---

*Last focused update: V0.2-Alpha — shell builtins in sema, pure PE emit, IDE terminal/Run, documentation structure above.*
