# `zedi` ("Jedi") & `zedsh` — Scripting, REPL & Shell Guide

> Complete guide to **`zedi`** (*"Jedi"* — standalone interpreter, JIT script runner, and interactive REPL) and **`zedsh`** (Zed's interactive and scripting shell), including a Bash-to-Zed cheat sheet and **12 complete side-by-side examples** showing how everyday and production Bash scripts are written cleanly, safely, and portably in Zed.
>
> - **Normative specification:** [`design/06-05` — `zedi`, `zedsh`, Shell Semantics, Stdio & `show`](https://github.com/ZedPL/zedc/blob/main/design/06-tooling-and-architecture/05-zed-executor-zedsh-and-shell-semantics.md)
> - **Full flag reference:** [Command-Line Options](Command-Line-Options) · [Install Guide (`INSTALL.md`)](https://github.com/ZedPL/zedc/blob/main/INSTALL.md)

---

## Why `zedi` and `zedsh`?

Installing `zedpl` gives you three standalone binaries:

| Binary | Role | When to use it |
| --- | --- | --- |
| **`zedc`** | Ahead-of-time compiler, static verifier, formatter, test/PMU runner, LSP & MCP server | Building standalone native executables (`< 1 MB`), running `zedc test`, `zedc check`, `zedc fmt`, IDE/AI integration |
| **`zedi`** (*"Jedi"*) | **Interpreter, JIT script runner & interactive REPL** | Running `.zed` scripts directly (`#!/usr/bin/env zedi`), one-liners (`zedi -e '...'`), stdin pipes (`zedi -`), and interactive experimentation |
| **`zedsh`** | **Interactive & scripting shell** (`/etc/shells`-compatible) | Interactive terminal shell (`zedsh`), `zedsh -c '...'`, and replacing fragile Bash scripts with statically verified `#!/usr/bin/env zedsh` scripts |

> **What works today vs. upcoming shell sugar:**
> - **Shipped in `v0.9.0` today:** Both `zedi` and `zedsh` standalone binaries ship across Linux, macOS, and Windows with interactive REPL/shell sessions, `-e` / `-c` one-liners, `--interp` vs. native JIT execution, `--batch`, `--json`, `-l`/`--login` (`/etc/shells` compatibility), `#!/usr/bin/env zedi` and `#!/usr/bin/env zedsh` shebangs, `MainArgs` (`m.args`, `m.stdout`, `m.stderr`), pure-Zed file/text/data processing, parallel folds (`><`), and inline `test { ... }`.
> - **Zed-as-a-Shell syntax (`design/06-05 §5.3`):** The four shell extensions shown below — backtick external commands (`` `cmd`[args] ``), single-stream `|` pipelines with mandatory `with stderr:`, `with prop: val` command options, rightward `=>` sinks, and `@readOnly`/`@idempotent`/`@serial` command annotations — are normatively specified in [`design/06-05`](https://github.com/ZedPL/zedc/blob/main/design/06-tooling-and-architecture/05-zed-executor-zedsh-and-shell-semantics.md) and being rolled out on top of the pure-Zed runtime. Pure-Zed examples below run directly today; backtick/pipe/`=>` examples demonstrate the normative `zedsh` shell syntax.

---

## 1. Using `zedi` ("Jedi") — Interpreter, JIT Runner & REPL

`zedi` executes Zed code immediately without an explicit build step. By default it uses Zed's fast native JIT compiler; pass `--interp` to use the pure ZIR/kernel interpreter (with bit-identical results).

### Invocation Modes

```bash
# Start an interactive multi-line REPL
zedi

# Evaluate an inline expression or snippet
zedi -e '([1, 2, 3, 4] >< (+))'
zedi --eval 'hex_n = 255; "0x" ++ bytes_to_hex([hex_n])'

# Run a .zed script (JIT by default) and forward arguments to m.args
zedi analyze.zed --limit 50 input.csv

# Run with the pure reference interpreter instead of JIT
zedi --interp analyze.zed input.csv

# Execute Zed code piped on stdin
echo '([10, 20, 30] >< (+))' | zedi -

# Emit machine-readable JSON output for automation
zedi --json -e '6 * 7'
```

### Executable Shebang Scripts (`#!/usr/bin/env zedi`)

The Zed lexer ignores a leading `#!...` line at byte offset `0`, so any `.zed` file can be marked `chmod +x` and run directly:

```zed
#!/usr/bin/env zedi

/// Formats a greeting for the supplied name (or `"world"` if empty).
greet(name: Utf8String) -> Utf8String = if name == "" then "Hello, world!" else "Hello, ${name}!" test {
    "" -> "Hello, world!",
    "Ada" -> "Hello, Ada!",
}

main(m: MainArgs) {
    who = m.args[1] else #outOfBounds -> @sentinel "";
    m.stdout <- greet(who) ++ "\n";
}
```

```bash
chmod +x hello.zed
./hello.zed Ada          # Hello, Ada!
zedc test hello.zed      # Runs the inline `test { ... }` cases!
```

### Interactive REPL Meta-Commands

Inside `zedi` (or `zedsh`), start a line with `:` to inspect types, IR, execution mode, or bindings:

| Meta-Command | Description |
| --- | --- |
| `:help` | List all REPL meta-commands |
| `:type <EXPR>` | Print the inferred set-theoretic type, domain, and failure atoms of `<EXPR>` without executing side effects |
| `:ir <EXPR>` | Show lowered ZIR for `<EXPR>` |
| `:mode [auto\|interp\|jit]` | Show or switch the execution tier (`auto`, `interp`, or `jit`) |
| `:parity <EXPR>` | Execute `<EXPR>` on both interpreter and JIT and verify bit-identical parity |
| `:load <FILE>` | Load declarations from a `.zed` file into the live session |
| `:vars` / `:defs` | List active bindings and function definitions in the session |
| `:stats` | Print session evaluation and JIT cache statistics |
| `:reset` | Clear all session bindings and start fresh |
| `:quit` / `:q` | Exit the REPL |

```text
$ zedi
zed> x = [3, 1, 4, 1, 5, 9]
[3, 1, 4, 1, 5, 9]
zed> :type x >< (+)
int | #empty
zed> x >< (+) else #empty -> @sentinel 0
23
zed> :parity (x.where(n -> n > 3))
[4, 5, 9] (interp == jit)
zed> :q
```

---

## 2. Using `zedsh` — Interactive & Scripting Shell

`zedsh` is Zed's interactive and scripting shell. Unlike Bash, `zedsh` has **no separate "shell dialect"** with fragile word-splitting, unquoted glob expansion, or silent error swallowing — interactive commands and scripts use the exact same typed Zed language.

### Invocation Modes

```bash
# Interactive shell session
zedsh

# Execute inline Zed shell code non-interactively
zedsh -c 'print("ready\n")'

# Run a script with arguments (identical semantics to `zedi`)
zedsh deploy.zed --env staging

# Login shell flag (accepted for /etc/shells compatibility)
zedsh -l
```

On Linux package installations (`.deb`, `.rpm`, COPR, Omarchy/Arch), `zedsh` is registered automatically in `/etc/shells`. On macOS or manual installs, you can add it yourself:

```bash
command -v zedsh | sudo tee -a /etc/shells
chsh -s "$(command -v zedsh)"
```

### Portable Unix-Structured Paths Everywhere (Including Windows)

In both `zedi` and `zedsh`, paths are always **Unix-structured** across Linux, macOS, and Windows:
- Forward slashes `/` everywhere (no `\` escaping headaches).
- Windows drive letters map cleanly to `/c/Users/alice/project` (and UNC shares to `//server/share/path`), translated automatically to native Win32 paths at the OS syscall boundary.

---

## 3. How Zed-as-a-Shell Works (Four Orthogonal Primitives)

Bash scripts break in subtle, dangerous ways: unquoted `$file` splits on spaces, `cmd1 | cmd2` silently ignores `cmd1`'s failure unless `set -o pipefail` is remembered, `stderr` mixes unpredictably or vanishes silently, `$(...)` strips trailing newlines and NUL bytes, and `2>&1` ordering trips up even senior engineers.

Zed solves all of these with **four small, composable mechanisms** (`design/06-05 §5.3`) built directly into the type system:

### 3.1 Backtick External Commands: `` `cmd` `` and `` `cmd`[args] ``

External executables use backticks and an explicit `[Utf8String]` argument array. **No whitespace splitting or implicit globbing ever occurs inside arguments** — making shell injection structurally impossible:

```zed
// Bare command (no arguments)
(out, err) = `uname` else #exit(code:, stdout:, stderr:) -> ("", stderr);

// Explicit argument list — filenames with spaces, `$`, `;`, or quotes are always 100% literal!
(hits, gerr) = `rg`["-n", "--color=never", pattern, file_with_spaces] else #_ -> ("", "");

// Dynamic flag/file arrays compose cleanly with spread `...`:
flags = ["-n", "--smart-case"];
(hits2, _) = `rg`[...flags, pattern, ...files] else #_ -> ("", "");
```

Every backtick command returns a **fail-closed tagged union**:
- **Default:** `(Utf8String, Utf8String) | #exit(code: int[1..=255], stdout: Utf8String, stderr: Utf8String) | #spawnErr(ProcErr)` — success is `(stdout, stderr)`. Non-zero exit codes and missing executables **cannot be silently ignored**; the compiler forces you to handle or propagate them.
- **Binary mode (`with bytes: true`):** `(Bytes, Bytes) | #exit(...) | #spawnErr(ProcErr)` — safe for arbitrary binary data including NUL (`0x00`) bytes.
- **Capture-exit mode (`with exit: #capture`):** `{ stdout: Utf8String, stderr: Utf8String, code: int[0..=255] } | #spawnErr(ProcErr)` — for tools like `diff` or `grep` where exit code `1` is expected control data.

### 3.2 Single-Stream Pipe (`|`) & Mandatory `with stderr:` Discipline

Single `|` pipes any value into a Zed function (`text | trim | split("\n")`) or streams a string, `Bytes`, file (`fs["notes.txt"]`), or command directly into the next command's `stdin` over a real OS pipe (`O(1)` streaming memory).

Because an unadorned command returns a **2-tuple `(stdout, stderr)`**, writing bare `` `cmd1` | `cmd2` `` is a **compile-time error** (`E_PIPE_UNHANDLED_STDERR`)! You must explicitly state what happens to `stderr` via `with stderr:`, which narrows the command's success type to single-stream `Utf8String`:

| `with stderr:` Policy | What it does | Bash equivalent |
| --- | --- | --- |
| `` `cmd` with stderr: #drop `` | Explicitly discard `stderr` | `2>/dev/null` |
| `` `cmd` with stderr: #merge `` | Merge complete `stderr` lines into `stdout` in arrival order (no mid-line tearing) | `2>&1` (line-safe) |
| `` `cmd` with stderr: m.stderr `` | Stream `stderr` live directly to console `stderr` | default terminal stderr |
| `` `cmd` with stderr: fs["e.log"] `` | Write `stderr` to file (create/truncate) | `2> e.log` |
| `` `cmd` with stderr: fs["e.log"]::append `` | Append `stderr` to file | `2>> e.log` |
| `` `cmd` with stderr: => err_var `` | Capture `stderr` into an immutable Zed variable `err_var` while `stdout` streams into `\|`! | *(no clean Bash equivalent)* |

### 3.3 Structured Command Options (`with prop: val`)

Other command options combine cleanly in the same `with` clause:
- `cwd: path` — working directory for that command only (no global `cd ... && ... && cd -` or subshell hacks)
- `env: { ...m.env, "LOG_LEVEL" -> "debug" }` — immutable environment map extension
- `timeout: 30s` — built-in physical-unit duration timeout (returns `#timeout` failure atom on expiry)
- `stdin: text` — feed an in-memory string/bytes buffer directly to `stdin`
- `exit: #capture` — treat non-zero exit codes as data instead of `#exit(...)`
- `bytes: true` — raw `Bytes` streams instead of UTF-8 text

### 3.4 Rightward Binding & Port Sinks (`=>`) and Concurrency Annotations

`=>` is pure left-to-right syntactic sugar for `=` (binding) and `<-` (port write), so pipelines read naturally from left to right:

- `expr => x;` is identical to `x = expr;`
- `expr => fs["out.log"];` is identical to `fs["out.log"] <- expr;`
- `` `build` => (out, m.stderr); `` captures `stdout` into `out` while streaming `stderr` live to the terminal!

And because external processes are opaque, **every unannotated command defaults fail-closed to `@exclusive`** (strict sequential order, never auto-parallelized or retried). You can opt in explicitly when you know a command's contract:
- `@readOnly` — safe to run concurrently with other `@readOnly` commands (e.g. parallel `rg` via `&&&`)
- `@pure` — deterministic pure function of `(stdin, argv)` only
- `@idempotent` — safe to retry (`mkdir -p`, `rsync`)
- `@concurrent` — safe to run concurrently across `&&&` or parallel `for`
- `@serial(lock: "gpu0")` — mutually exclusive with other commands sharing lock `"gpu0"`, concurrent with everything else

---

## 4. Quick Bash-to-Zed Cheat Sheet

| Bash | Zed (`zedsh` / `zedi`) | Why Zed is safer |
| --- | --- | --- |
| `set -euo pipefail` | **Always on by default** | Unhandled `#exit` / `#spawnErr` / pipe errors fail at compile time |
| `cmd arg1 "$var"` | `` `cmd`["arg1", var] `` | Zero word-splitting, zero globbing, zero shell injection |
| `cmd "${flags[@]}" "${files[@]}"` | `` `cmd`[...flags, ...files] `` | Empty arrays work cleanly (no `set -u` crash!) |
| `out=$(cmd)` | `` `cmd` with stderr: m.stderr => out; `` | Preserves trailing newlines; handles errors explicitly |
| `cmd > out.txt` | `` `cmd` with stderr: m.stderr => fs["out.txt"]; `` | Explicit `stderr` policy; typed FS port |
| `cmd >> out.txt` | `` `cmd` with stderr: m.stderr => fs["out.txt"]::append; `` | No cryptic `>` vs `>>` typos |
| `cmd > out.txt 2> err.txt` | `` `cmd` => (fs["out.txt"], fs["err.txt"]); `` | Symmetric tuple routing of both channels |
| `cmd &> all.txt` | `` `cmd` with stderr: #merge => fs["all.txt"]; `` | Line-safe chronological merge (no torn lines) |
| `cmd &>> all.txt` | `` `cmd` with stderr: #merge => fs["all.txt"]::append; `` | Same, append mode |
| `cmd 2>/dev/null` | `` `cmd` with stderr: #drop `` | Intent is self-documenting |
| `cmd1 \| cmd2` | `` `cmd1` with stderr: m.stderr \| `cmd2` `` | Compiler refuses silent `stderr` loss |
| `(cd dir && cmd)` | `` `cmd` with cwd: dir `` | No subshell fork or leaking directory state |
| `FOO=1 timeout 10s cmd` | `` `cmd` with env: { ...m.env, "FOO" -> "1" }, timeout: 10s `` | Physical-unit `10s` checked at compile time |
| `xargs -P 4 ...` | `@readOnly` + `&&&` or parallel `for` | Deterministic collection order; zero interleaved output |
| `flock /tmp/gpu.lock cmd` | `` @serial(lock: "gpu") `cmd` `` | Compiler-checked named lock, no stale lockfiles |
| `cat file \| wc -l` | `` fs["file"] \| `wc`["-l"] with stderr: #drop `` | No useless use of `cat`! |
| `echo "$x" >&2` | `printlnErr(x);` or `m.stderr <- x ++ "\n";` | Clean, typed stderr output |

---

## 5. Writing Bash Scripts in Zed: 12 Side-by-Side Examples

### Example 1: Shebang, CLI Arguments & Default Values

**Bash:**
```bash
#!/usr/bin/env bash
set -euo pipefail

if [ $# -lt 1 ]; then
    echo "usage: $0 <name> [repeats]" >&2
    exit 2
fi

name="$1"
repeats="${2:-3}"
if ! [[ "$repeats" =~ ^[1-9][0-9]*$ ]]; then
    echo "error: repeats must be a positive integer" >&2
    exit 2
fi

for ((i = 1; i <= repeats; i++)); do
    echo "[$i/$repeats] Hello, $name!"
done
```

**Zed (`#!/usr/bin/env zedsh` — verified with `zedc check --deny-warnings`, `zedc test`, and `zedsh` today):**
```zed
#!/usr/bin/env zedsh

/// Parses a strictly positive base-10 integer string.
parse_pos_int(s: Utf8String) -> int[1..] | #badInt {
    if s.byte_len == 0 { #badInt } else {
        st = loop i {
            initial .acc = 0;
            initial .ok = true;
            while i < s.byte_len && ok;
            b = s.byte_at(i);
            if b >= 48 && b <= 57 {
                acc' = acc * 10 + (b - 48);
            } else {
                ok' = false;
            };
        };
        n = st.acc;
        if st.ok && n >= 1 then n else #badInt
    }
} test { "3" -> 3, "0" -> #badInt, "abc" -> #badInt }

main(m: MainArgs) -> int = match m.args[1] {
    #outOfBounds -> {
        m.stderr <- "usage: greet.zed <name> [repeats]\n";
        2
    },
    name -> {
        rep_str = m.args[2] else #outOfBounds -> @sentinel "3";
        match parse_pos_int(rep_str) {
            #badInt -> {
                m.stderr <- "error: repeats must be a positive integer\n";
                2
            },
            repeats -> {
                lines = loop i {
                    initial .out: [Utf8String] = [];
                    while i < repeats;
                    idx = int_to_dec(i + 1);
                    tot = int_to_dec(repeats);
                    out' = out.push("[${idx}/${tot}] Hello, ${name}!");
                }.out;
                m.stdout <- lines.concat("\n") ++ "\n";
                0
            },
        }
    },
};
```

**Why it's better:** `parse_pos_int` has compile-time return domain `int[1..] | #badInt`, `s.byte_at(i)` inside `while i < s.byte_len` is statically proven in-bounds (zero runtime bounds checks or `else` boilerplate!), and inline `test { ... }` cases run via `zedc test greet.zed` before you ever execute the script.

---

### Example 2: Safe Filenames with Spaces & Dynamic Flag Arrays (Zero Injection)

**Bash (easy to accidentally break with missing quotes or empty arrays under `set -u`):**
```bash
#!/usr/bin/env bash
set -euo pipefail

pattern="$1"
shift
flags=(-n --color=never)
if [ "${IGNORE_CASE:-0}" = "1" ]; then
    flags+=(-i)
fi
if [ $# -eq 0 ]; then
    echo "no files specified" >&2
    exit 1
fi
rg "${flags[@]}" -- "$pattern" "$@"
```

**Zed (`zedsh`):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int = match m.args[1] {
    #outOfBounds -> {
        printlnErr("usage: search.zed <pattern> <files...>");
        2
    },
    pattern -> {
        files = m.args.slice(2, m.args.len);
        if files.len == 0 {
            printlnErr("no files specified");
            1
        } else {
            ignore_case = (m.env["IGNORE_CASE"] else #notFound -> @sentinel "0") == "1";
            base_flags = ["-n", "--color=never"];
            flags = if ignore_case then base_flags.push("-i") else base_flags;

            // Every element of `files` is passed verbatim to execve — spaces, `;`, `$(...)` cannot execute!
            match `rg`[...flags, "--", pattern, ...files] with exit: #capture {
                #spawnErr(e) -> {
                    printlnErr("failed to spawn rg: ${e}");
                    127
                },
                res -> {
                    print(res.stdout);
                    printErr(res.stderr);
                    res.code
                },
            }
        }
    },
};
```

---

### Example 3: Multi-Stage Pipelines with Explicit `stderr` Capture

In Bash, capturing `stderr` of an *intermediate* stage in a 3-stage pipeline without losing streaming or exit codes requires temporary FIFOs or messy file-descriptor gymnastics (`3>&1 1>&2 2>&3`). In Zed it is one readable expression:

**Bash (clumsy & drops intermediate stderr into temp files):**
```bash
#!/usr/bin/env bash
set -euo pipefail

tmp_rg_err=$(mktemp)
trap 'rm -f "$tmp_rg_err"' EXIT

summary=$(rg "WARN" src/ 2>"$tmp_rg_err" | sort | uniq -c 2>/dev/null)
rg_err=$(cat "$tmp_rg_err")

if [ -n "$rg_err" ]; then
    echo "rg warnings:" >&2
    echo "$rg_err" >&2
fi
echo "$summary"
```

**Zed (`zedsh` — zero temp files, streaming `O(1)` pipes):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int = match (
    `rg`["WARN", "src/"] with stderr: => rg_err
        | `sort` with stderr: m.stderr
        | `uniq`["-c"] with stderr: #drop
) {
    #exit(code:, stderr:, ..) -> {
        printlnErr("pipeline failed (exit ${int_to_dec(code)}): ${stderr}");
        code
    },
    #spawnErr(e) -> {
        printlnErr("spawn error: ${e}");
        127
    },
    summary -> {
        if rg_err != "" {
            printlnErr("rg warnings:\n" ++ rg_err);
        };
        println(summary);
        0
    },
};
```

---

### Example 4: Routing `stdout` and `stderr` to Files, Console, and Variables

**Bash:**
```bash
# Separate logs
./build.sh > out.log 2> err.log

# Append merged stdout+stderr
./build.sh &>> all.log

# Capture stdout into a variable while keeping stderr live on the terminal
version=$(git describe --tags --always)
```

**Zed (`zedsh`):**
```zed
// Separate log files (symmetric tuple routing — impossible to mix up `2>&1 >file` order!)
`./build.sh` => (fs["out.log"], fs["err.log"]) else #exit(code:, ..) -> return code;

// Append line-safe chronologically merged stdout+stderr to one log
`./build.sh` with stderr: #merge => fs["all.log"]::append else #exit(code:, ..) -> return code;

// Capture stdout into an immutable binding while streaming stderr live to the console
`git`["describe", "--tags", "--always"] => (raw_ver, m.stderr) else #_ -> ("unknown", ());
version = raw_ver.trim;
```

---

### Example 5: Handling Expected Non-Zero Exit Codes (`diff` / `git diff --quiet`)

**Bash (must temporarily disable `set -e`, risking bugs if forgotten):**
```bash
#!/usr/bin/env bash
set -euo pipefail

set +e
diff_out=$(diff -u "$1" "$2" 2>&1)
rc=$?
set -e

case "$rc" in
    0) echo "Files are identical." ;;
    1) echo "Differences found:"; echo "$diff_out" ;;
    *) echo "diff error (exit $rc): $diff_out" >&2; exit "$rc" ;;
esac
```

**Zed (`zedsh` — exhaustive match over exit codes, zero global mode toggling):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int = match (m.args[1], m.args[2]) {
    (#outOfBounds, _) -> {
        printlnErr("usage: compare.zed <file_a> <file_b>");
        2
    },
    (_, #outOfBounds) -> {
        printlnErr("usage: compare.zed <file_a> <file_b>");
        2
    },
    (a, b) -> match `diff`["-u", a, b] with stderr: #merge, exit: #capture {
        #spawnErr(e) -> {
            printlnErr("could not launch diff: ${e}");
            127
        },
        res -> match res.code {
            0 -> {
                println("Files are identical.");
                0
            },
            1 -> {
                println("Differences found:\n" ++ res.stdout);
                1
            },
            c -> {
                printlnErr("diff error (exit ${int_to_dec(c)}):\n" ++ res.stdout);
                c
            },
        },
    },
};
```

---

### Example 6: Log Analysis & Aggregation Without `awk`/`sed`/`cut`

Instead of chaining four external processes (`grep | awk | sort | uniq -c | sort -rn | head`), Zed handles structured text directly in compiled native speed with exact types — **and works today in `v0.9.0`**:

**Bash:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Count HTTP status codes in a space-delimited access log: "<ip> <method> <path> <status>"
awk '{ counts[$4]++ } END { for (k in counts) printf "%s %d\n", k, counts[k] }' access.log \
    | sort -k2,2nr
```

**Zed (`#!/usr/bin/env zedi` — pure Zed, runs directly today in `v0.9.0`):**
```zed
#!/usr/bin/env zedi

/// Tallies the 4th space-delimited column (HTTP status code) across all log lines.
count_statuses(log_text: Utf8String) -> Map(Utf8String, int) {
    lines = log_text.split("\n");
    loop i {
        initial .counts: Map(Utf8String, int) = Map();
        while i < lines.len;
        cols = lines[i].trim.split(" ");
        if cols.len >= 4 {
            status = cols[3];
            prev = counts.get(status) else #notFound -> @sentinel 0;
            counts' = counts.set(status, prev + 1);
        };
    }.counts
} test {
    "10.0.0.1 GET / 200\n10.0.0.2 GET /x 404\n10.0.0.3 GET / 200\n" -> {
        "200" -> 2,
        "404" -> 1,
    },
}

main(m: MainArgs) {
    sample = "10.0.0.1 GET / 200\n10.0.0.2 GET /x 404\n10.0.0.3 GET / 200\n";
    tally = count_statuses(sample);
    ks = tally.keys;
    lines = loop i {
        initial .out: [Utf8String] = [];
        while i < ks.len;
        k = ks[i];
        n = tally.get(k) else #notFound -> @sentinel 0;
        out' = out.push("${k}: ${int_to_dec(n)}");
    }.out;
    m.stdout <- lines.concat("\n") ++ "\n";
}
```

In `zedsh`, feeding a real file into `count_statuses` is simply `fs["access.log"] | count_statuses | show` — rendering a clean formatted table directly in your terminal!

---

### Example 7: Safe Batch File Renaming (No `find -print0 | xargs -0`)

**Bash (notoriously error-prone with spaces, quotes, or newlines in filenames):**
```bash
#!/usr/bin/env bash
set -euo pipefail

shopt -s nullglob
for f in *.jpeg; do
    base="${f%.jpeg}"
    mv -- "$f" "${base}.jpg"
done
```

**Zed (`zedsh` — pure `rename_jpeg` verified with `zedc test`):**
```zed
#!/usr/bin/env zedsh

/// Computes the `.jpg` target path for any `.jpeg` filename.
rename_jpeg(path: Utf8String) -> Utf8String = if path.byte_len >= 5
    && path.slice(path.byte_len - 5, path.byte_len) == ".jpeg" {
    path.slice(0, path.byte_len - 5) ++ ".jpg"
} else { path } test {
    "holiday photo.jpeg" -> "holiday photo.jpg",
    "notes.txt" -> "notes.txt",
}

main(m: MainArgs) -> int {
    files = fs::glob("*.jpeg");
    loop i {
        initial .failed = 0;
        while i < files.len;
        src = files[i];
        dst = rename_jpeg(src);
        match `mv`["--", src, dst] with stderr: m.stderr {
            #exit(..) -> {
                printlnErr("failed to rename: ${src} -> ${dst}");
                failed' = failed + 1;
            },
            #spawnErr(_) -> {
                printlnErr("could not spawn mv for: ${src}");
                failed' = failed + 1;
            },
            _ -> {},
        };
    }.failed
}
```

---

### Example 8: Replacing `jq` / CSV Pipelines with Typed Parsing

**Bash (`jq` + shell loop — breaks silently if a field is missing or renamed):**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Extract names of services whose latency_ms > 200 from services.csv ("name,latency_ms")
tail -n +2 services.csv | awk -F, '$2 > 200 { print $1 ": " $2 "ms" }'
```

**Zed (`#!/usr/bin/env zedi` — verified with `zedc check --deny-warnings`, `zedc test`, and `zedi` today):**
```zed
#!/usr/bin/env zedi

struct ServiceRow { name: Utf8String, latency_ms: int }

/// Parses a non-negative base-10 integer string.
parse_uint(s: Utf8String) -> int[0..] | #badInt {
    if s.byte_len == 0 { #badInt } else {
        st = loop i {
            initial .acc = 0;
            initial .ok = true;
            while i < s.byte_len && ok;
            b = s.byte_at(i);
            if b >= 48 && b <= 57 {
                acc' = acc * 10 + (b - 48);
            } else {
                ok' = false;
            };
        };
        n = st.acc;
        if st.ok && n >= 0 then n else #badInt
    }
} test { "250" -> 250, "0" -> 0, "nope" -> #badInt }

/// Filters CSV rows (`name,latency_ms`) slower than `threshold_ms`.
slow_services(csv: Utf8String, threshold_ms: int) -> [ServiceRow] {
    lines = csv.split("\n");
    loop i {
        initial .out: [ServiceRow] = [];
        while i < lines.len;
        if i > 0 {
            cols = lines[i].trim.split(",");
            if cols.len >= 2 {
                ms = parse_uint(cols[1].trim) else #badInt -> @sentinel -1;
                if ms > threshold_ms {
                    out' = out.push(ServiceRow(name: cols[0].trim, latency_ms: ms));
                };
            };
        };
    }.out
} test {
    ("name,latency_ms\nauth,45\nsearch,320\n", 200) -> [ServiceRow(name: "search", latency_ms: 320)],
}

main(m: MainArgs) {
    rows = slow_services("name,latency_ms\nauth,45\nsearch,320\n", 200);
    lines = loop i {
        initial .out: [Utf8String] = [];
        while i < rows.len;
        r = rows[i];
        out' = out.push("${r.name}: ${int_to_dec(r.latency_ms)}ms");
    }.out;
    m.stdout <- lines.concat("\n") ++ "\n";
}
```

---

### Example 9: Parallel Fan-Out & Named Resource Locks (Replacing `xargs -P` & `flock`)

**Bash (background jobs + PID tracking + manual `flock` lockfiles):**
```bash
#!/usr/bin/env bash
set -euo pipefail

tmp1=$(mktemp); tmp2=$(mktemp)
trap 'rm -f "$tmp1" "$tmp2"' EXIT

rg "TODO" src/ > "$tmp1" &
pid1=$!
rg "TODO" tests/ > "$tmp2" &
pid2=$!
wait "$pid1"; wait "$pid2"

cat "$tmp1" "$tmp2"

# Mutually exclusive GPU benchmark via flock
flock /tmp/gpu0.lock ./bench_gpu --iters 100
```

**Zed (`zedsh` — deterministic parallel `&&&` and compiler-checked `@serial` locks):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int {
    // Run both read-only searches concurrently in parallel (`&&&`), zero temp files, deterministic order!
    (src_hits, test_hits) =
        (@readOnly `rg`["TODO", "src/"] with stderr: #drop, exit: #capture)
        &&& (@readOnly `rg`["TODO", "tests/"] with stderr: #drop, exit: #capture);

    match (src_hits, test_hits) {
        (#spawnErr(e), _) -> { printlnErr("rg error: ${e}"); 127 },
        (_, #spawnErr(e)) -> { printlnErr("rg error: ${e}"); 127 },
        (a, b) -> {
            print(a.stdout);
            print(b.stdout);
            // Idempotent directory setup + mutually exclusive named GPU lock (no lockfile!)
            match @idempotent `mkdir`["-p", "out/gpu"] with stderr: m.stderr {
                #exit(code:, ..) -> code,
                #spawnErr(_) -> 127,
                _ -> match @serial(lock: "gpu0") `./bench_gpu`["--iters", "100"] with stderr: m.stderr {
                    #exit(code:, ..) -> code,
                    #spawnErr(_) -> 127,
                    gpu_out -> {
                        gpu_out => fs["out/gpu/latest.txt"];
                        0
                    },
                },
            }
        },
    }
}
```

---

### Example 10: Timeouts, Working Directories & Environment Overrides

**Bash:**
```bash
#!/usr/bin/env bash
set -euo pipefail

(
    cd services/api
    LOG_LEVEL=debug API_PORT=8080 timeout 30s ./run_smoke_tests.sh
)
```

**Zed (`zedsh` — scoped `with cwd:`, `env:`, and physical-unit `timeout: 30s`):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int {
    test_env = { ...m.env, "LOG_LEVEL" -> "debug", "API_PORT" -> "8080" };
    match `./run_smoke_tests.sh` with cwd: "services/api", env: test_env, timeout: 30s {
        #timeout -> {
            printlnErr("smoke tests timed out after 30s");
            124
        },
        #exit(code:, stderr:, ..) -> {
            printlnErr("smoke tests failed (exit ${int_to_dec(code)}):\n" ++ stderr);
            code
        },
        #spawnErr(e) -> {
            printlnErr("spawn failed: ${e}");
            127
        },
        (out, err) -> {
            print(out);
            printErr(err);
            0
        },
    }
}
```

---

### Example 11: Binary Data Without NUL-Byte Corruption (`with bytes: true`)

Bash command substitution `$(...)` **silently strips NUL (`\0`) bytes** and trailing newlines, corrupting compressed archives, protobufs, or cryptographic digests. Zed handles binary streams natively as `Bytes`:

**Bash (broken if you try `data=$(gzip -c file)` — must use temp files):**
```bash
#!/usr/bin/env bash
set -euo pipefail

tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT
gzip -c payload.bin > "$tmp"
sha256sum "$tmp"
```

**Zed (`zedsh` — exact `Bytes`, zero NUL truncation, zero temp files):**
```zed
#!/usr/bin/env zedsh

main(m: MainArgs) -> int = match (fs["payload.bin"] | `gzip`["-c"] with bytes: true, stderr: m.stderr) {
    #exit(code:, ..) -> {
        printlnErr("gzip failed (exit ${int_to_dec(code)})");
        code
    },
    #spawnErr(e) -> {
        printlnErr("could not spawn gzip: ${e}");
        127
    },
    gz_bytes -> {
        println("Compressed size: ${int_to_dec(gz_bytes.len)} bytes");
        gz_bytes => fs["payload.bin.gz"];
        0
    },
};
```

---

### Example 12: Complete Production Release-Check Script (Pure Logic + Shell Edges)

One of the biggest advantages of writing scripts in Zed instead of Bash is that you can keep all decision logic **100% pure and unit-tested with `zedc test`**, while keeping OS commands cleanly isolated at the `main` boundary:

**Bash (`release_check.sh` — hard to unit-test without mocking `git` and `curl`):**
```bash
#!/usr/bin/env bash
set -euo pipefail

tag="${1:?usage: release_check.sh vX.Y.Z}"
if ! [[ "$tag" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    echo "invalid semver tag: $tag" >&2
    exit 2
fi

if [ -n "$(git status --porcelain)" ]; then
    echo "working tree is dirty" >&2
    exit 1
fi

sha=$(git rev-parse --short HEAD)
mkdir -p dist
echo "tag=$tag sha=$sha" > "dist/release-${tag}.txt"
echo "Release $tag ($sha) verified."
```

**Zed (`release_check.zed` — pure validator verified with `zedc test`, runnable with `zedsh`):**
```zed
#!/usr/bin/env zedsh

/// Returns `true` iff [s] consists solely of one or more ASCII digits.
is_digits(s: Utf8String) -> bool = s.byte_len > 0 && loop i {
    initial .ok = true;
    while i < s.byte_len && ok;
    b = s.byte_at(i);
    ok' = b >= 48 && b <= 57;
}.ok;

/// Validates a `vMAJOR.MINOR.PATCH` release tag (100% pure & unit-tested!).
is_valid_release_tag(tag: Utf8String) -> bool {
    if tag.byte_len < 6 || tag.slice(0, 1) != "v" { false } else {
        parts = tag.slice(1, tag.byte_len).split(".");
        parts.len == 3 && is_digits(parts[0]) && is_digits(parts[1]) && is_digits(parts[2])
    }
} test {
    "v0.9.0" -> true,
    "v1.12.3" -> true,
    "0.9.0" -> false,
    "v1.2" -> false,
    "v1.2.x" -> false,
}

main(m: MainArgs) -> int = match m.args[1] {
    #outOfBounds -> {
        printlnErr("usage: release_check.zed vX.Y.Z");
        2
    },
    tag -> if !is_valid_release_tag(tag) {
        printlnErr("invalid semver tag: ${tag}");
        2
    } else {
        (dirty, sha) =
            (@readOnly `git`["status", "--porcelain"] with stderr: m.stderr)
            &&& (@readOnly `git`["rev-parse", "--short", "HEAD"] with stderr: m.stderr);

        match (dirty, sha) {
            (#exit(code:, ..), _) -> { printlnErr("git status failed"); code },
            (_, #exit(code:, ..)) -> { printlnErr("git rev-parse failed"); code },
            (#spawnErr(_), _) -> { printlnErr("git not found"); 127 },
            (_, #spawnErr(_)) -> { printlnErr("git not found"); 127 },
            (status_txt, raw_sha) -> if status_txt.trim != "" {
                printlnErr("working tree is dirty:\n" ++ status_txt);
                1
            } else {
                head_sha = raw_sha.trim;
                match @idempotent `mkdir`["-p", "dist"] with stderr: m.stderr {
                    #exit(code:, ..) -> code,
                    #spawnErr(_) -> 127,
                    _ -> {
                        "tag=${tag} sha=${head_sha}\n" => fs["dist/release-${tag}.txt"];
                        println("Release ${tag} (${head_sha}) verified.");
                        0
                    },
                }
            },
        }
    },
};
```

Check and test it **before** running a single git or filesystem command:
```bash
zedc check --deny-warnings release_check.zed
zedc test release_check.zed
./release_check.zed v0.9.1
```

---

## 6. Stdio Helpers (`print*`) and Structured `show(...)`

In `zedi`, `zedsh`, and `main(m: MainArgs)` scripts, four prelude helpers wrap `m.stdout` / `m.stderr` cleanly:

| Helper | Equivalent | Notes |
| --- | --- | --- |
| `print(s)` | `m.stdout <- s;` | No trailing newline |
| `println(s)` | `m.stdout <- s ++ "\n";` | Appends `\n` |
| `printErr(s)` | `m.stderr <- s;` | Writes to `stderr` |
| `printlnErr(s)` | `m.stderr <- s ++ "\n";` | Writes to `stderr` with `\n` |

All four require `port(Stdio)`, so `@pure` and `@cryptosafe` functions remain strictly side-effect-free.

### Structured Output with `show(value)`

In interactive `zedsh` sessions and the browser playground ([zedpl.org](https://zedpl.org/)), `show(value)` renders structured Zed values as rich tables instead of flat text:
- **`Map(K, V)` and `BiMap(K, V)`:** 2-column key/value tables (with `↔` for bijective maps).
- **Nested maps (`Map(K1, Map(K2, V))`):** Grouped 2D tables with automatic `rowspan` / `colspan` headers.
- **Arrays of structs/records (`[ServiceRow]`):** Multi-column tables with field names as column headers.
- **`Set(T)` and `IntervalSet`:** Compact sorted collections with cardinality headers.

---

## 7. Related Guides

- **[Command-Line Options](Command-Line-Options)** — Full switch & environment-variable reference for `zedc`, `zedi`, and `zedsh`.
- **[Language Guide](Language-Guide)** — Core Zed syntax (`DotAssign`, loops, `else` error handling, `@sentinel`, maps, grammars).
- **[Tooling & MCP](Tooling-and-MCP)** — `zedc mcp install`, AST search (`zedc query --ast-match`), LSP, VOPR simulation, and profiling.
- **[INSTALL.md](https://github.com/ZedPL/zedc/blob/main/INSTALL.md)** — Installing `zedc`, `zedi`, and `zedsh` on Linux, macOS, and Windows.
