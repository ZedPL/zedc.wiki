Zed is a general-purpose programming language built on one idea: a program's source code directly gives its data dependency graph. A value can be read only after it is complete, and the only thing that orders computation is one value's use of another. That rule lets the compiler run a program on many cores without you writing any threads or locks. It lets the compiler release memory without a tracing garbage collector. And it lets the compiler give, by default, bit-identical results at any core count.

The rest of the language aims to rule out common programming mistakes at compile time, without requiring you to write proofs, in a small syntax that reads like ordinary code. This page summarizes the ideas that set Zed apart, one per section. The ideas that change everyday programming the most, and that are newest, come first; the more specialized ones come later. Zed is still in development and not yet ready for use, so this page describes its design and notes the features planned for after the first release.

## Contents

- [Solving the multicore dilemma](#solving-the-multicore-dilemma) - Because the source code gives the dependency graph, the compiler parallelizes the program without threads or locks and manages its memory without a tracing garbage collector.
- [Failure is a value](#failure-is-a-value) - Every way an operation can fail is a named value in its result type that the program must handle or pass along, so Zed has no null and no exceptions.
- [Numbers that never overflow or round in silence](#numbers-that-never-overflow-or-round-in-silence) - Integers have no fixed width, the compiler chooses each integer's machine representation from its range, and no number is converted implicitly.
- [Error messages that show the fix](#error-messages-that-show-the-fix) - Each error names its cause, shows how it reached the site, and offers fixes written as code that the checker has accepted.
- [Ports are the only outside world](#ports-are-the-only-outside-world) - Files, clocks, databases and other programs are reached only through ports, so everything else is pure and a test can replace any port.
- [Incremental and live programs](#incremental-and-live-programs) - When an input changes, only its dependents are recomputed, and every value can be traced back to the inputs that produced it.
- [Remapping never merges values in silence](#remapping-never-merges-values-in-silence) - A change of keys that could put two values on the same key is a compile error unless the program says how to combine them or allows `#collision` in the result type.
- [Loops are values](#loops-are-values) - A loop describes one step, and the whole loop is a value holding its final state and its history.
- [Cost is part of the type](#cost-is-part-of-the-type) - Where it can, the compiler derives each function's cost from the sizes of its inputs, and it checks any bound the program declares.
- [Tests in the language](#tests-in-the-language) - Tables of inputs and outputs sit next to the code they test, and a test can replace any port.
- [Reductions run in parallel by their algebra](#reductions-run-in-parallel-by-their-algebra) - The checker tries to prove algebraic laws for each combining operator so the compiler knows how to split a reduction across cores.
- [Units of measure](#units-of-measure) - Physical units are checked at compile time, including conversions, temperatures and distinct kinds of quantity such as torque and energy.
- [The checker never runs your code](#the-checker-never-runs-your-code) - The checker uses fixed procedures that never run the program, and every check ends as proved, refuted with a counterexample, or undecided.
- [Every collection is a map](#every-collection-is-a-map) - Arrays, key-value maps, lists, the lines of a file and loop histories are all mappings from keys to values, read and composed the same way.
- [The same floating-point bits on every machine](#the-same-floating-point-bits-on-every-machine) - By default, floating-point reductions give bit-identical results at any core count.
- [Facets](#facets) - Units, taint, order and similar properties attach to ordinary types instead of forming separate type systems.
- [Secrets and untrusted input](#secrets-and-untrusted-input) - Taint is tracked through every flow, and code marked as handling secrets is checked to ensure that its branches and memory accesses do not depend on secret values.
- [Types are sets of values](#types-are-sets-of-values) - Types are sets of values, combined with union, intersection and difference, and the compiler narrows them with set operations.
- [Partial evaluation replaces macros](#partial-evaluation-replaces-macros) - The evaluator that runs the program also computes whatever is known at build time, replacing macros, templates and separate compile-time languages.
- [Calling foreign code](#calling-foreign-code) - At a call into C, a null or misaligned pointer has a defined result, and a foreign library can run in its own process or sandbox.
- [Grammars](#grammars) - One grammar on a struct gives both its parser and its printer; printing and then parsing gives back the same value.
- [Laws and proofs](#laws-and-proofs) - Programs can state algebraic laws, which the checker proves, refutes with a counterexample, or verifies from a written proof.
- [Targets](#targets) - Version 1 targets multicore CPUs and WebAssembly; GPUs, clusters and hardware synthesis come later.
- [Symbolic math and differentiation](#symbolic-math-and-differentiation) - Planned: functions can be read as symbolic expressions to expand and differentiate.
- [What Zed leaves out](#what-zed-leaves-out) - Zed has no classes, no dependent types, no effect annotations and no fixed lazy or strict evaluation.

## Solving the multicore dilemma

Most languages let a program read the *current* value of a variable. So which write a read sees can depend on execution order and timing, and in general the program's true data dependencies are known only when it runs. Zed removes that one ability. Every name holds one value. Every value inside a loop is named by its step. When several values are pushed to one place, a declared operation combines them.

The program text then gives its dependency graph directly: a directed acyclic graph (DAG) of values, with each step of a loop as its own set of nodes, whose paths define a partial order. Values with no path between them can be computed in parallel. Because the graph is acyclic, reference counting releases a value as soon as its last reader is done, with no tracing garbage collector. You cannot write a data race, and a program can block only on the outside world. [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) gives the full argument.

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

## Numbers that never overflow or round in silence

In most languages, a fixed-width integer can overflow. A Zed `int` has no fixed width and cannot overflow. Its type carries the range of values it can hold, and the compiler chooses the machine representation from that range. For example, `int[0..=255] + int[0..=255]` has type `int[0..=510]`, so it is stored in 16 bits. Exact rationals (`rat`) have no size limit either.

No number is converted to another type implicitly. `x: f64 = 9007199254740993;` is rejected, because `f64` cannot represent that integer exactly. `1 / 2` is rejected too. `/` is not integer division, and nothing says whether the result is a float or an exact rational. The error lists fixes, such as `1r / 2` for the exact rational one-half.

Rounding is tracked as well. A floating-point result that may have been rounded carries the `inexact()` facet, a property attached to its type (see [Facets](#facets)), so a function can refuse rounded input:

```zed
c = 0.5f64 + 0.25f64;                  // 0.75, no fact: both are binary fractions and the sum is exact
d = 0.1f64 + 0.2f64;                   // 0.30000000000000004 with inexact()
twice(x: f64 with inexact(false)) = x * 2.0;
// u = twice(d);                       // ✗ Rounded value at a parameter that refuses it: d is rounded at 0.1f64
//                                     // and at +
```

## Error messages that show the fix

An error message is most useful when it tells you what to write instead. A Zed error names its cause and shows each step by which the cause reached the site. It also offers fixes written as code, and each fix has been checked to be accepted at that site. Types in messages are printed in Zed syntax:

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

A database table can be a typed map whose type comes from its SQL schema. A stream can be decoded by codecs whose round-trip laws are checked:

```zed
events = m.stdin::bytes.via(utf8Text().then(json(Event)));
```

Only a port's queue can be given a bound or make its writer wait, as in `input = m.stdin with bound(256, overflow: #block);`. The compiler sizes every queue inside the program from the dependency graph, and a program whose dependency graph it cannot determine does not compile. Child processes run without a shell and never outlive the program.

## Incremental and live programs

When one cell of a spreadsheet changes, you want only the cells that depend on it to update, and you want the same answer a full recalculation would give. Zed programs work this way. No value is ever overwritten, so when an input changes, only the values that depend on it are recomputed, and the result is the same as recomputing everything. A user interface, a spreadsheet and a build system are ordinary Zed programs that update as their inputs change.

Every value also has a *keypath*: the input, step and element that produced it. So a program can trace any value back to where it came from, and a debugger can step backward in time. Tools for editing a running program are planned.

## Remapping never merges values in silence

Say `revenue` holds a value for each region, day and product (`sku`), and you want one total per region and day. Changing the keys of a collection can put two values on the same key, and dropping the `sku` key puts several values on each region and day. In many systems, the last write wins, or the program fails at run time with a duplicate-key error. In Zed, that is a compile error, unless the program says how to combine the values or allows `#collision` in the result type:

```zed
// daily = revenue as (region -> day -> sku -> r) into (region -> day -> r);   // ✗ Collision: two skus land
//                                                                             // on one keypath
daily = revenue as (region -> day -> sku -> r) into (region -> day -> sku >< (+) -> r);
```

The first line is rejected, because each region and day pair holds one value per product. The second sums those values across products with `><`, the reduce operator.

A change of keys that the checker can prove one-to-one needs no reducer. `byLower = words into (w.lower -> i -> w);` keeps each word's original index `i` as its inner key, so two words with the same lowercase form stay distinct. A change of keys the checker cannot prove one-to-one is rejected unless it names a reducer or the result type allows `#collision`.

A reduction is the only place where Zed merges values. That is why two writes to the same key cannot cause a data race.

## Loops are values

A Zed loop describes one step. `x` is a value in the current step, and `x'` is its value in the next:

```zed
sim = loop {
  initial pos = p0;
  initial vel = v0;
  pos' = pos + vel * dt;
  vel' = vel + a(pos) * dt;
  until pos'.x > bound;
};
```

The loop as a whole is a value. `sim.pos` is the final position, `sim::frames` is the history of every step, and `sim::len` is the number of steps.

The compiler infers how much history the program reads and keeps only that. So when nothing reads `sim::frames` and the body reads only the current and next step of each variable, the loop stores just those two steps. At step `i`, the body can also read `x[i-k]`, the value of `x` from `k` steps earlier.

## Cost is part of the type

A function that is fast on test data can be quadratic on real data. Where it can, the Zed compiler derives each function's cost in terms of its input sizes, which you can read as `f::cost`. A program can declare a bound with `@cost`, and the build fails if the derived cost exceeds it or cannot be bounded. Put `@cost(O(n))` on a function with a nested loop over `0..<n`, and the build rejects it with a message that shows the inner loop and offers `@cost(O(n ^ 2))`.

Two related annotations are checked too. `@equivalent`, before an `if` that chooses between two implementations by input size, states that both give the same output, and the checker tries to prove it. `@memoized` asks the compiler to cache a function's results by argument. The build fails if the function's result could differ between two calls with the same arguments, for example because it reads a port.

## Tests in the language

In Zed, a table of inputs and outputs can follow the function it tests:

```zed
double(positional x) = x * 2  test { 0 -> 0, 2 -> 4 }
```

Any port can be replaced in a test, as shown under [Ports](#ports-are-the-only-outside-world). `zedc cover` reports each branch as reached (with an example input), unreachable or undecided.

## Reductions run in parallel by their algebra

`xs >< (+)` reduces `xs` with `+`. To split that work across cores, a compiler has to know that `+` is associative. Zed's checker tries to prove the operator's laws, such as associativity, commutativity and an identity element, with no annotation from you. The compiler then uses the proved laws to split the reduction into a tree across cores.

Your own operators get the same treatment. If the checker proves one associative, its reduction runs in parallel. An operator that fails a law the reduction needs is rejected with a counterexample: `xs >< ((a, b) -> a - b)` is rejected at the values `(0, 0, 1)`.

Even a left-to-right fold that keeps a running state can run in parallel. Take

```zed
xs.foldl((0, 0), ((s, b), x) -> (s + x, max(b, s + x)))
```

Its step can be written as a matrix product over the `(max, +)` semiring, and matrix products are associative.

## Units of measure

Adding seconds to meters is a bug a compiler can catch. A Zed value can carry a unit of measure, and the checker makes sure units match. Units are derived through arithmetic. A function written without units, such as `sq(x) = x * x`, works with any unit, taking a value in `u` to one in `u²`. Conversion factors are exact. Kinds of quantity such as torque and energy stay distinct, even though both are measured in newton-meters.

Temperatures need care: you can subtract one reading from another, but adding two readings means nothing. Zed handles temperature readings as points on a scale, not as differences:

```zed
noon = 20.0f64 with units("°C");
morning = 12.5f64 with units("degC");
rise = noon - morning;                       // 7.5 with units("K")
absolute = noon.to("K");                     // 293.15 with units("K")
// both = morning + noon;                    // ✗ No `+` of two point readings
```

Values in different units of the same kind of quantity can be compared, so 7 bits is less than 1 byte.

## The checker never runs your code

Zed is Turing-complete, so no checker can decide every semantic property of every program. Zed's checker uses fixed procedures of its own, and it never runs the program's code to find out what it does. Each check ends in one of three outcomes: proved, refuted with a counterexample, or undecided.

An undecided check is never treated as proved. If an index is not proved to be in range, it keeps `#outOfBounds` in its type, and the program must handle it. Verdicts do not depend on timing, the machine or declaration order.

Every build also warns about the definitions it cannot prove to terminate, and about those with no proven memory bound. `zedc build --total` rejects any definition not proved to terminate. A `?` in place of an expression marks a hole. Every build rejects a program that contains one, and reports the expected type and the names in scope.

## Every collection is a map

In Zed, an array, a key-value map, a list, the lines of a file and the history of a loop are all the same kind of value: a mapping from keys to values. A list of `n` numbers maps `int[0..<n]` to its elements. A partial map, defined only for some keys, has type `K ->? V`.

Indexing applies the map to a key. So you can index a function like a map, and compose a map like a function. Grouping, joining, sorting and reducing are operations on maps, and they work the same way on every kind of collection.

## The same floating-point bits on every machine

Floating-point addition is not associative, so a parallel sum split one way on 8 cores and another way on 16 can give different results. By default, every floating-point reduction in Zed uses a canonical tree whose shape depends only on the number of values, so the result is bit-identical at any core count.

The compiler never fuses a multiply and an add into a single rounding unless the program writes `fma`. Elementary functions such as `exp` and `sin` are correctly rounded.

The program can choose `compensated` summation for more accuracy at about 1.5 times the cost. Or it can choose `unordered` for speed, and then the type records that the result may vary.

## Facets

Units are one *facet*, a property attached to a value's type. Others include taint (whether a value came from untrusted input or holds a secret), order (how the values of a key type are sorted, for example, in descending order), and `inexact` (whether a floating-point value may have been rounded). One mechanism checks all of them, instead of a separate type system for each.

Dropping a facet must be explicit, and the compiler checks it:

```zed
n = 1200 with units("m");
label = "${n}";                              // "1200 m"
column = "${n without units("m")}";          // "1200"
```

## Secrets and untrusted input

A value from an untrusted input carries a taint facet. It follows the value through every computation, including implicit flows through a branch on the value, until the value passes through a declared sanitizer.

With secret keys, the problem is different: code can leak them through the branches it takes and the memory it touches. Code marked `@cryptosafe(#secret)` is checked, down to the machine code, to ensure that its branches and memory accesses do not depend on its secret values. It also wipes those secrets from memory when it returns. A secret is marked by its type:

```zed
type SecretByte = u8 with taint(#secret);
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

An evaluation that exceeds the build's budgets is left until run time, when it gives the same value. This evaluator is separate from the checker, which never runs the program's code. A program can also compile code at run time with `compile`.

## Calling foreign code

Suppose a C function hands Zed a null pointer, or a misaligned one. At Zed's boundary with C, a misaligned pointer stops the program with a fixed exit status, and a null pointer where the type allows none gives `#invalid`. What no read can check, such as the layout of a foreign struct, is part of the foreign declaration's stated assumptions, and the build lists them.

An argument is lent to C only for the call, unless its declaration says that C keeps it. A pointer that C returns is copied, unless its type names the function that releases it. The floating-point environment is restored after the call returns.

A foreign library can run in a separate process (`isolate: true`), which turns a crash in the library into a value such as `#signal`. It can also be confined by an operating-system sandbox with `restrict`. Zed code can also be exported to C with a generated header.

## Grammars

Hand-written parsers and printers for the same format tend to drift apart. In Zed, one grammar declaration on a struct gives both a parser and a printer for it, and printing a value and then parsing the text gives back the same value. For that to hold, the text printed by each alternative must parse back to that alternative. The checker verifies this where it can, and the build reports where the checker cannot.

## Laws and proofs

A program can state a law:

```zed
law addComm(a: int, b: int) = a + b == b + a;
```

The checker tries to prove the law by exhaustive checking on small types, rewriting and induction. When it refutes the law, the build fails with a counterexample. Associativity of `f64` addition, for instance, is refuted at 0.1, 0.2 and 0.3.

Where the checker cannot find a proof, you can write one as a chain of equal expressions, and a small proof checker verifies it:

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

## Targets

Version 1 targets native code for multicore CPUs and WebAssembly, and the first release runs on Linux x86-64. The compiler's intermediate representation is designed to carry what GPUs, clusters and synthesized hardware need, but those targets will be implemented later. Microcontroller support is also planned.

## Symbolic math and differentiation

A planned feature lets a program read a function as its source expression and manipulate it symbolically:

```zed
p = ((x: rat) -> (x + 1r)^2)::source;
e = expand(p);
d = derivative(p);
```

Automatic differentiation, with `gradient`, is also planned, and a function with a corner gives `#notDifferentiable` at that point.

## What Zed leaves out

Zed is not object-oriented. It has structs and interfaces, and method-call syntax is shorthand for a function call.

It has no dependent types and no effect annotations. Ports take the place of effect annotations. The checker computes what it needs, so you write a proof only where the checker cannot find one.

It is neither lazy nor strict by default: the compiler chooses the evaluation order from the dependency graph. And although category theory shapes the compiler's internals, programs are written in ordinary syntax.
