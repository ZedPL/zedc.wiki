Zed is a general-purpose programming language built on one idea: a program's source code directly gives its data dependency graph. A value can be read only after it is complete, and computation is ordered only by one value's use of another. That rule lets the compiler run a program on many cores without the programmer writing any threads or locks, release memory without a tracing garbage collector, and, by default, give bit-identical results at any core count.

The rest of the language aims to rule out common programming mistakes at compile time, without requiring the programmer to write proofs, using a small syntax that reads like ordinary code. This page summarizes the ideas that set Zed apart, one per section, starting with those a newcomer meets first. Zed is still in development and not yet ready for use, so this page describes its design and notes the features planned for after the first release.

## Contents

- [Solving the multicore dilemma](#solving-the-multicore-dilemma) - Because the source code gives the dependency graph, the compiler parallelizes the program without threads or locks and manages its memory without a tracing garbage collector.
- [Failure is a value](#failure-is-a-value) - Every way an operation can fail is a named value in its result type that the program must handle or pass along, so Zed has no null and no exceptions.
- [Numbers that never overflow or round in silence](#numbers-that-never-overflow-or-round-in-silence) - Integers have no fixed width, the compiler chooses each integer's machine representation from its range, and no number is converted implicitly.
- [Every collection is a map](#every-collection-is-a-map) - Arrays, key-value maps, lists, the lines of a file and loop histories are all mappings from keys to values, read and composed the same way.
- [Remapping never merges values in silence](#remapping-never-merges-values-in-silence) - A change of keys that could put two values on the same key is a compile error unless the program says how to combine them or allows `#collision` in the result type.
- [Reductions run in parallel by their algebra](#reductions-run-in-parallel-by-their-algebra) - The checker tries to prove algebraic laws for each combining operator so the compiler knows how to split a reduction across cores.
- [The same floating-point bits on every machine](#the-same-floating-point-bits-on-every-machine) - By default, floating-point reductions give bit-identical results at any core count.
- [Loops are values](#loops-are-values) - A loop describes one step, and the whole loop is a value holding its final state and its history.
- [Types are sets of values](#types-are-sets-of-values) - Types are sets of values, combined with union, intersection and difference, and the compiler narrows them with set operations.
- [Units of measure](#units-of-measure) - Physical units are checked at compile time, including conversions, temperatures and distinct kinds of quantity such as torque and energy.
- [Facets](#facets) - Units, taint, order and similar properties attach to ordinary types instead of forming separate type systems.
- [The checker never runs your code](#the-checker-never-runs-your-code) - The checker uses fixed procedures that never run the program, and every check ends as proved, refuted with a counterexample, or undecided.
- [Laws and proofs](#laws-and-proofs) - Programs can state algebraic laws, which the checker proves, refutes with a counterexample, or verifies from a written proof.
- [Cost is part of the type](#cost-is-part-of-the-type) - Where it can, the compiler derives each function's cost from the sizes of its inputs, and it checks any bound the program declares.
- [Partial evaluation replaces macros](#partial-evaluation-replaces-macros) - The evaluator that runs the program also computes whatever is known at build time, replacing macros, templates and separate compile-time languages.
- [Ports are the only outside world](#ports-are-the-only-outside-world) - Files, clocks, databases and other programs are reached only through ports, so everything else is pure and a test can replace any port.
- [Incremental and live programs](#incremental-and-live-programs) - When an input changes, only its dependents are recomputed, and every value can be traced back to the inputs that produced it.
- [Secrets and untrusted input](#secrets-and-untrusted-input) - Taint is tracked through every flow, and code marked as handling secrets is checked to ensure that its branches and memory accesses do not depend on secret values.
- [Calling foreign code](#calling-foreign-code) - At a call into C, a null or misaligned pointer has a defined result, and a foreign library can run in its own process or sandbox.
- [Error messages that show the fix](#error-messages-that-show-the-fix) - Each error names its cause, shows how it reached the site, and offers fixes written as code that the checker has accepted.
- [Tests in the language](#tests-in-the-language) - Tables of inputs and outputs sit next to the code they test, and a test can replace any port.
- [Grammars](#grammars) - One grammar on a struct gives both its parser and its printer; printing and then parsing gives back the same value.
- [Symbolic math and differentiation](#symbolic-math-and-differentiation) - Planned: functions can be read as symbolic expressions to expand and differentiate.
- [What Zed leaves out](#what-zed-leaves-out) - Zed has no classes, no dependent types, no effect annotations and no fixed lazy or strict evaluation.
- [Targets](#targets) - Version 1 targets multicore CPUs and WebAssembly; GPUs, clusters and hardware synthesis come later.

## Solving the multicore dilemma

Most languages let a program read the *current* value of a variable, so which write a read sees can depend on execution order and timing, and the program's true data dependencies are in general known only when it runs. Zed removes that one ability. Every name holds one value, every value inside a loop is named by its step, and several values pushed to one place are combined by a declared operation. The program text then gives its dependency graph directly: a directed acyclic graph (DAG) of values, with each step of a loop as its own set of nodes, whose paths define a partial order. Values with no path between them can be computed in parallel, and because the graph is acyclic, reference counting releases a value as soon as its last reader is done, with no tracing garbage collector. Data races cannot be written, and a program can block only on the outside world. See [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) for the full argument.

## Failure is a value

An operation that can fail shows this in its result type with an *atom*, a named value such as `#divByZero` or `#outOfBounds`. Integer division has the type

```zed
(div) : ((int, int \ 0) -> int) & ((int, 0) -> #divByZero)
```

so dividing by an `int` whose type excludes 0 gives an `int`, and dividing by one whose type may include 0 has `#divByZero` in its result type. Reading `a[i]` has `#outOfBounds` as a possible result unless the checker proves that `i` is in range. An atom is ordinary data: the program either handles it with `else` or `match`, or returns it, keeping it in the result's type. In `port = parse(text)?.server?.port else 8080;`, `?.` reads nested fields and passes any failure along the chain, and `else` falls back to 8080 if any step fails.

Zed has no null and no exceptions to throw or forget to catch. An operation that can *only* fail, such as a division whose divisor is always 0, is a compile error. Where the checker cannot prove that an invariant holds, the result includes the atom `#bug`: every build warns at each site where `#bug` may occur, and `zedc build --strict` rejects each such site.

## Numbers that never overflow or round in silence

An `int` has no fixed width and cannot overflow. Its type carries the range of values it can hold, and the compiler chooses the machine representation from that range: `int[0..=255] + int[0..=255]` has type `int[0..=510]` and is stored in 16 bits. Exact rationals (`rat`) have no size limit either.

No number is converted to another type implicitly. `x: f64 = 9007199254740993;` is rejected because `f64` cannot represent that integer exactly. `1 / 2` is rejected too, because `/` is not integer division and nothing says whether the result is a float or an exact rational; the error lists fixes, such as `1r / 2` for the exact rational one-half. A floating-point result that may have been rounded carries the `inexact()` facet (see [Facets](#facets)), so a function can refuse rounded input:

```zed
c = 0.5f64 + 0.25f64;                   // 0.75, no fact: both are binary fractions and the sum is exact
d = 0.1f64 + 0.2f64;                    // 0.30000000000000004 with inexact()
twice(x: f64 with inexact(false)) = x * 2.0;
// u = twice(d);                        // ✗ Rounded value at a parameter that refuses it: d is rounded at 0.1f64 and at +
```

## Every collection is a map

An array, a key-value map, a list, the lines of a file and the history of a loop are all the same kind of value: a mapping from keys to values. A list of `n` numbers maps `int[0..<n]` to its elements, and a partial map (defined only for some keys) has type `K ->? V`. Indexing applies the map to a key, so a function can be indexed like a map and a map can be composed like a function. Grouping, joining, sorting and reducing are operations on maps, and they work the same way on every kind of collection.

## Remapping never merges values in silence

Changing the keys of a collection can put two values on the same key. In many systems, the last write wins, or the program fails at run time with a duplicate-key error. In Zed, that is a compile error unless the program says how to combine the values or allows `#collision` in the result type. If `revenue` holds a value for each region, day and product (`sku`), then

```zed
// daily = revenue as (region -> day -> sku -> r) into (region -> day -> r);   // ✗ Collision: two skus land on one keypath
daily = revenue as (region -> day -> sku -> r) into (region -> day -> sku >< (+) -> r);
```

the first line is rejected, because each region and day pair holds one value per product, and the second sums those values across products with `><`, the reduce operator. A change of keys that the checker can prove one-to-one needs no reducer: `byLower = words into (w.lower -> i -> w);` keeps each word's original index `i` as its inner key, so two words with the same lowercase form stay distinct. A change of keys the checker cannot prove one-to-one is rejected unless it names a reducer or the result type allows `#collision`. Because a reduction is the only place where Zed merges values, two writes to the same key cannot cause a data race.

## Reductions run in parallel by their algebra

`xs >< (+)` reduces `xs` with `+`. The checker tries to prove the operator's laws, such as associativity, commutativity and an identity element, with no annotation from the programmer, and the compiler uses the proved laws to split the reduction into a tree across cores. A user's own operator gets the same treatment: if the checker proves it associative, its reduction runs in parallel. An operator that fails a law the reduction needs is rejected with a counterexample: `xs >< ((a, b) -> a - b)` is rejected at the values `(0, 0, 1)`. Even a left-to-right fold that keeps a running state, such as `xs.foldl((0, 0), ((s, b), x) -> (s + x, max(b, s + x)))`, can run in parallel, because its step can be written as a matrix product over the `(max, +)` semiring, and matrix products are associative.

## The same floating-point bits on every machine

Floating-point addition is not associative, so a parallel sum split differently on 8 cores and on 16 can give different results. By default, every floating-point reduction in Zed uses a canonical tree whose shape depends only on the number of values, so the result is bit-identical at any core count. The compiler never fuses a multiply and an add into a single rounding unless the program writes `fma`, and elementary functions such as `exp` and `sin` are correctly rounded. The program can choose `compensated` summation for more accuracy at about 1.5 times the cost, or `unordered` for speed, in which case the type records that the result may vary.

## Loops are values

A loop describes one step. `x` is a value in the current step, and `x'` is its value in the next:

```zed
sim = loop {
  initial pos = p0;
  initial vel = v0;
  pos' = pos + vel * dt;
  vel' = vel + a(pos) * dt;
  until pos'.x > bound;
};
```

The loop as a whole is a value: `sim.pos` is the final position, `sim::frames` is the history of every step, and `sim::len` is the number of steps. The compiler infers how much history the program reads and keeps only that, so when nothing reads `sim::frames` and the body reads only the current and next step of each variable, the loop stores only those two steps. At step `i`, the body can also read `x[i-k]`, the value of `x` from `k` steps earlier.

## Types are sets of values

A type is a set of values. Types combine with union `|`, intersection `&` and difference `\`, and one type is a subtype of another when every value of the first belongs to the second. There is no class hierarchy. A condition in an `if` or a `match` narrows types with set operations, and a `match` that misses a case is rejected with an example of an unhandled value. A struct can state a law that its values must satisfy:

```zed
struct Span { lo: int, hi: int, law ordered() = lo <= hi }
```

Values of recursive types are folded with `.fold`, which passes the folding function each node together with the folded results of its children.

## Units of measure

A value can carry a unit of measure, and the checker ensures units match. Units are derived through arithmetic, and a function written without units, such as `sq(x) = x * x`, works with any unit, taking a value in `u` to one in `u²`. Conversion factors are exact, and kinds of quantity such as torque and energy stay distinct even though both are measured in newton-meters. Temperature readings are handled as points on a scale, not as differences:

```zed
noon = 20.0f64 with units("°C");
morning = 12.5f64 with units("degC");
rise = noon - morning;                       // 7.5 with units("K")
absolute = noon.to("K");                     // 293.15 with units("K")
// both = morning + noon;                    // ✗ No `+` of two point readings
```

Values in different units of the same kind of quantity can be compared, so 7 bits is less than 1 byte.

## Facets

Units are one *facet*, a property attached to a value's type. Others include taint (whether a value came from untrusted input or holds a secret), order (how the values of a key type are sorted, for example, in descending order), and `inexact` (whether a floating-point value may have been rounded). Facets are checked by one mechanism instead of separate type systems. Dropping a facet must be explicit, and the compiler checks it:

```zed
n = 1200 with units("m");
label = "${n}";                              // "1200 m"
column = "${n without units("m")}";          // "1200"
```

## The checker never runs your code

Zed is Turing-complete, so no checker can decide every semantic property of every program. Zed's checker uses fixed procedures of its own and never runs the program's code to find out what it does. Each check ends in one of three outcomes: proved, refuted with a counterexample, or undecided. An undecided check is never treated as proved: an index not proved to be in range keeps `#outOfBounds` in its type, and the program must handle it. Verdicts do not depend on timing, the machine or declaration order.

Every build also warns about the definitions it cannot prove to terminate and those with no proven memory bound. `zedc build --total` rejects any definition not proved to terminate. A `?` in place of an expression marks a hole: every build rejects a program containing one and reports the expected type and the names in scope.

## Laws and proofs

A program can state a law:

```zed
law addComm(a: int, b: int) = a + b == b + a;
```

The checker tries to prove the law by exhaustive checking on small types, rewriting and induction. When it refutes the law, the build fails with a counterexample: associativity of `f64` addition is refuted at 0.1, 0.2 and 0.3. Where the checker cannot find a proof, the programmer can write one as a chain of equal expressions, verified by a small proof checker:

```zed
law square(ring: CommRing(T), a: T, b: T) = (a + b) * (a + b) == a * a + 2 * a * b + b * b
proof {
  (a + b) * (a + b)
    == (a + b) * a + (a + b) * b
    == a * a + b * a + (a * b + b * b)
    == a * a + 2 * a * b + b * b
}
```

Interfaces such as `CommRing` can include laws that every implementation of the interface must satisfy. The optimizer uses the program's proved laws as rewrite rules.

## Cost is part of the type

Where it can, the compiler derives each function's cost in terms of its input sizes, readable as `f::cost`. A program can declare a bound with `@cost`, and the build fails if the derived cost exceeds it or cannot be bounded: `@cost(O(n))` on a function with a nested loop over `0..<n` is rejected, with a message that shows the inner loop and offers `@cost(O(n ^ 2))`. `@equivalent` before an `if` that chooses between two implementations by input size states that both give the same output, and the checker tries to prove it. `@memoized` asks the compiler to cache a function's results by argument, and the build fails if the function's result could differ between two calls with the same arguments, for example because it reads a port.

## Partial evaluation replaces macros

An expression whose inputs are all known at build time is evaluated then, by the same evaluator that runs the program. Constants, specialized code, serializers and code that inspects types (`T::shape`) all come from this one mechanism, so Zed has no macros, templates or separate compile-time language. An evaluation that exceeds the build's budgets is left until run time, when it gives the same value. This evaluator is separate from the checker, which never runs the program's code. A program can also compile code at run time with `compile`.

## Ports are the only outside world

A program reaches the outside world only through *ports*: files, standard streams, clocks, sockets, databases and other programs. Everything else is pure. A program starts at `main`, which receives its ports:

```zed
main(m: MainArgs) {
  m.stdout <- "Hello, world!";
}
```

Writes to the same port must commute or be ordered by the program, so output does not depend on scheduling. A test can replace a port with a value, so code that reads the clock can be tested with a function that returns a fixed time:

```zed
late(positional deadline: Instant) -> bool = now().s > deadline.s
  test with now = () -> Instant(s: 3600r) { Instant(s: 3599r) -> true, Instant(s: 3600r) -> false }
```

A database table can be a typed map whose type comes from its SQL schema, and a stream can be decoded by codecs whose round-trip laws are checked: `events = m.stdin::bytes.via(utf8Text().then(json(Event)));`. Only a port's queue can be given a bound or make its writer wait, as in `input = m.stdin with bound(256, overflow: #block);`; the compiler sizes every queue inside the program from the dependency graph, and a program whose dependency graph it cannot determine does not compile. Child processes run without a shell and never outlive the program.

## Incremental and live programs

No value is ever overwritten, so when an input changes, only the values that depend on it are recomputed, and the result is the same as recomputing everything. A user interface, a spreadsheet and a build system are ordinary Zed programs that update as their inputs change. Every value has a *keypath* (the input, step and element that produced it), so a program can trace any value back to where it came from, and a debugger can step backward in time. Tools for editing a running program are planned.

## Secrets and untrusted input

A value from an untrusted input carries a taint facet, which follows the value through every computation, including implicit flows through a branch on the value, until it passes through a declared sanitizer. Code marked `@cryptosafe(#secret)` is checked, down to the machine code, to ensure that its branches and memory accesses do not depend on its secret values, and it wipes those secrets from memory when it returns. A secret is marked by its type:

```zed
type SecretByte = u8 with taint(#secret);
```

## Calling foreign code

At Zed's boundary with C, a misaligned pointer stops the program with a fixed exit status, and a null pointer where the type allows none gives `#invalid`. What no read can check, such as the layout of a foreign struct, is part of the foreign declaration's stated assumptions, which the build lists. An argument is lent to C only for the call unless its declaration says that C keeps it. A pointer that C returns is copied unless its type names the function that releases it. The floating-point environment is restored after the call returns. A foreign library can run in a separate process (`isolate: true`), turning a crash in the library into a value such as `#signal`, and can be confined by an operating-system sandbox with `restrict`. Zed code can also be exported to C with a generated header.

## Error messages that show the fix

An error names its cause, shows each step by which the cause reached the site, and offers fixes written as code, each checked to be accepted at that site. Types in messages are printed in Zed syntax:

```
error: A decimal literal is never an `int`: `x : int * 2.0`. Try `twice(x: int) = x * 2` instead.
```

## Tests in the language

A table of inputs and outputs can follow a function:

```zed
double(positional x) = x * 2  test { 0 -> 0, 2 -> 4 }
```

Any port can be replaced in a test. `zedc cover` reports each branch as reached (with an example input), unreachable or undecided.

## Grammars

One grammar declaration on a struct gives both a parser and a printer for it, and printing a value and then parsing the text gives back the same value. This requires the text printed by each alternative to parse back to that alternative. The checker verifies this where it can, and the build reports where the checker cannot.

## Symbolic math and differentiation

A planned feature lets a program read a function as its source expression and manipulate it symbolically:

```zed
p = ((x: rat) -> (x + 1r)^2)::source;
e = expand(p);
d = derivative(p);
```

Automatic differentiation, with `gradient`, is also planned, and a function with a corner gives `#notDifferentiable` at that point.

## What Zed leaves out

Zed is not object-oriented: it has structs and interfaces, and method-call syntax is shorthand for a function call. It has no dependent types and no effect annotations: ports take the place of effect annotations, and the checker computes what it needs, so the programmer writes a proof only where the checker cannot find one. It is neither lazy nor strict by default: the compiler chooses the evaluation order from the dependency graph. Although category theory shapes the compiler's internals, programs are written in ordinary syntax.

## Targets

Version 1 targets native code for multicore CPUs and WebAssembly; the first release runs on Linux x86-64. The compiler's intermediate representation is designed to carry what GPUs, clusters and synthesized hardware need, but those targets will be implemented later. Microcontroller support is also planned.
