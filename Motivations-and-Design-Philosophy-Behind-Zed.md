Zed is a general-purpose programming language built on one idea: a program's source code directly gives its data dependency graph. A value can be read only after it is complete, and the only thing that orders computation is one value's use of another. That rule lets the compiler run a program on many cores without you writing any threads or locks. It lets the compiler release memory without a tracing garbage collector. And it lets the compiler give, by default, bit-identical results at any core count.

The rest of the language rules out common programming mistakes at compile time, with no proofs required, in a small syntax that reads like ordinary code. Nothing happens that the source does not show: a program cannot define or overload an operator, and the one implicit conversion is of a unit, where a parameter declares the unit it takes. The smallest program is already typed, parallel, memory-managed and deterministic with nothing written for it. Everything you add beyond that, such as written types, laws, units, proofs and placement, is an optional layer that can reject a program, accept it or speed it up, and never changes what it computes except where the change shows in a type. Under that syntax, every value is a morphism, a map from keys to values, and the compiler uses the algebra of those maps to check and optimize the program. This page summarizes the ideas that set Zed apart, one per section. The ideas that change everyday programming the most, and that are newest, come first; the more specialized ones come later.

## Contents

- [Solving the multicore dilemma](#solving-the-multicore-dilemma) - Because the source code gives the dependency graph, the compiler parallelizes the program without threads or locks and manages its memory without a tracing garbage collector.
- [Everything is a morphism](#everything-is-a-morphism) - Arrays, maps, sets, structs, blocks, functions, loops, streams and the program itself are all maps from keys to values, read and combined the same way.
- [Failure is a value](#failure-is-a-value) - Every way an operation can fail is a named value in its result type that the program must handle or pass along, so Zed has no null and no exceptions.
- [What the checker proves on every build](#what-the-checker-proves-on-every-build) - With no annotations, the checker proves failure handling, ranges, preconditions, collisions, ending, memory bounds and cost, and reports what it could not prove.
- [Numbers that never overflow or round in silence](#numbers-that-never-overflow-or-round-in-silence) - Integers have no fixed width, the compiler chooses each integer's machine representation from its range, and no number is converted implicitly.
- [Error messages that show the fix](#error-messages-that-show-the-fix) - Each error names its cause, shows how it reached the site, and offers fixes written as code that the checker has accepted.
- [Ports are the only outside world](#ports-are-the-only-outside-world) - Files, clocks, databases and other programs are reached only through ports, so everything else is pure and a test can replace any port.
- [Incremental and live programs](#incremental-and-live-programs) - When an input or the source changes, only its dependents are recomputed, and every value can be traced back to the inputs that produced it.
- [Remapping never merges values in silence](#remapping-never-merges-values-in-silence) - A change of keys that could put two values on the same key is a compile error unless the program keeps the key that tells them apart, drops the values, or says how to combine them.
- [Loops are values](#loops-are-values) - A loop describes one step, and the whole loop is a value holding its final state and its history.
- [Cost is part of the type](#cost-is-part-of-the-type) - Where it can, the compiler derives each function's cost from the sizes of its inputs, and it checks any bound the program declares.
- [Laws, invariants and proofs](#laws-invariants-and-proofs) - A program states properties for all inputs, and the checker proves them by a fixed sequence of methods, from evaluation to induction to a checked proof.
- [Tests in the language](#tests-in-the-language) - Tables of inputs and outputs sit next to the code they test, a test can replace any port, and mutation testing shows what the tests and laws miss.
- [Reductions run in parallel by their algebra](#reductions-run-in-parallel-by-their-algebra) - The checker proves algebraic laws for each combining operator so the compiler knows how to split a reduction across cores.
- [Algebra under the syntax](#algebra-under-the-syntax) - Category theory and abstract algebra shape the compiler's rules and optimizations, while programs never name them.
- [Units of measure](#units-of-measure) - Physical units are checked at compile time, including conversions, temperatures and distinct kinds of quantity such as torque and energy.
- [The same floating-point bits on every machine](#the-same-floating-point-bits-on-every-machine) - By default, floating-point reductions give bit-identical results at any core count.
- [Facets](#facets) - Units, taint, order and similar properties attach to ordinary types instead of forming separate type systems.
- [Secrets and untrusted input](#secrets-and-untrusted-input) - Taint is tracked through every flow, and code marked as handling secrets is checked to ensure that its branches and memory accesses do not depend on secret values.
- [Types are sets of values](#types-are-sets-of-values) - Types are sets of values, combined with union, intersection and difference, and the compiler narrows them with set operations.
- [Partial evaluation replaces macros](#partial-evaluation-replaces-macros) - The evaluator that runs the program also computes whatever is known at build time, replacing macros, templates and separate compile-time languages.
- [Calling foreign code](#calling-foreign-code) - At a call into C, a null or misaligned pointer has a defined result, and a foreign library can run in its own process or sandbox.
- [Grammars](#grammars) - One grammar on a struct gives both its parser and its printer; printing and then parsing gives back the same value.
- [Symbolic math and differentiation](#symbolic-math-and-differentiation) - A function can be read as a formula, then simplified, differentiated or integrated, with each step checked by the proof kernel.
- [Targets](#targets) - One program compiles to multicore CPUs, WebAssembly, GPUs, clusters and microcontrollers, and to hardware synthesis where every part has a static schedule.
- [What Zed leaves out](#what-zed-leaves-out) - Zed has no classes, no dependent types, no effect annotations and no fixed lazy or strict evaluation.

## Solving the multicore dilemma

Most languages let a program read the *current* value of a variable. So which write a read sees can depend on execution order and timing, and in general the program's true data dependencies are known only when it runs. Zed removes that one ability. Every name holds one value. Every value inside a loop is named by its step. When several values are pushed to one place, a declared operation combines them:

```zed
hist: int ->? int with reducer((+));
for w in words { hist[w.len] <- 1; };   // each word pushes 1 to its length's bucket; + combines them
```

The program text then gives its dependency graph directly: a directed acyclic graph (DAG) of values, with each step of a loop as its own set of nodes. The paths of this graph define a partial order, and values with no path between them can be computed in parallel. Because the graph is acyclic, reference counting releases a value as soon as its last reader is done, with no tracing garbage collector. Where the last reader is known at compile time, the value is released there with no count at all, and an update to a value that nothing else reads is made in place, with no copy. You cannot write a data race, and a program can block only on the outside world. [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) gives the full argument.

## Everything is a morphism

Most languages have many kinds of container, such as arrays, hash maps, sets, structs and streams, each with its own rules and its own library. Functions and loops are separate mechanisms again. In Zed they are all one kind of value: a *morphism*, a map from a set of keys to values. A morphism `m : K -> V` gives each key in its domain `K` exactly one value, and the domain is part of the value. The familiar forms differ only in their keys, and in whether the values are stored or computed:

| Form | Read as a morphism |
|---|---|
| `42` | `() -> int`, a map from the empty key, which is why `f()` and `f` mean the same for a function of no parameters |
| `[a, b, c]` | `int[0..<3] -> T` |
| `{ "a" -> 1 }` | a map from the key `"a"` to `1` |
| `{ "a", "b" }` | a set: the map from each element to itself |
| `{ x = f(a); y = g(b); }` | a block: a map from the names `#x` and `#y` to their values |
| `double(positional x) = x * 2` | a function: a map whose values are computed rather than stored |
| `for i in D { … }` | a loop: a map from `D` to the values of each step |
| a variable that changes | a map from the step number to the value at that step |
| a stream | a map over an unbounded, ordered set of keys |
| the program | a map from its input ports to its output ports |

A map is a memoized function, and a function is a map whose values are computed. The compiler moves between the two by cost, and it computes only the part of a table that is asked for.

Applying a function and indexing a map are one operation, lookup. A function of two parameters is a map of maps, so `f(x, y)` is `f[x][y]`, and brackets apply one argument at a time. Field access is lookup too: `p.x` is `p[#x]`.

```zed
add(positional a, positional b) = a + b;
inc = add[1];                                       // the function b -> add(1, b)
// e = add(1);                                      // ✗ a call supplies every parameter
greet(positional name: Utf8String, punct = "!") = "Hello, ${name}${punct}";
h = greet("Al", ...);                               // the function of punct: h() or h(punct: "?")
```

What this buys you is one set of operations for everything. `map`, `where`, `group`, `join`, `sort` and the reduction `><` work the same way on a list, a key-value map, the fields of a struct, the history of a loop and the lines of a stream. A nested collection, `A -> B -> C`, is a map of maps, and regrouping its levels keeps its meaning as long as no inner level is empty. Where one might be, the checker warns that regrouping drops the outer key of an empty inner level.

Every value also has a *keypath*, the keys that lead to it: loop indices, collection keys, step numbers and input waves. The keypath gives provenance (which input produced a value), the key for incremental recomputation, and the key for splitting data across machines, all from one mechanism. A graph with cycles is a map from identifiers to nodes, `Id ->? Node`, so looking up a removed node gives `#notFound`, and a dangling pointer cannot be written.

A join of two maps is also a morphism operation. The keys of two maps fall into three regions: keys only in the first, keys in both, and keys only in the second. A join chooses, for each region, whether to keep it, drop it, or require the checker to prove it empty. Appending two lists, zipping them, and an inner, left or outer join are all such choices, so a loop over two collections and a database query are the same object. Both are compiled to one term, and the compiler may run a loop as a hash join or a join as a nested loop, whichever is cheaper:

```zed
paid = orders.join(payments, on: #orderId, kind: #left);   // every order, with its payment or #none
pairs = xs.zip(ys);                                         // the checker must prove the keys equal
```

An index is built only when the program looks something up by key. A table that the program only scans is stored as a flat run with no index.

## Failure is a value

Every language has to say what happens when you divide by zero or read past the end of an array. In many, the answer is an exception or a null that nothing forces you to check. In Zed, an operation that can fail says so in its result type, with an *atom*: a named value such as `#divByZero` or `#outOfBounds`. Integer division has the type

```zed
(div) : ((int, int \ 0) -> int) & ((int, 0) -> #divByZero)
```

Divide by an `int` whose type excludes 0 and you get an `int`. Divide by one whose type may include 0, and `#divByZero` is in the result type. Reading `a[i]` likewise has `#outOfBounds` as a possible result, unless the checker proves that `i` is in range.

An atom is ordinary data. The program either handles it with `else` or `match`, or returns it, and then it stays in the result's type. In the line below, `?.` reads nested fields and passes any failure along the chain, and `else` falls back to 8080 if any step fails:

```zed
port = parse(text)?.server?.port else 8080;
```

So Zed has no null, and no exceptions to throw or forget to catch. An operation that can *only* fail, such as a division whose divisor is always 0, is a compile error. Where the checker cannot prove that an invariant holds, the result includes the atom `#bug`. Every build warns at each site where `#bug` may occur, and `zedc build --strict` rejects each such site.

## What the checker proves on every build

Most compilers check types and leave everything else to tests. Zed's checker proves much more on every build, with no annotations, and it says what it could not prove instead of guessing.

Zed is Turing-complete, so no checker can decide every property of every program. Each check ends in one of three outcomes: proved, refuted with a counterexample, or undecided. An undecided check is never treated as proved or as false. The checker uses fixed procedures of its own, and it never runs the program's code to find out what the code does. Those procedures are Zed code in the standard prelude, run by the compiler's partial evaluator over a small built-in base, so every compiler runs the same checks. Its verdicts do not depend on timing, the machine or the order of declarations. Among the things it checks:

- **Failures.** It computes the failures each expression can produce, so a failure that nothing handles is in the result type, and a `match` that misses a case is rejected with an example of an unhandled value.
- **Ranges and indices.** It tracks the range of every integer and the length of every collection. It checks linear integer constraints and congruences between them. Deciding linear integer arithmetic in full takes exponential time in the worst case, so the checker splits the constraints into groups that share no variable and uses fast procedures that are each exact on the cases they cover: a complete method for a group of up to three variables, shortest paths for constraints of the form `±x ± y <= c`, and the Omega test run only while the constraints do not grow. It reports the rest as undecided. Where it proves an index in range or a divisor nonzero, `#outOfBounds` or `#divByZero` leaves the type.
- **Preconditions.** From a demand on a result, it computes the widest set of inputs that meets the demand, and moves the demand to the callers. `@ensure` on a definition requires that every check in it be removed this way, never by a hidden run-time test.
- **Collisions.** A change of keys that could put two values on one key is rejected unless the program says how to combine them (see [Remapping](#remapping-never-merges-values-in-silence)).
- **Ending and memory.** Every build gives each definition two verdicts: whether it ends, and whether its memory has a proved bound. Where a loop or recursion runs forever on some input, the warning prints that input.
- **Cost.** It derives each function's cost from its input sizes where it can, and checks any bound the program declares (see [Cost](#cost-is-part-of-the-type)).
- **Determinism.** It checks that writes to one port commute or are ordered, and that each parallel reduction has the laws it needs, so no output depends on scheduling.
- **Security.** It tracks taint through every flow, and checks that code handling secrets does not branch on them or index memory with them (see [Secrets](#secrets-and-untrusted-input)).
- **Holes.** A `?` in place of an expression, a type, a guard or a proof marks a hole. Every build rejects a program that contains one, and reports the expected type and each name in scope whose type fits it.

```zed
// ✓ proved to end: n falls by 1 at each call and stays at least 0
countDown(positional n: int[0..]) = if n == 0 { 0 } else { countDown(n - 1) + 1 };
// warning: `halve(n - 2)` is not proved to end: with `n = 1` it calls `halve(-1)`, `halve(-3)`, … forever.
halve(positional n: int) = if n == 0 { 0 } else { halve(n - 2) + 1 };

// the signature of under50 carries the relation a + b < 50, and each caller is checked against it
@ensure under50(positional a, positional b) = (a + b).refine(v -> v < 50);
ok = under50(10, 20);
// no = under50(30, 30);                            // ✗ rejected at the call: 30 + 30 is not < 50
```

There are three builds. `zedc build` warns at each possible `#bug`, each value or recursion depth with no proved memory bound, each written trust (an `@assume`, a check turned off, a foreign assertion the manifest does not grant), each foreign library not run in isolation, each unproved `@equivalent` with no test inputs, and each definition or wait not proved to end. `zedc build --strict` rejects all of those except code not proved to end. `zedc build --total` rejects that too, including a wait with no timeout. A finite `@timeout` before `main` proves that the run stops, and the warning says so, but `--total` does not count it, since a run stopped by its deadline ends with no value. A claim the program makes, such as a law, an `@invariant` or an `@ensure`, must be proved in every build, as [Laws, invariants and proofs](#laws-invariants-and-proofs) describes.

## Numbers that never overflow or round in silence

In most languages, a fixed-width integer can overflow. A Zed `int` has no fixed width and cannot overflow. Its type carries the range of values it can hold, and the compiler chooses the machine representation from that range. For example, `int[0..=255] + int[0..=255]` has type `int[0..=510]`, so it is stored in 16 bits. Exact rationals (`rat`) have no size limit either.

No number is converted to another type implicitly. `x: f64 = 9007199254740993;` is rejected, because `f64` cannot represent that integer exactly. `1 / 2` is rejected too. `/` is not integer division, and nothing says whether the result is a float or an exact rational. The error lists fixes, such as `1r / 2` for the exact rational one-half.

Rounding is tracked as well. A floating-point result that may have been rounded carries the `inexact()` facet, a property attached to its type (see [Facets](#facets)), so a function can refuse rounded input:

```zed
c = 0.5f64 + 0.25f64;   // 0.75, exact: both are binary fractions, so no inexact()
d = 0.1f64 + 0.2f64;    // 0.30000000000000004 with inexact()
twice(x: f64 with inexact(false)) = x * 2.0;
// u = twice(d);        // ✗ Rounded value at a parameter that refuses it: d is rounded at 0.1f64 and at +
```

The same kind of fact tracks a float step that may give NaN, overflow, divide by zero, underflow or lose precision by cancellation. `@fpstrict` on a function turns a NaN into the failure `#NaN` and warns at each of the others. A `@checked` float type returns each of them, and an infinity, as a failure value that must be handled before the next operation, and a `@checked` integer type returns `#overflow` where a result leaves its range.

Complex numbers, quaternions and octonions are built in, and vectors and matrices carry their shapes in their types, so a matrix product of mismatched shapes is a compile error.

## Error messages that show the fix

An error message is most useful when it tells you what to write instead. A Zed error names its cause and shows each step by which the cause reached the site. It also offers fixes written as code, and the checker has already confirmed that each fix is accepted at that site. Types in messages are printed in Zed syntax. This line:

```zed
twice(x: int) = x * 2.0;
```

gives this error:

```
error: A decimal literal is never an `int`: `x : int * 2.0`. Try `twice(x: int) = x * 2` instead.
```

## Ports are the only outside world

Code that might read a file or the clock anywhere is hard to test. In Zed, a program reaches the outside world only through *ports*: files, standard streams, clocks, sockets, databases and other programs. Everything else is pure. A program starts at `main`, which receives its ports:

```zed
main(m: MainArgs) {
  m.stdout <- "Hello, world!";
}
```

Writes to the same port must commute or be ordered by the program, so output does not depend on scheduling.

A test can replace a port with a value. Code that reads the clock, for instance, can be tested with a function that returns a fixed time:

```zed
late(positional deadline: Instant) -> bool = now().s > deadline.s
  test with now = () -> Instant(s: 3600r) { Instant(s: 3599r) -> true, Instant(s: 3600r) -> false }
```

A database table is a typed map whose type comes from its SQL schema, and the compiler checks the map against the schema. A stream can be decoded by codecs whose round-trip laws are checked:

```zed
orders: OrderId ->? { total: rat, note: Utf8String | #none }
  with store(postgres(dbUrl, table: "orders", schema: sql("db/orders.sql")));
events = m.stdin::bytes.via(utf8Text().then(json(Event)));
```

A port can retry a failed request, send a second copy to another server, stop calling a server that keeps failing, or limit its rate. A retry is rejected on an operation that is not safe to repeat. Only a port's queue can have an overflow policy or make its writer wait, as in `input = m.stdin with bound(256, overflow: #block);`. The compiler sizes every queue inside the program from the dependency graph, and a program whose dependency graph it cannot determine does not compile. A bound written on a queue inside the program is only checked against that size. Child processes run without a shell and never outlive the program.

## Incremental and live programs

When one cell of a spreadsheet changes, you want only the cells that depend on it to update, and you want the same answer a full recalculation would give. Zed programs work this way. No value is ever overwritten, so when an input changes, only the values that depend on it are recomputed, and the result is the same as recomputing everything. A user interface, a spreadsheet and a build system are ordinary Zed programs that update as their inputs change.

Every value also has a *keypath*: the input, step and element that produced it. So a program can trace any value back to where it came from, and a debugger can step backward in time. Because a loop's history is a value, undo is a read of an earlier step:

```zed
run = loop t { while t < edits::len; initial doc = empty; doc' = doc.patch(edits[t]); };
past = run::frames[run::len - 1].doc else empty;   // the document one edit ago
```

The source of a running program is one more input, and each saved edit arrives like any other input change. By default, the edited program is run again on the recorded inputs, and only what the edit changed is recomputed, so past results update too; output already written is compared, not written again. A long-running server that does not keep its old inputs can instead continue from its current state: a variable keeps its state unless its type changed with no migration given, and the run names each variable it restarted, dropped, added, migrated or renamed. Every value can be drawn in place. A drawn element leads to the source that produced it, a line of source leads to the elements it produced, and dragging an element on screen changes the literal in the source that set it.

## Remapping never merges values in silence

Say `revenue` holds a value for each region, day and product (`sku`), and you want one total per region and day. Changing the keys of a collection can put two values on the same key, and dropping the `sku` key puts several values on each region and day. In many systems, the last write wins, or the program fails at run time with a duplicate-key error. In Zed, that is a compile error, unless the program keeps the key that tells the values apart, drops the values, or says how to combine them:

```zed
// ✗ Collision: two skus land on one keypath
// daily = revenue as (region -> day -> sku -> r) into (region -> day -> r);
daily = revenue as (region -> day -> sku -> r) into (region -> day -> sku >< (+) -> r);
```

The first line is rejected, because each region and day pair holds one value per product. The second sums those values across products with `><`, the reduce operator.

A change of keys that a fixed list of one-to-one forms covers needs no reducer. With `words` of type `i -> w`, whose levels are named `i` and `w`, `byLower = words into (w.lower -> i -> w);` binds the levels by name and keeps each word's original index `i` as its inner key, so two words with the same lowercase form stay distinct. Any other change of keys is rejected, the same way in every build, and the error offers the fixes: drop the values, keep the inner key as `byLower` does, name a reducer, prove the key function one-to-one, or group and give `#collision` where a key has two values.

A reduction is the only place where Zed merges values. That is why two writes to the same key cannot cause a data race.

## Loops are values

A Zed loop describes one step. `x'` is the value a step computes, and `x` is the value the step before computed, or at the first step, the value that `initial` gives:

```zed
sim = loop t {
  while t < maxSteps;
  initial pos = p0;
  initial vel = v0;
  pos' = pos + vel * dt;
  vel' = vel + a(pos) * dt;
  until pos'.x > bound;
};
```

The loop as a whole is a value. `sim.pos` is the final position, `sim::frames` is the history of every step, and `sim::len` is the number of steps. Reading the whole history needs a proved bound on the number of steps, which `while t < maxSteps` gives; the test on `pos'.x` ends the loop but bounds no count.

The compiler infers how much history the program reads, for each variable, and keeps only that. So when nothing reads `sim::frames` and the body reads only `x` to compute `x'`, the loop keeps at most one earlier value of `x`, and none where every read of the old value comes before the update, which then overwrites it in place. At step `t`, the body can also read `x[t-k]`, the value of `x` from `k` steps back, and the checker requires an `initial` value for every step such a read can reach before the first.

## Cost is part of the type

A function that is fast on test data can be quadratic on real data. Where it can, the Zed compiler derives each function's cost in terms of its input sizes, which you can read as `f::cost`. A program can declare a bound with `@cost`, and the build fails if the derived cost exceeds it or cannot be bounded:

```zed
// ✗ rejected: the inner loop makes the cost O(n ^ 2), and the message offers @cost(O(n ^ 2))
@cost(O(n))
table(positional n: int[0..]) = for i in 0..<n { for j in 0..<n { i * j } };
```

Two related annotations are checked too. `@equivalent`, before an `if` that chooses between two implementations by input size, states that both give the same output. The checker tries to prove it, and a counterexample rejects the program. Where it is left unproved, the program runs the `if` as written, and `zedc test` compares the two on the inputs the annotation names; with no inputs named, `zedc build` warns and `--strict` rejects. `@memoized` asks the compiler to cache a function's results by argument. The build fails if the function's result could differ between two calls with the same arguments, for example because it reads a port.

## Laws, invariants and proofs

A test checks the inputs you thought of. A *law* states a property for every input, and the checker tries to prove it:

```zed
law sixDivides(x: int) = (x^3 - x) mod 6 == 0;    // proved
law fourDivides(x: int) = (x^3 - x) mod 4 == 0;   // ✗ refuted at x = 2, where x^3 - x is 6
```

A law is an ordinary `bool` expression over typed parameters. A parameter can be narrowed with `where`, as in `law noOverdraft(s: Account, t: Txn where t.amount > 0) = (apply(s, t) else s).balance >= 0;`. The checker tries a fixed sequence of methods, from the cheapest to the most expensive:

1. Evaluation over every value of small finite types.
2. Decision procedures for the types involved: fast procedures for linear integer constraints, polynomials, divisibility, bit operations, and the normal forms of lattices and other algebras. A call is unfolded once and never run, so a law about `ack(4, 2)` does not compute it.
3. Rewriting with laws already proved.
4. Induction: over recursive types, along the calls of a recursive function, and over the steps of a loop.
5. Case splits.
6. Bounded model checking, on bounds the program writes.
7. Generated property tests.
8. A proof the program writes, checked by a small proof kernel.

A refuted law is a compile error with the counterexample. A law that the checker can neither prove nor refute is also rejected, and the message shows the step it stopped at and what was left to prove. Property tests alone never make a law proved. The program can then write a proof, or state the law as an assumption with `@assume`, which the default build warns about and `zedc build --strict` rejects. The optimizer uses proved laws as rewrite rules.

The same checker proves other claims. `@invariant(p)` on a loop states a property of every step. The checker proves that it holds at the start and that each step keeps it, and then uses it:

```zed
sumTo(positional n: int[0..]) = loop {
  initial i = 0;
  initial s = 0;
  while i < n;
  @invariant(2 * s == i * (i + 1) && i <= n) s' = s + i + 1;
  i' = i + 1;
};
law sumLoop(n: int[0..]) = 2 * sumTo(n).s == n * (n + 1);   // proved from the invariant
```

`@ensure` requires that every check in a definition be proved away, as shown under [What the checker proves](#what-the-checker-proves-on-every-build). A written result type that is narrower than the body's inferred type is a claim the checker must prove too.

Where the checker finds no proof, you write one. A proof is a chain of equal expressions or a call of a *tactic*, and a small proof kernel checks it. Tactics such as `byInduction`, `bySimp` and `byCases` are ordinary Zed functions that run at compile time and build a proof, as in Lean, so you can write your own. The kernel's verdict is stored with a hash, like a pinned dependency, and checked again when the code changes.

```zed
law square(ring: CommRing(T), a: T, b: T) = (a + b) * (a + b) == a * a + 2 * a * b + b * b
proof {
  (a + b) * (a + b)
    == (a + b) * a + (a + b) * b
    == a * a + b * a + (a * b + b * b)
    == a * a + 2 * a * b + b * b
}
```

Interfaces such as `CommRing` include laws that every implementation of the interface must satisfy. A state machine is checked as TLA+ checks one: an invariant is a loop invariant, an input the program does not control is a parameter, and a counterexample is a trace you can replay in the debugger.

## Tests in the language

In Zed, a table of inputs and outputs can follow the function it tests:

```zed
double(positional x) = x * 2  test { 0 -> 0, 2 -> 4 }
```

Any port can be replaced in a test, as shown under [Ports](#ports-are-the-only-outside-world). `zedc cover` reports each branch as reached (with an example input), unreachable or undecided. `@exhaustive` before a function over a finite domain runs every input at build time; all 2^32 inputs of a function of one `f32` take minutes.

`zedc test --mutate` changes one operator at a time, such as `+` to `-` or `<=` to `<`, and reports each change that no test table and no law detects:

```zed
next(positional x: int) = x + 1;
law nextGrows(x: int) = next(x) > x;
```

Here the change to `x - 1` is detected, since the law is refuted at `x = 0`. The change to `x + 2` is reported as undetected, with `nextGrows` listed as still holding. Adding `law nextExact(x: int) = next(x) == x + 1;` detects both.

## Reductions run in parallel by their algebra

`xs >< (+)` reduces `xs` with `+`. To split that work across cores, a compiler has to know that `+` is associative. Zed's checker tries to prove the operator's laws, such as associativity, commutativity and an identity element, with no annotation from you. The compiler then uses the proved laws to split the reduction into a tree across cores.

Your own operators get the same treatment. If the checker proves one associative, its reduction runs in parallel. An operator that fails a law the reduction needs is rejected with a counterexample: `xs >< ((a, b) -> a - b)` is rejected at the values `(0, 0, 1)`.

Even a left-to-right fold that keeps a running state can run in parallel. Take

```zed
xs.foldl((0, 0), ((s, b), x) -> (s + x, max(b, s + x)))
```

Its step can be written as a matrix product over the `(max, +)` semiring, and matrix products are associative.

## Algebra under the syntax

Category theory explains why many program transformations are safe. But code that uses its vocabulary directly, with monads, functors and natural transformations, is hard to read. Zed's goal is algebraic power under the hood with simple syntax. No Zed program names a categorical concept. The structures live in the compiler, and you meet them only as plain rules and ordinary error messages. Each rule below comes from one of those structures:

- A reduction `xs >< op` is the unique map out of a list (or, for a commutative operator, out of an unordered collection) that respects `op`. So every way of splitting it across cores gives the same result.
- `.fold` on a recursive type is the only function that satisfies its fold equation. So the compiler fuses folds, and it proves equations between folds without induction.
- Changing keys, looking up by key and grouping are related by adjunctions. The collision rule is the condition under which a change of keys still gives a map: it must be one-to-one, or name a reducer.
- A join followed by a reduction is a matrix product over a semiring, such as `(max, +)` for longest paths or `(min, +)` for shortest paths, so it parallelizes as matrix products do.
- A generic function that only moves values commutes with every change of keys, so the compiler can move it through maps.
- The image and the preimage of a function are adjoint. This gives the backward step that turns a demand on a result into a condition on the inputs.
- Failure follows the laws of exceptions, so a check can move across an operation without changing the result.
- Incremental recomputation and differentiation are both derivatives. Reverse-mode differentiation is the transpose of the program's push and pull edges.
- A fold with a group operation, such as `+` on integers, is updated in constant time when one element changes: remove the old value and add the new.

```zed
type Tree = #leaf | Node;
struct Node { l: Tree, v: int, r: Tree }
size(positional t: Tree) = t.fold(n -> match n { #leaf -> 0, Node(l:, r:) -> 1 + l + r });
mirror(positional t: Tree) = t.fold(n -> match n { #leaf -> #leaf, Node(l:, v:, r:) -> Node(l: r, v:, r: l) });
// proved with no induction: both sides satisfy the fold equation of size, and that fold is unique
law sizeMirror(t: Tree) = size(mirror(t)) == size(t);
```

Equal meaning does not mean equal cost. Two programs that the algebra proves equal can differ greatly in speed, so the compiler weighs each rewrite by its cost and checks every rewrite it makes. It applies the proved laws in an e-graph, a data structure that holds many equal forms of a program at once, and picks the cheapest form. A small certificate checker, separate from the optimizer, checks each rewrite.

## Units of measure

Adding seconds to meters is a bug a compiler can catch. A Zed value can carry a unit of measure, and the checker makes sure units match. Units are derived through arithmetic. A function written without units, such as `sq(x) = x * x`, works with any ordinary unit, taking a value in `u` to one in `u²`; a reading on a shifted scale such as `°C`, and a logarithmic unit, are rejected there. The checker computes each conversion factor exactly, and on a float it rounds the factor once. Kinds of quantity such as torque and energy stay distinct, even though both are measured in newton-meters.

Temperatures need care: you can subtract one reading from another, but adding two readings means nothing. Zed handles temperature readings as points on a scale, not as differences:

```zed
noon = 20.0f64 with units("°C");
morning = 12.5f64 with units("degC");
rise = noon - morning;                       // 7.5 with units("K")
absolute = noon.to("K");                     // 293.15 with units("K")
// both = morning + noon;                    // ✗ No `+` of two point readings
```

Two values of one number type, in different units of the same kind of quantity, can be compared when the units differ by an exact rational factor, so 7 bits is less than 1 byte. A comparison of degrees with radians, whose ratio involves π, needs an explicit `.to(...)`, which shows which side is rounded. So does a reading in `°C` against a value in `K`, while `°C` against `°F` compares as two readings. Logarithmic values compare only in the same unit.

## The same floating-point bits on every machine

Floating-point addition is not associative, so a parallel sum split one way on 8 cores and another way on 16 can give different results. By default, every floating-point reduction in Zed uses a canonical tree whose shape depends only on the number of values, so the result is bit-identical at any core count.

The compiler never fuses a multiply and an add into a single rounding unless the program writes `fma`. Elementary functions such as `exp` and `sin` are correctly rounded.

The program can choose `compensated` summation for more accuracy at about 1.5 times the cost. Or it can choose `unordered` for speed, and then the type records that the result may vary:

```zed
total = readings >< (+);                  // the canonical tree: the same bits on any number of cores
precise = readings >< (+) compensated;    // Neumaier summation on the same tree
fast = readings >< (+) unordered;         // any grouping; the type records that the result may vary
```

## Facets

Units are one *facet*, a property attached to a value's type. Others include taint (untrusted input or a secret), order (how a key type sorts, such as descending), and `inexact` (a float that may have been rounded). One mechanism checks all of them, instead of a separate type system for each.

Dropping a facet must be explicit, and the compiler checks it:

```zed
n = 1200 with units("m");
label = "${n}";                              // "1200 m"
column = "${n without units("m")}";          // "1200"
```

## Secrets and untrusted input

A value from an untrusted input carries a taint facet. It follows the value through every computation, including implicit flows through a branch on the value, until the value passes through a declared sanitizer. So SQL injection is a compile error:

```zed
// rows = exec(db, "SELECT * WHERE name = " ++ userName);   // ✗ untrusted input reaches a clean sink
rows = exec(db, "SELECT * WHERE name = " ++ sanitize(userName));
```

With secret keys, the problem is different: code can leak them through the branches it takes and the memory it touches. Code marked `@cryptosafe(#secret)` is checked, down to the machine code, to ensure that its branches and memory accesses do not depend on its secret values. It also wipes those secrets from memory when it returns. A secret is marked by its type:

```zed
type SecretByte = u8 with taint(#secret);
@cryptosafe(#secret)
tagsMatch(expected: [SecretByte; 16], got: [SecretByte; 16]) =
  (0..<16).map(i -> bitXor(expected[i], got[i])) >< bitOr == 0;
```

A library you import is the third risk. An import names the exact code it uses: the build writes the content hash of the resolved code into the source, so the code cannot change under you. With no grant in the project's manifest, a dependency reaches no foreign library, no store and no port of its own; it can use only the ports its callers pass it. Moving an import to a new hash lists every export whose type, proof grade or ports changed, with the ports the grants do not admit, and runs the old version's tests on each export that keeps its name and type:

```zed
import geometry.shapes @hash("…");   // the build writes the hash; a later change to the library is a new hash
```

## Types are sets of values

In Zed, a type is a set of values. Types combine with union `|`, intersection `&` and difference `\`, and one type is a subtype of another when every value of the first belongs to the second. There is no class hierarchy.

A condition in an `if` or a `match` narrows types with set operations. A `match` that misses a case is rejected with an example of an unhandled value. A struct can state a law that its values must satisfy:

```zed
struct Span { lo: int, hi: int, law ordered() = lo <= hi }
```

Values of recursive types are folded with `.fold`, which passes the folding function each node together with the folded results of its children.

## Partial evaluation replaces macros

C has macros, C++ has templates, and many languages have some separate language for code that runs at compile time. Zed has one evaluator. An expression whose inputs are all known at build time is evaluated then, by the same evaluator that runs the program. Constants, specialized code, serializers and code that inspects types (`T::shape`) all come from this one mechanism. So Zed has no macros, templates or separate compile-time language.

For example, the library's JSON decoder is ordinary Zed code that reads the shape of the type it decodes. Given a type known at build time, partial evaluation turns it into a decoder for that one type:

```zed
struct User { id: int, name: Utf8String }
u: User | #parseError(..) = Json.decode(text);    // a decoder for User alone, with no JSON tree
ok: User | #parseError(..) = Json.decode("{\"id\": 5, \"name\": \"John\"}");   // a constant
```

An evaluation that exceeds the build's budgets is left until run time, when it gives the same value. A check that needs such a value fails the build with an error that names the budget, since every check is settled at build time. The checker's own procedures run on this same evaluator, but they take the program as data and never call its functions; a check can only ask the evaluator for a value, such as the bound `n` in `int[0..=n]`. A program can also compile code at run time with `compile`.

## Calling foreign code

Suppose a C function hands Zed a null pointer, or a misaligned one. When Zed reads through a pointer from C, a misaligned address stops the program with a fixed exit status, and a null pointer where the type allows none gives `#invalid`. What no read can check, such as the layout of a foreign struct, is part of the foreign declaration's stated assumptions, and the build lists them.

An argument is lent to C only for the call, unless its declaration says that C keeps it. A pointer that C returns is copied, unless its type names the function that releases it, it is memory Zed lent to C earlier and C is handing back, or the signature is `@borrowed`:

```zed
@foreign struct Sample { t: u64, value: f64 }
@foreign("sensor", "sensor_free") @nonblocking freeSamples: (p: Ptr([Sample] with length(1024))) -> #ok | #lost;
@foreign("sensor", "sensor_read") readSamples: (count: i32)
  -> Ptr([Sample] with length(1024)) with release(freeSamples);
```

The floating-point environment is restored after the call returns. A foreign library can run in a separate process (`isolate: true`), which turns a crash in the library into a value such as `#signal`. It can also be confined by an operating-system sandbox with `restrict`. Zed code can also be exported to C with a generated header.

## Grammars

Hand-written parsers and printers for the same format tend to drift apart. In Zed, one grammar declaration on a struct gives both a parser and a printer for it, and printing a value and then parsing the text gives back the same value. For that to hold, the text printed by each alternative must parse back to that alternative. The checker verifies this where it can, and the build reports where the checker cannot.

```zed
struct Vec3 grammar { "(" x: f64 "," y: f64 "," z: f64 ")" }
v = Vec3.parse("(1.0, 2.0, 3.0)") else Vec3(x: 0.0, y: 0.0, z: 0.0);
s = v.serialize;                  // "(1.0,2.0,3.0)"
```

Grammars also describe binary formats, and a string type can be defined by a grammar, as in `type Ident = Utf8String matching grammar { alpha (alpha | digit)* };`.

## Symbolic math and differentiation

A program can read a function as its source expression and work with it as a formula. A library written in Zed simplifies, expands, factors, substitutes, differentiates, expands in series, integrates and solves. Each rewrite carries a reason that the proof kernel checks, and the types of the function's parameters are the assumptions:

```zed
p = ((x: rat) -> (x + 1r)^2)::source;
e = expand(p);       // the tree of (x: rat) -> x^2 + 2r * x + 1r
d = derivative(p);   // the tree of (x: rat) -> 2r * x + 2r
i = integral(p);     // the tree of (x: rat, c: rat) -> x^3 / 3r + x^2 + x + c
f = compile(i);      // the function itself
```

`integral` returns an antiderivative with a constant of integration `c`, and its proof shows that the derivative of the result is the original formula and that the result is defined wherever the formula is. Where it finds no closed form, it returns `#noClosedForm` with one of three reasons. The antiderivative may leave the number type: `x` over `int` integrates to `x^2 / 2`, which is not an `int`. No elementary antiderivative may exist, as for `exp(x^2)`, and the result carries the proof. Or the formula may lie outside what the library decides, and the question is left open. A call that can only fail is a compile error:

```zed
// ✗ always #noClosedForm(why: #notInCarrier): x^2 / 2 is not an int
// bad = integral(((x: int) -> x)::source);
```

Because the parameter types are the assumptions, `((x: int, y: int[1..]) -> (x * y) div y)::source` simplifies to `x`. The laws of real numbers are applied to floats only when the caller asks, since the result then computes a different function.

Automatic differentiation works the same way, in forward mode (`jvp`) and reverse mode (`vjp`, `gradient`):

```zed
loss = ((w: [f64]) -> w.map(x -> x * x) >< (+))::source;
g = gradient(loss);   // a tree equal to (w: [f64]) -> w.map(x -> x + x)
h = hvp(loss);        // a tree equal to (w: [f64], v: [f64]) -> v.map(y -> y + y)
```

At a corner or a tie, such as `abs` at 0, the result is `#notDifferentiable(at: s)`, naming that site. The same library rewrites Boolean formulas into normal forms, minimizes them, and checks them for satisfiability and equivalence.

## Targets

Zed compiles one program to native code for multicore CPUs, to WebAssembly, to GPUs, to clusters of machines and to microcontrollers, and a program whose every part has a static schedule also compiles to hardware synthesis. One intermediate representation carries what each target needs. The native targets are Linux on x86-64, ARM64 and RISC-V, macOS and Windows. The compiler itself also runs in a browser.

A program can be split across machines at edges of its dependency graph. The compiler generates the messages between the parts from their types, so a client and a server are one program:

```zed
req: Stream(Query);
resp: Stream(Answer);
main() {
  resp <- req.map(q -> lookup(db, q) else #unknown);
}
```

## What Zed leaves out

Zed is not object-oriented. It has structs and interfaces, and method-call syntax is shorthand for a function call. A method that changes its receiver is a function that returns the next receiver along with its result:

```zed
c', v = c.bump(3);   // c' is the next value of c, and v is the result
// v = c*.bump(3);   // the same call, written short, in place of the line above
```

A program cannot define an operator or give one a new meaning. A function called by a plain name with two positional arguments can be written between them, as `p ~plus~ q` for `plus(p, q)`, so the call stays visible. Parameters are passed by name unless declared `positional`, and the single parameter of a one-parameter function takes its argument either way.

It has no dependent types and no effect annotations. Ports take the place of effect annotations. The checker computes what it needs, so you write a proof only where the checker cannot find one.

It is neither lazy nor strict by default: the compiler chooses the evaluation order from the dependency graph. And it has no user-defined monads, no functor classes and no other categorical vocabulary: the algebra stays under the syntax, as [Algebra under the syntax](#algebra-under-the-syntax) describes.
