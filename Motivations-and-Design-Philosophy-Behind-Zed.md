*This page combines and updates two older articles: "The Flow Manifesto" (2010) and "Solving the Multicore Dilemma" (2012). The language was called Flow when those were written; it was renamed Zed in 2012. The reasoning below is the reasoning of those two articles, brought up to date with the current design, and with the places where the original articles were wrong corrected.*

> "Finding: There is no known alternative for sustaining growth in computing performance; however, no compelling programming paradigms for general parallel systems have yet emerged." (p.81)
>
> "Recommendation: Invest in research and development of programming methods that will enable efficient use of parallel systems not only by parallel systems experts but also by typical programmers" (p.99)
>
> -- *The Future of Computing Performance: Game Over or Next Level?* Fuller & Millett (Eds.); Committee on Sustaining Growth in Computing Performance, National Research Council, The National Academies Press, 2010

## HOW BAD IS THE MULTICORE DILEMMA?

Very few people are aware of the fact that the world has been headed for a massive software train-wreck for some time now: as per-core speeds plateau, we are not just headed toward a plateau in software speed, but, in our desire to continue the progress of Moore's Law, the human inability to write good multithreaded code is leading us toward an era of significantly buggier software.

When the first of these articles was written, in 2010, AMD had just launched the Opteron 6100, with 8 or 12 cores per chip. In October 2024, AMD launched the EPYC 9965, with 192 cores per chip, and Intel's Xeon 6 has 128. That is a 16-fold increase in the number of cores on one chip in 14 years -- and GPUs, which were a curiosity for general-purpose code in 2010, now hold most of the arithmetic capacity of many machines. Per-core speed, over the same 14 years, has improved only modestly by comparison.

The programming languages most people use have not kept up. The mainstream languages of 2024 are, for the purposes of parallelism, the mainstream languages of 2010 with better libraries: threads, locks, futures, async/await, parallel streams, actor frameworks. Every one of these asks the programmer to decide how to break up the work, and to get the synchronization right by hand. Most code is therefore still written to run on one core, and most of the 192 cores sit idle most of the time. The gap between what the hardware can do and what software actually does with it is wider now than it was in 2010, not narrower.

Paul Graham put the problem well in 2012:

> "6. Bring Back Moore's Law: The last 10 years have reminded us what Moore's Law actually says. Till about 2002 you could safely misinterpret it as promising that clock speeds would double every 18 months. Actually what it says is that circuit densities will double every 18 months. It used to seem pedantic to point that out. Not any more. Intel can no longer give us faster CPUs, just more of them.
>
> "This Moore's Law is not as good as the old one. Moore's Law used to mean that if your software was slow, all you had to do was wait, and the inexorable progress of hardware would solve your problems. Now if your software is slow you have to rewrite it to do more things in parallel, which is a lot more work than waiting.
>
> "It would be great if a startup could give us something of the old Moore's Law back, by writing software that could make a large number of CPUs look to the developer like one very fast CPU. There are several ways to approach this problem. The most ambitious is to try to do it automatically: to write a compiler that will parallelize our code for us. There's a name for this compiler, the sufficiently smart compiler, and it is a byword for impossibility. But is it really impossible? Is there no configuration of the bits in memory of a present day computer that is this compiler? If you really think so, you should try to prove it, because that would be an interesting result. And if it's not impossible but simply very hard, it might be worth trying to write it. The expected value would be high even if the chance of succeeding was low."
>
> -- Paul Graham, *Frighteningly Ambitious Startup Ideas*, March 2012

### The sufficiently smart compiler

Paul Graham is right, we need "the sufficiently smart compiler". It's the only way to solve the multicore dilemma -- better parallelization frameworks (java.util.concurrent, Hadoop and Spark, Erlang-style message passing, futures, async/await, OpenMP pragmas etc.) buy us some time, but they are not the long-term solution, because they require shoehorning our design into the way the framework works. We need to be able to continue writing programs that specify *what* we want done, not *how* to break up the workload into pieces that can be run in parallel -- the compiler should worry about that. Furthermore, parallelization decisions should be able to be made at every scale, from very fine-grained to very coarse-grained, in a manner transparent to the programmer: the unit of parallelization shouldn't be some framework data structure; the same approach to parallelization should apply to each and every part of a program.

To answer Paul Graham's question: no, writing "the sufficiently smart compiler" is not impossible. In fact, it can be built -- if and only if we minimally restrict the syntax and semantics of modern programming languages in one very specific way, described below. That means, I claim, that the sufficiently smart compiler cannot be built to handle the general case if we don't make that one change. Even though very, very smart compilers can no doubt be built for existing languages, they will handle only "most" cases, not all cases. I would hate to see the rat's nest of code required to intelligently parallelize most modern programming languages... and I would hate to trust my life to code that might fall over because a race condition slipped through, because the compiler, in all its complexity, gave incorrect guarantees about safety.

Another name for "the sufficiently smart compiler" is a compiler that is capable of *precise implicit parallelization*. It would also be nice if that compiler could target many different models of parallel computation, from multicore CPUs to vector units to GPUs to compute clusters, from the same source:

> **Holy Grail: "write once, parallelize anywhere"**

### Goals of Zed

1. **Solve the multicore dilemma:** provide ubiquitous implicit parallelization with close to zero programmer effort. Allocation of processors becomes the system's job, in the same way that garbage collection made allocation of memory the system's job. The only sequencing in a program is data dependency.
2. **Make the classic faults impossible to write,** not merely detectable: race conditions, deadlocks, null dereference, use before initialization, division by zero, out-of-bounds indexing and unhandled failure have no representation in the language.
3. **Optimize parallelization by algebra:** reorder and regroup computations using the tracked properties of functions (associativity, commutativity, identity elements and so on), so that the compiler can parallelize code that looks inherently serial, such as a fold.
4. **"Write once, parallelize anywhere":** the same Zed program runs on one core, on 192 cores, on a GPU or on a cluster. The compiler knows the cost of each computation as a function of its input sizes, so it can choose how to partition the work on machines with different computing speeds and communication costs.
5. **Precise automatic memory management:** no malloc/free, and no garbage collector. Memory is allocated when a value is about to be computed and released when its last reader is done with it, by looking at the edges of the data dependency graph.
6. **Deterministic results:** the same inputs give bit-identical outputs at any core count, floating-point results included.
7. **Incremental and reactive execution in the core:** when an input changes, only what depends on it is recomputed, and the result is always the same as recomputing from scratch.
8. **A rich type system that stays simple:** one set-theoretic type algebra (union, intersection, negation), with everything else a type might carry -- physical units, taint, order, uniqueness, cost, operator algebra -- attached as *facets* that ride on the same types, rather than as separate type systems.

Goals 1, 2, 4 and 5 were the goals of Flow in 2010. Goals 6, 7 and 8 came later, but as you will see below, they are consequences of the same single design decision, not separate features.

You will be able to use Zed without understanding any of the theory behind it, and it should "just work". However the theory behind Zed is critical to how it works, so it is presented below.

## BACKGROUND

### Pure functional languages are implicitly parallelizable

Pure functional programming languages are implicitly parallelizable by nature, because two different invocations of a function cannot interfere with each other -- there are no side effects. There are several compilers for pure functional programming languages that make use of this fact to execute different non-interdependent parts of a program (or applications of a function to different elements of a list or collection) in parallel.

For example, consider the following call to the function `map` in Haskell:

```haskell
y = map sum [[1,2,3], [4,5,6], [7,8,9]]
```

This invocation of `map` separately computes the sum of each of three sublists, i.e. it applies `sum` to the sublist `[1,2,3]`, then the sublist `[4,5,6]`, then the sublist `[7,8,9]`, and then builds a list out of the three results, producing `y = [6, 15, 24]`. There is no reason why, for longer sublists, each of these invocations of `sum` on a sublist couldn't be run in parallel with the others, because they don't depend upon each other, and can't interfere with each other.

Implicit parallelization works nicely in functional programming languages, and is provably safe -- but most programmers are not productive in pure functional programming languages, so they continue to get their work done in imperative programming languages like C/C++, Java, Python, JavaScript or Rust. This presents a problem if the solution to the multicore dilemma is supposed to be "just use a pure functional programming language".

### Imperative languages are not, in general, implicitly parallelizable

Imperative languages have side effects, meaning in the simplest case that calling a method twice with the same parameters may not return the same result both times, depending upon the value of some external state (e.g. a member variable of a class) that the method has access to.

The following code will return a different value each time if `addToTotal(5)` is called twice. Furthermore, the operation `+=` is not atomic, so in a multithreaded environment some values of `num` may be lost (not added to the total) if they are overwritten by another `+=` operation between the read, add and write steps -- and another race exists because `total` is read twice, once during `+=` and once by the `return` statement.

```java
public class Counter {
    // External state => addToTotal() has side effects
    private int total;
    // Not a pure function -- and not threadsafe either
    public int addToTotal(int num) {
        total += num;
        return total;
    }
}
```

Side effects make it hard for a compiler to predict ahead of time what the behavior of a function will be -- even in a single-threaded environment -- because the precise data dependencies in a program can't be known until runtime. More precisely, the only way of actually determining what exact decisions an imperative program will make on a given input (again, even in the single-threaded case) is to actually run the program. It is uncomputable in the general case to predict what an imperative program will do without running it: predicting the precise control flow in the general case is as hard as the halting problem.

Figuring out what a program's behavior will be is made even more difficult when you introduce multiple threads of execution. If you don't enforce an ordering between the computations running in different threads, you get race conditions, where a program may do two or more different things (one of them the intended behavior, another one crashing, or silently producing a wrong answer) depending on the exact order in which certain operations complete. This typically arises when the programmer confuses compile-time (static) and runtime (dynamic) data dependencies -- they refer to a specific variable in the source, and expect it to have a certain value at the time it is accessed, but the value of that variable changes underneath them before that time, or doesn't change to the value they are expecting until after they have read it.

### The real difference between imperative and functional programming languages: scatter vs. gather

Functional programming languages are typically defined as languages with pure functions (functions that do not have side effects), and imperative programming languages as languages that have side effects. But there is another way to look at the difference between the two: functional programming languages exhibit a "gather" or "pull" mode of computation, while imperative programming languages add to that a "scatter" or "push" mode of computation.

Functional programming languages pull values from the results of previous computations into the parameters of a function, compute something from those inputs, and present the results as the function's return value, which can subsequently be pulled into other computations. The return value of a specific function invocation is only computed once, and is only accessible for reading once it has been computed and finalized -- therefore functional programming languages deal with *values*, not *variables*. The simplest push operation in an imperative programming language is "write this value to this variable, and do it right now" -- and that write to one specific variable can be performed many times from within a single thread, or even from several different threads.

Consider the following Java code, which counts how many words of each length occur in an array of words:

```java
/** Produce a histogram of word lengths */
int[] histogram(String[] words, int maxLen) {
    int[] hist = new int[maxLen + 1];
    for (String w : words)
        hist[w.length()]++;
    return hist;
}
```

This effectively "scatters" incremental counts of +1 to the array location `hist[w.length()]` for each word `w`:

```mermaid
flowchart LR
    w1["&quot;a&quot;"] -- "+1" --> h1["hist[1]"]
    w2["&quot;zed&quot;"] -- "+1" --> h3["hist[3]"]
    w3["&quot;flow&quot;"] -- "+1" --> h4["hist[4]"]
    w4["&quot;the&quot;"] -- "+1" --> h3
    w5["&quot;cat&quot;"] -- "+1" --> h3
```

This is a very natural way to program, but it leads to code that can't easily be implicitly parallelized: the increment operation `++` is not atomic, so if the work were split across threads by chunks of the input array, the compiler would have to do some tricky things with thread-local storage to avoid both lost updates and lock contention.

(Note that this particular operation could still be performed in a similar way in a functional programming language, without too much loss of speed, by effectively reversing the direction of each arrow and turning a scatter into a gather: for each length `n`, count the words of length `n`. But this sort of inversion can be tricky to do, or tricky to do efficiently -- done naively, as here, it reads the whole input once per bucket.)

The key point though, from the point of view of parallelizability, is that as imperative code gets far more complicated than the simple example above, it becomes extremely complicated to write the heuristics that decide where to parallelize the code, and which operations are safe to run in parallel and which are not. You can pick the low-hanging fruit and make a compiler that parallelizes some things safely (and modern compilers do, with auto-vectorization and polyhedral loop optimization), but in the general case, for modern imperative languages, this is uncomputable -- i.e. impossible. If it's impossible, at the limit, to completely implicitly parallelize modern imperative languages, what then can be done?

Imperative programming languages allow us to indulge in one specific programming freedom that kills our ability to implicitly parallelize. It turns out that this is not just the ability to make use of side effects. To figure out what the specific issue is, we need to look more closely at the data dependency graph of a program.

### The data dependency graph of a program: DAGs and partial orders

The data dependency graph of a program is a diagram that shows which *values* (not variables) are required to compute which other values. Since some value `X` must be available before computing another value `Y` as `Y = f(X)`, and since values can't be defined circularly (e.g. `X = Y + 1` while at the same time `Y = X + 1`, where `X` and `Y` are values, not variables), the data dependency graph must be directed and acyclic -- it must have the structure of a directed acyclic graph (DAG), which is the same thing as a partial order.

(The 2010 and 2012 articles called this structure a "lattice", and talked about "lattice-based computing". That was wrong: a DAG is a partial order, but a partial order is a lattice only if every pair of nodes has a least upper bound and a greatest lower bound, and most dependency graphs do not have that property, even after unused nodes are trimmed. This page uses the correct terms, DAG and partial order.)

A DAG is a *partial* order, as opposed to a *total* order, because if there is no directed path (following the arrows) from node P to node Q, through zero or more other nodes, then the graph says nothing about whether P needs to be computed before Q or vice versa -- P could be computed before Q, or Q before P, or both at the same time, and it would not change the final output. In the example below, there is no defined order between `b`, `c` and `d`, so they can be computed in any order, as long as `a` is computed before any of `b`, `c` and `d`, and `e` is computed after both `b` and `c`, and so on.

```zed
a = 5;
b = f(a);
c = f(a * 2);
d = g(a) + f(a);
e = b + c;
h = d / e;
```

The data dependency graph of this program can be drawn as follows. (In this diagram the arrows point in the direction data flows, i.e. along the arrow of time: an arrow from `a` to `b` means `b` is computed from `a`.)

```mermaid
flowchart TD
    a --> b
    a --> c
    a --> d
    b --> e
    c --> e
    d --> h
    e --> h
```

According to this data dependency graph, the following is also a valid program that produces exactly the same result:

```zed
a = 5;
d = g(a) + f(a);
c = f(a * 2);
b = f(a);
e = b + c;
h = d / e;
```

In fact there are 3! = 6 valid single-threaded programs in total just from permuting `b`, `c` and `d`, all of which produce exactly the same result -- and more than that, because `d` can be computed before or after `e`, not just before or after `b` and `c` (there is no directed path from `d` to `e` or vice versa). Each of these equivalent programs is a sequential series of lines consistent with a topological sort of the data dependency DAG -- a *linear extension* of the partial order -- such that for any edge X→Y in the DAG, X comes before Y in the program.

### The linear order of program lines is (almost) completely artificial

This is familiar to programmers: you typically can't use a value or variable before it is defined. However, it also illustrates an incredibly interesting point: the programmer often has a lot of freedom to move lines around inside a program, within the ordering constraints, without affecting the computed result. Therefore, when we write code, the serialized order of the program lines is in most cases artificial -- the programmer is merely being asked to perform a topological sort in their head. Worse, that serialization throws away information: once the lines are in a total order, the compiler has to work to rediscover which orderings were real and which were accidents of writing. This obscures opportunities for parallelization.

The 2010 article concluded from this that a program's statements should be writable in *any* order, with the compiler sorting them. Zed does not do that, and I think the original conclusion was wrong. In Zed, a name must be defined above every line that uses it, within its block -- exactly the rule above. But in Zed that order is *for the reader*: it lets you read a block from top to bottom and never meet a name that hasn't been introduced yet, which matters a great deal more for understanding code than the freedom to scramble it. The order does *not* order evaluation: two lines with no dependency path between them may run at the same time, whatever their order in the text. So you still do the topological sort in your head, but only once, for the benefit of whoever reads your code next -- and the compiler never mistakes your sort for a constraint.

(An editor can still offer a graphical view of the same program, as a DAG, and it probably should. The textual order is one linear extension of the graph; the graph is the program.)

### Languages can be precisely implicitly parallelized if and only if the data dependency graph of a program can be determined statically

The true underlying data dependency graph of *values* in a program will always be a DAG because of the arrow of time, even if the graph of *variable references* that can be observed in a program's source is not a DAG (as is the case in general for imperative programming languages, where a loop that updates `x` refers to `x` both before and after it is updated).

For imperative languages, the true underlying data dependency graph of a program cannot be determined at compile time, i.e. statically, because it is impossible for a compiler to predict which write to a variable a given read will see without actually running the program. For functional programming languages, the data dependency graph can be known precisely at compile time, because the structure of the program *is* the data dependency DAG.

This is the actual, necessary and sufficient, underlying reason why functional programming languages are implicitly parallelizable and imperative programming languages are not. Implicit parallelizability only indirectly has to do with side effects.

## THE CURRENT VALUE OF A VARIABLE: CONSIDERED HARMFUL

### Crossing the chasm: implicit parallelization without the pain of functional programming

Programmers don't actually need side effects per se, they just need to be able to do certain things in natural ways: count things, accumulate results, update state in a loop, write output. Is it possible to build a programming language that feels imperative, but is just as implicitly parallelizable as a functional programming language?

To attempt this, we need to figure out the *minimal* way to restrict an imperative programming language such that the data dependency graph of every program in it can be statically determined.

One of the most basic tenets of any programming language is that you should be able to read the value of a variable. One of the most basic tenets of an imperative programming language is that you should be able to read the *current* value of a variable, with the understanding that that value can change over time, hence the term "variable". However, the ability to read the current value of a variable (as contrasted with reading a constant's single final value, or a variable's value at a specific stated time step) is precisely what prevents compilers of imperative languages from determining the exact data dependency graph of a program at compile time: the actual dependencies between data can't in general be known until the variables are actually read at runtime. (Notice that the data dependency graph depends on values, and not at all on variables.)

If reading a variable's current value is allowed in a language, then the topology of the data dependency graph is brittle. When a variable changes value, at that specific point in time a new node in the graph is conceptually created to hold the new value, and the dependency arrows of any as-yet uncomputed dependents are immediately detached from the old node and forced to point to the new node, while already-computed dependents still point to the old value, since they were computed from it. Referring to a variable can therefore imply several different and mutually exclusive data dependencies depending on exact timing, which is precisely what a race condition is. And because data dependencies can change at any time, it is not possible to know precisely when memory can be freed, and it is possible to drop the last reference to allocated memory, which gives you either higher memory overhead or memory leaks.

The `goto` statement (and the flowchart, by direct analogy) has been considered harmful since the early days of programming, and has been superseded by structured programming. However, while eliminating `goto` dramatically helped software safety in the single-core era, it is not enough for the multicore era. The ability to read the current value of a variable should also be considered harmful, because it makes it impossible to completely and correctly determine the data dependency graph of a program at compile time, which makes optimal implicit parallelization, with safety and ordering guarantees, impossible in the general case. The notion of "the current value of a variable" is to the data dependency graph of a parallel program as `goto` was to the control flow of a serial program. Most of the serious programmer errors that don't simply involve incorrect logic are caused by incorrectly enforcing or misinterpreting data dependency constraints.

Maybe a little obtusely, it turns out that Einstein was right: when observers are physically separated (implying that communication between them takes greater than zero time), simultaneity becomes a relative concept -- there is no absolute clock and no absolute "now" that is valid in all reference frames. Race conditions happen in imperative programs when correct partial orderings are not enforced, or when an ordering can't be guaranteed because of exactly this observer effect, of running code on multiple, non-omniscient cores at the same time. In a multithreaded program, simultaneity, i.e. the concept of "now", becomes a relative thing. Why should we expect to be able to get the value of a variable "now" in parallel programming without unexpected results? Data dependencies must instead be encoded explicitly and statically in the structure of the program itself, if a compiler is to give a guarantee that it can optimally and safely parallelize the program.

Following this logic, saying that a program's data dependency graph can be statically determined (and that, therefore, the program can be implicitly parallelized) is exactly the same as saying that there is no such thing as "now" in the program. Let me state that boldly:

> **The specific minimal way that an imperative programming language must be restricted to make programs written in that language precisely implicitly parallelizable is to make it impossible to read the current value of a variable.**

Whaaat?? Isn't that one of the most fundamental things you'd ever want to do in a programming language? If I didn't just lose my entire audience, then please bear with me. What's the alternative? There are three, and Zed supports all three:

1. **Read the only value that a name will ever have (immutability).** This is all that is allowed in pure functional programming languages -- you are dealing with values (constants), not variables. A value can't be used until it is computed, and once it is computed, it can't change. In Zed, `total = readings >< (+);` defines `total` once; there is no other value of `total` to see.

2. **Read the value of a variable at a specific time step.** Zed writes the value being read in the current step as `x`, the value being written for the next step as `x'`, and the value from `k` steps ago as `x[i-k]`. Each of these refers to exactly one computed value, never to "whatever `x` happens to be now", so the order of operations is precise. This is how Zed supports imperative-style loops while keeping the data dependency graph a DAG:

   ```zed
   sim = loop {
     initial pos = p0;
     initial vel = v0;
     pos' = pos + vel * dt;
     vel' = vel + a(pos) * dt;
     until pos'.x > bound;
   };
   ```

   Each step of this loop is one *generation*. `pos'` in one generation is `pos` in the next, so `pos` and `vel` look like variables that are updated in place, but every read names exactly which generation's value it reads. After the loop, `sim.pos` is the final position, and `sim::frames` is the whole history of positions and velocities, keyed by step number, if you ask for it.

3. **Push values to a collection whose contents are combined by a declared operation.** The simplest example is the histogram code above: for every word `w`, the value 1 is pushed to the bucket for `w.len`, and the contents of each bucket are combined by `+`. It doesn't matter what order the 1s arrive in, because addition is associative and commutative -- which makes this far more parallelizable than the original `hist[c]++`:

   ```zed
   hist: int ->? int with reducer((+));
   for w in words { hist[w.len] <- 1; };
   ```

   `<-` is the push operator. The declaration says that `hist` maps an `int` to an `int`, is defined only for some keys (`->?`), and combines the values pushed to one key with `+`. No reader can see `hist` until every push to it has been done, so there is never a half-finished histogram to observe.

There is one more alternative to the current value that people tend to forget, which is to not have a variable at all, and say what you mean directly:

```zed
histA = words.group(w -> w.len).count;
```

This groups the words by length and counts each group. It means exactly the same thing as the push version, and in fact the compiler turns both into the same internal form -- more on that below.

## THE FUNDAMENTAL PRINCIPLE OF ZED: The program is the data dependency graph

> **The Fundamental Principle of Zed is that, for a programming language to provide optimal implicit parallelization, its syntax should be restricted such that the program's source code directly and statically yields its data dependency graph.**

Using a reference to a value is what orders computation in Zed; nothing else does. This restriction lets the compiler reason directly about parallelism, memory lifetime and much more besides.

Many design aspects immediately cascade from this Fundamental Principle:

- **Values, not places.** By definition, nodes in a data dependency DAG represent specific values, and therefore must be immutable: a value cannot be read until it is initialized, and is immutable once it is initialized. Restated, at any moment every value has exactly one writer and no readers, or no writer and any number of readers, and completion is the only transition between the two. There are no mutable places in Zed, so there is nothing a data race could be *about*. "Change" is the arrival of new values under new time keys (generations), never the overwriting of old ones.
- **The order of computation is the partial order of the graph.** When there is no path through the DAG from one node to the other, the two nodes can be computed in parallel. The graph's partial order *is* the schedule.
- **No deadlocks.** Deadlocks require a cycle of waits, and a directed acyclic graph by definition has no cycles, so there is nothing a deadlock could be *on*. (One honest exception, which the original articles missed: a bounded queue between two parts of a program blocks its writer when it is full. If two paths from one writer meet again downstream, the queue capacities can close a cycle of waits that the value graph itself does not have. Zed treats this as an obligation on the declared queue bounds, which the checker has to discharge, rather than pretending it can't happen.)
- **No uninitialized reads.** It is not possible to access uninitialized memory, because an operation that reads a value isn't even scheduled to run until that value has been computed.
- **Precise memory management.** The order of memory allocation and release is also directly induced by the data dependency graph: the compiler knows exactly when memory needs to be allocated and when it can be released. There is no need for manual malloc/free, and no need for a garbage collector (more on this below).
- **Dead code is visible.** The graph can be pruned to remove values that nothing uses (anything that cannot reach an output), so computations that produce unused values are never run, and you can be warned about them.
- **Streaming.** The pruned graph can be seen as a streaming pipeline that data is pushed through as it is transformed from input into output. The same pipeline can be applied to each element of a (possibly infinite) stream, waiting on each element's availability, which gives you batch processing of data sets and event-stream processing from the same code.

This is related to earlier paradigms such as dataflow programming, but with Zed the single semantic restriction imposed on the language (the inability to read the current value of a variable) is as minimal as possible, while being both necessary and sufficient to provide the guarantees above. It restricts the syntax of the language as little as possible, so Zed code looks much more "normal" than dataflow languages usually do: names, assignments, loops, `if`, function calls.

The same DAG structure is everywhere once you look for it. Spreadsheets enforce it. SSA form (static single assignment), the internal form of nearly every optimizing compiler, rediscovers it inside the compiler. MapReduce, Spark and Flink schedule by it. Out-of-order CPUs spend a large part of their silicon reconstructing it at runtime: register renaming and branch prediction exist to *recover* the value graph that an imperative instruction stream destroyed. Every build system and every reactive UI framework re-implements a fragment of it. Mainstream languages force the programmer to serialize this DAG into a total order of statements over mutable places, and then the compiler and the CPU labor to re-extract the parallelism that the program text destroyed, while the programmer reintroduces concurrency by hand with threads and locks, creating the races and deadlocks that the DAG never contained. Zed refuses that round trip.

## PUSH AND PULL

### Two orientations of the same edge

Programs can be thought of as push or pull ("scatter" or "gather"). Functional programs gather values (operands) into function calls; imperative programs also scatter values, by pushing them to specific locations. All programs need both fan-out and fan-in: functional programs implement fan-out indirectly, by evaluating many different functions, or the same function many times with different parameters; imperative programs implement fan-out directly, by writing to many places.

In Zed, push and pull are *two orientations of the same edge* in the value graph, and the compiler converts between them mechanically. The push version of the histogram above and the gather version (`group` followed by `count`) elaborate to the same internal term. So you write whichever form is the clearest way to say what you mean, and the compiler decides which direction to actually run each edge in:

- **Pull** computes exactly what is demanded, but may recompute shared work unless it is memoized.
- **Push** never recomputes a value, but may compute values nobody reads, and must know its readers.

Dynamic programming shows the duality nicely: a table filled forward, row by row (push), and a memoized recursion from the requested corner (pull) are the same recurrence, run in two directions. Sparse demand favors pull with memoization; dense demand favors push.

### If-statements in push and pull

The 2010 article noted that `if` acts differently in the two orientations:

- In pull computation, an `if` simply selects the value it needs and ignores the other one. Lazy evaluation pulls computation through the graph as needed, so unused values are never calculated.
- In push computation, a value is pushed to one location or another depending on the condition (or, with a `then` block and no `else` block, pushed or not pushed). Every node in the graph must be complete before it is read, and can only be written once, so in the push model we must handle the case where a node does not receive a value at all, or receives values pushed from several places.

The second case is the interesting one. The target of one or more push operations receives zero or more values from one or more sources, so the value at that node is really a *collection* of zero or more values. The collection is finalized once all its sources have finished pushing everything they are going to push, and only then may it be read. Zed makes this safe with one rule: a push is legal if the compiler can prove the writers' target keys are disjoint (so each key still has exactly one writer), or if the target declares a reducer that says how several values for one key are combined. The reducer's algebra is checked: a reducer that is associative and commutative may combine values in any order and any grouping, so values can be combined as they arrive, in parallel; a reducer that is associative but not commutative (string concatenation, say) is folded in the order of the keys of the values being combined, which is always defined, because every collection in Zed has an order (its rank, its sequence order, or its key order). Nothing ever depends on the order in which values *arrive*. In fact, reduction is the only place in Zed where several values are merged into one result -- other operations combine the operands of one computation, or pair values up without merging them -- which is why the compiler can concentrate all its merge machinery in one place.

This is what makes "safe" parallel imperative programming possible in Zed: imperative-looking statements cannot cause race conditions. Programmers are used to writing imperative code, and many find it hard to get their head around using functional programming for real-world problems. Before Zed (or Flow), most truly implicitly parallelizing languages forced the programmer into a purely functional style, or offered no safety guarantees about the order of computation.

### Similarity to MapReduce

Note the similarity between the push operator and the way MapReduce works: in the histogram, values (here just the value 1) are pushed to specific keys (here the word length), and then everything sharing a key is reduced (here by `+`). Computing over a DAG with push operations effectively turns an *entire* program (not just a few manually parallelized operations) into a fine-grained MapReduce pipeline, with zero programmer effort. In 2010 the obvious cluster target was Hadoop; today it would be Spark or Flink, and the same reasoning applies to GPUs, where a reduction by key is one of the basic kernels. The resulting code can be run on the available cores, on a GPU or on a cluster, from the same source.

## MAKING ZED TURING-COMPLETE

Computation over a fixed-shape data dependency DAG terminates in finite time, as long as the operation at each node takes finite time. In fact the time complexity of a fixed DAG is quite easy to determine from the input data sizes (a fact Zed uses extensively for optimization, below). But a language whose programs all terminate is not Turing-complete, so more must be added to the language.

The Structured Program Theorem states that every computable function can be implemented by combining subprograms in only three ways:

1. Executing one subprogram, and then another subprogram (sequence)
2. Executing one of two subprograms according to the value of a boolean (selection)
3. Executing a subprogram until a boolean is true (repetition)

Condition 1 is provided directly by the dependency structure of the DAG: one value computed from another is sequenced after it.

Condition 2 is provided by `if` and `match`, in either orientation, as described above.

Condition 3 is the only condition that a fixed DAG does not provide. Zed provides it with *generations*: a loop is a sequence of steps, where the values of step `n+1` are computed from the values of step `n`, until a condition holds (or forever, for a loop that processes a stream). Generation `n+1` can't start until the values it reads from generation `n` exist, which enforces a strict order between the two -- but *within* one generation, everything that doesn't depend on something else runs in parallel, and parts of different generations that don't depend on each other can overlap. The unfolded graph, with one copy of the loop body per generation, is still a DAG, because each `x[t+1]` depends on `x[t]` and never the other way around. All the more common control flow constructs map onto this model.

A loop in Zed is a value. `sim.pos` above is the final position; `sim::frames` is the committed history, keyed by step number from 0; `sim::len` is the number of steps. Keeping the whole history is a decision about *retention*, not about meaning: if you only read `pos` and `pos'`, the compiler only keeps two copies (the 2010 article called this the "two-variable optimization"), and if you read `x[i-3]`, it keeps a window of four. The generated code is the in-place update loop you would have written by hand; the semantics is the clean one.

A loop like the one above may of course never terminate, and no compiler can decide that in general. Zed's checker says whether it can prove a program terminates (for example, every loop in it is bounded, or `main` declares a finite timeout), and says "undetermined" when it can't, rather than guessing in either direction.

The 2010 article also said "there is no stack!" in Flow. That is still true of the *semantics*: function calls and recursion are expansions of sub-graphs, and nothing in the meaning of a Zed program depends on a call stack. But the implementation can of course use the machine stack for calls where that is the cheapest way to run them, and Zed has an `@stack` annotation for controlling stack size where that matters. What never follows a stack discipline is the release of memory: values are released when the last reader of each one is done, which is generally not in last-in, first-out order.

## MEMORY WITHOUT A GARBAGE COLLECTOR

The fact that Zed eliminates the need for garbage collection and *also* eliminates the need for manual memory management (malloc/free, new/delete) is actually a very big deal. Just as programmers are bad at writing multithreaded code that is both maximally efficient and bug-free, so too are programmers bad at managing their own memory -- but garbage collection is only a half-baked improvement over manual memory management, and it becomes a crutch that programmers rely on rather than understanding the issues involved.

In Zed, release is read off the graph rather than discovered at run time:

- Where the last use of a value is known statically, its release is unconditional, at that point in the generated code, and no reference count exists at all. Fusion of adjacent operations removes most intermediate values before this even matters, since a fused intermediate is never allocated in the first place.
- Where the last use is not known statically (a value shared by several branches, say, only some of which run), the remainder is handled by reference counting -- and in Zed the reference counting is *exact*, because the value graph is acyclic.

That second point needs explaining. There is a nice theorem here, due to Bacon, Cheng and Rajan ("A Unified Theory of Garbage Collection", OOPSLA 2004): tracing collection and reference counting are two ways of computing the same thing, tracing computing a *least* fixed point and reference counting a *greatest* one, and the two differ only on cycles. Reference counting's one real weakness is that it leaks cyclic garbage. A Zed value graph has no cycles, so plain reference counting is exact in Zed: there is nothing for a tracing collector to find that the counts don't already know. Readiness to run and readiness to be released are in fact the same count, read from the two ends of an edge: a node is ready to compute when all its inputs exist, and ready to release when all its readers are done.

What about data that really is cyclic, like a graph with cycles in it, or a doubly-linked list? Zed represents it in one of two ways, never as pointers in a cycle: as a graph of *identifiers* (nodes and edges are values; an edge holds the ids of its ends), or in an *arena*, whose nodes all live and die with the arena. There is no tracing collector and no cycle collector anywhere in Zed.

### Why garbage collection is not the answer

Garbage collection was a helpful evolutionary step in programming language design. However we need to move on to something better, and the only truly better solution is precise, implicit memory allocation and release:

- **Garbage collection does not solve memory leaks.** As any Java programmer knows, it is trivially easy to hold a reference to a large object that is no longer needed for an arbitrarily long period of time; the collector has no way of predicting whether a referenced object might be used again. If you are dealing with large data objects in a garbage-collected language, you have to set references to them to null when you are finished with them, if the references aren't about to go out of scope. That is manual memory management by another name. In Zed, right after the last thing that could ever use an object uses it, it is released -- even if the scope that defined it is still active.
- **Garbage collection does not remove manual allocation.** When you build a nested data structure of given dimensions, you still have to iterate through it and allocate the outer and each of the inner containers yourself. In Zed you write the value (`sq = for i in 0..<n { i * i };`), and the compiler allocates it, usually in one block of the right size.
- **Garbage collection costs memory, and lots of it.** Hertz and Berger ("Quantifying the Performance of Garbage Collection vs. Explicit Memory Management", OOPSLA 2005) measured this carefully: "with five times as much memory, an Appel-style generational collector with a non-copying mature space matches the performance of reachability-based explicit memory management. With only three times as much memory, the collector runs on average 17% slower than explicit memory management. However, with only twice as much memory, garbage collection degrades performance by nearly 70%. When physical memory is scarce, paging causes garbage collection to run an order of magnitude slower than explicit memory management."
- **Garbage collection costs latency or cores.** In 2010 the pauses were the headline problem: tens of seconds on a large heap, with every thread stopped while the collector ran. JVM collectors have improved enormously since then -- the default collector has been G1 since Java 9, and ZGC and Shenandoah bring pauses under a millisecond -- but they do it by running the collector concurrently with the program, which costs CPU time on other cores and still more memory headroom. On a machine where you wanted those cores for your own work, that is not free.

### Memory and computation are one decision

Because every value is an immutable fact, "deleting" a value is just deciding not to keep it any longer; it can always be recomputed from its inputs. So memory management in Zed becomes a *retention policy*: for each value, keep it, or drop it and recompute it if it is needed again. That makes the trade between memory and recomputation one of the scheduler's ordinary choices, inside pure parts of the program, and it gives you checkpointing for free -- any value of the graph can be written out as the program runs, and the computation can be stopped and restarted from there.

## FAILURE IS DATA

The 2010 article described "exceptional values": domains are a union of their ordinary values and a (possibly empty) set of exceptional values, which flow through the program like any other data. That is exactly what Zed does, with the exceptional values now called *atoms*: `#outOfBounds`, `#divByZero`, `#notFound`, `#overflow` and so on, plus any you define yourself. An atom is an ordinary member of a union type. There are no exceptions to throw and no nulls.

- Reading `a[i]` from an array has the type `T | #outOfBounds`, unless the compiler can prove `i` is in range, in which case it is just `T`.
- Integer division has the type `(div) : ((int, int \ 0) -> int) & ((int, 0) -> #divByZero)`: if the denominator's type excludes 0, the result is an `int`; otherwise `#divByZero` is a possible result, and the program has to deal with it. (The 2010 article said "numerator" here, which was a slip -- it is the denominator that can't be zero.) In the a..h example above, `h = d / e` has type `int | #divByZero` unless the compiler can prove `e` is never 0.
- A missing value is a typed atom too, which the program must dispose of. `port = parse(text)?.server?.port else 8080;` reads a nested optional field, and falls back to 8080 if any step is missing.

Because the types are tracked exactly, atoms can't fall through the cracks: each one must be either handled (with `else` or `match`) or passed along, in which case it becomes part of the result's type, and whatever reads that result has to handle it. This lets data keep flowing through a very large pipeline with minimal global disruption from a local exceptional event, and it forces a problem to be dealt with as early as you choose, before it cascades into something hard to debug. **An exceptional value is just another value that flows through the pipeline like non-exceptional data.** Null pointer exceptions and segfaults have no representation: anything that might be missing is typed so, and must be handled explicitly.

Zed goes one step further than the 2010 article: an operation that can *only* produce an atom (a division whose denominator is always 0, say) is a compile error, since it can only be a mistake.

## MORPHISMS

### Category theory: sets, functions and maps

Category theory is the study of mappings (morphisms) between mathematical objects. In the category of sets, the objects are sets and the morphisms are functions. Because mathematical functions are the building blocks of computable functions, category theory provides rich tools for the study of programming languages, and Zed uses its basic ideas throughout. Each node of a Zed program's graph is a morphism, mapping from the product of the values of its inputs to its own value.

In this sense, a Zed program is like one big MapReduce pipeline: a MapReduce operation is basically just a morphism. And in Zed the idea goes further: **there is one semantic object, the morphism**, and almost everything in the language is a morphism read in some particular way.

- **A collection is a morphism with a key algebra.** An array is a morphism from an ordered, countable set of indices to its elements; a map is a morphism from its keys to its values; a list is a morphism from positions to elements. A text file read as lines is a morphism from line number (from 0) to string. A loop is a morphism from step number to the values of that step. All of them are read the same way.
- **A map is a memoized function, and a function can be read like a map.** You can index a function, and you can compose maps the same way you compose functions: `f(g(x))` with `f` and `g` both maps "pipes" the values of `g` through the keys of `f`. The `map` function of functional programming and the `for` loop of imperative programming then become the same thing as composition.
- **Composition reveals undefined cases.** When morphisms are composed, the compiler can tell whether the result is undefined for some inputs, by comparing the values one can produce with the keys the other accepts. If it can be, the missing case shows up as an atom in the result type (like `#notFound`), to be handled or passed along.
- **Joins, grouping and reduction are morphism operations.** `orders.join(payments, on: #orderId, kind: #left)` pairs up two morphisms on a shared key; `group` inverts a morphism (inverting a function from `A` to `B` gives a function from `B` to collections of `A` -- the 2010 article's "inverting a surjection" example, which is now just `group`); and `><` reduces a morphism's values with an operator.

Every value in a running program has a *keypath*: the tuple of keys that addresses it, through the loops, collections and generations that contain it. That keypath is unique, which is what makes Zed's provenance total: you can ask where any value came from, all the way back to the program's inputs.

### Tracking properties of values and functions

Properties of values and functions are tracked closely, so that they can be used both to check the program and to optimize it (as the Fortress language attempted to do, in 2010):

- **Ranges are part of types.** If `i` is in the range `[0, 10)` and `j = i + 1`, then `j` is in the range `[1, 11)`. This is how the compiler proves an index is in bounds, or a denominator is never zero.
- **The algebra of operators is tracked:** associativity, commutativity, idempotence, identity elements, distributivity, and so on. A user-defined operator can declare its algebra, and the declaration is checked.
- **Cost is part of the type:** `f::cost` is the cost of `f` as a function of the sizes of its inputs, and `@cost(...)` asserts a bound on it.
- **Order:** whether a collection's order is meaningful, and what it is.
- **Units, taint, uniqueness:** physical units (you can't add meters to seconds), whether a value came from an untrusted input, whether a value is referenced only once (so it can be updated in place safely).

In Zed these all live in one set-theoretic type system -- union, intersection and negation of types, with narrowing on `if` and `match` -- plus *facets*, which attach units, taint, order, uniqueness, cost and algebra to the same types rather than living in separate type systems. Zed deliberately has no dependent types and no effect annotations: everything the checker needs is computed by the checker, and the programmer is not asked to write proofs to get a program accepted.

The idea is the same one the 2010 article gave: if you understand the freedom you have to group or reorder computations in different ways, and if you understand the mathematical *meaning* (not just the effect) of composing computations in different ways, you get many more degrees of freedom over which to optimize.

### Two cautions

Category theory makes some things look easier than they are, and two cautions belong here. (They are drawn from Jean-Yves Girard's essay "The phantom of transparency", which argues against the belief that a mathematical framework already holds every answer, so that nothing is left to compute.)

First, **composition has a cost.** In category theory, as Girard puts it, "everything is free of charge". Two programs that are equal in meaning can differ enormously in running time. Zed keeps the meaning of a program (fixed by its algebra) and the plan for running it (with its cost) as two separate things, and no rewrite that preserves meaning is assumed to be free.

Second, **a function is a procedure, not its table.** "A map is a memoized function" is true, but building the whole table of a function because the meaning allows it is usually a terrible idea. Zed computes the part of the table that is actually asked for, and keeps it only as long as the caller needs it (with `@memoized` on a function, and memoization arenas that release the memo tables when the call that created them returns).

## OPTIMIZATION OF IMPLICIT PARALLELIZATION

Zed has several features that allow it not only to parallelize implicitly, but to do so unusually well.

- **Cost-based partitioning.** By tracking the cost of every function and every sub-graph, Zed can decide how to partition the work so that communication and synchronization overhead do not outweigh the speedup from parallelization. The compiler chooses the grain size and a strategy per region from a fixed catalog: a static list schedule (HEFT) where the cost of the work is known tightly, work-stealing where it depends on the data, vectorization, flattening of nested parallelism into segmented operations (for GPUs), pipelines over bounded queues, and partitioning by keypath across machines.
- **Switching between algorithms by input size, never by racing them.** The cost model lets the compiler choose between equivalent data structures or algorithms with different scaling curves -- for example, a serial version below some input size, where parallel overhead is too high, and a parallel version above it. The switch point is a measured crossover between two methods that give *identical* output, and both sides of it are tested. Zed never runs two methods at once and takes whichever finishes first: that makes the running time, and sometimes the result, depend on timing.
- **Associativity.** If a reduction's operator is associative, the reduction can be split into a tree: the string concatenation `"a" + "b" + "c" + "d" + "e" + "f" + "g" + "h"` can be computed as `("a" + "b" + "c" + "d") + ("e" + "f" + "g" + "h")`, with the two halves in parallel, and so on recursively. A loop over generations can be turned into a parallel scan the same way, by composing the transition functions of consecutive steps (function composition is associative).
- **Commutativity.** If the operator is also commutative, values can be combined as they arrive, in any order, so ordered data can be reordered on the fly without affecting the result. In general, the more ordering constraints that can be relaxed, the more parallelism is available, because you move further away from a total order. Combined, associativity and commutativity let many threads fold values from partitions of a collection in parallel and combine the partial results at the end -- with the compiler, not the programmer, establishing that this is safe. (Data Parallel Haskell's `foldP` offered a parallel fold for associative functions in 2010, but it was up to the programmer to guarantee the function was associative, and a special function had to be called.) By understanding the properties of functions, inherently serial operations like folds can be parallelized automatically and provably safely.
- **Floating point is the exception that proves the rule.** Floating-point addition is *not* associative: `(a + b) + c` and `a + (b + c)` can differ in the last bits, so a parallel sum that splits the work differently on different core counts gives different answers. The 2010 article glossed over this. Zed's answer is that every floating-point reduction uses a *canonical* balanced tree whose shape depends only on the data, not on the number of cores, so the result is bit-identical at any core count. If you want more accuracy, the `compensated` policy (Neumaier's compensated summation, on the same canonical tree) costs about 1.5 times as much; if you are willing to give up determinism for speed, you write `unordered`, and the loss of determinism shows up in the type.
- **Automatic memoization.** Based on cost analysis, memoization can be enabled for an expensive function when the number of calls is known to exceed the size of the set of inputs it is called on. The same machinery means that a file read as a morphism from line number to line, if it is accessed randomly rather than in order, gets a cache automatically.
- **Fusion.** Because the graph is known statically, adjacent operations can be fused into one loop (`words.map(w -> w.len) >< max` never builds the list of lengths), which removes both the work and the memory of the intermediate.
- **Partial evaluation.** Compile time and run time are one process, interrupted at different points. Anything that can be computed from what is known at compile time is computed then, by the same evaluator that runs the program. In Zed this one mechanism is what does type checking, specialization, serializers, reflection and metaprogramming, rather than six separate features.
- **Demand.** Because the graph is explicit, an infinite source is fine as long as only a finite part is demanded: `firstPrime = (for i in n.. { i }).where(isPrime).first;` only tests as many numbers as it needs.

The mathematically motivated optimization possibilities for Zed are endless. The checker and the optimizer are themselves written in Zed, as ordinary library code run by the partial evaluator, so new decision procedures and new rewrite rules can be added in the same language, and checked by the same kernel.

## DETERMINISM, WAVES AND INCREMENTAL EXECUTION

After the 2012 article was published, a reader, Dan Pologea, raised an important point in the comments. Take the diamond in the example above: `a` feeds `b` and `c`, and both feed `e`. If this graph runs as a pipeline over a stream of inputs, with the nodes perhaps on different machines, then `e` needs to combine the `b` and the `c` that came from the *same* `a`. If one output is lost or delayed, and outputs are matched by arrival order, `e` combines the wrong pair and the results are silently wrong. As he put it, "we need to preserve the waves (i.e. all the outputs produced at the same 'time')".

He was right, and my reply at the time (that blocking only needs to happen at points where paths converge) answered only half of the question. The full answer in Zed is that values are never matched by arrival order. Every value carries its keypath: which input, which generation, which element produced it. At a point of convergence, values are paired by keypath, not by when they turned up. The inputs that enter the program together form a *wave*, changes propagate through the graph in waves, and each wave's results are committed atomically: a reader sees either all of a wave's effects or none of them.

This gives Zed three properties that most parallel systems give up:

- **Deterministic parallelism.** The same inputs give bit-identical outputs at any core count, including floating-point reductions. The only sources of nondeterminism are listed explicitly in the language definition: the arrival order of input at ports (the outside world is not deterministic), interleaving at an output port that asks for it, operations on one file reached by two paths, the overlap of two process starts that nothing orders, resource exhaustion, and `unordered` reductions.
- **Incremental and reactive execution.** There is no current value of anything; every read of a changing quantity names the generation it reads. So when an input changes, only the values that depend on it are recomputed, and every incremental result is guaranteed to be the same as recomputing from scratch with the same pure function. Reactive programs (a user interface, a spreadsheet, a build system) are the same programs as batch programs, run as their inputs change.
- **Provenance, checkpointing and time travel.** No value is ever overwritten, so the past stays *addressable* even where it is no longer retained. You can write the value of any node, or all nodes, to a file as the program runs, and stop and restart the computation from that point. And because the inputs of every value are recorded, a debugger can step *backward* in time from a breakpoint, not just forward, and can tell you exactly where any value came from.

## THE CHECKER NEVER RUNS YOUR CODE

The 2012 article argued that predicting what an imperative program will do is as hard as the halting problem. That is still true, and it applies to Zed programs too: Zed is Turing-complete, so no checker can decide every property of every Zed program. So how can Zed promise that, for example, an index is in bounds?

The answer is that the checker never tries to predict what your program will do by running it, or by searching for a proof for as long as it takes. It *decides*, using fixed procedures of its own, each of which always finishes. The data dependency graph is the syntax, so there is nothing to predict about it. For each check (is this index in range? can this denominator be zero? can these two writers write the same key?) the result is one of three things: proved, refuted with a concrete counterexample, or not decided. "Not decided" is never treated as "false" (or as "true"): an index the checker cannot prove is in range keeps `#outOfBounds` in its type, and the program has to handle it; a push whose writers the checker cannot prove disjoint needs a reducer. The verdict is the same in every version of the compiler, independent of how clever some analysis could have been, so a program that compiles today compiles tomorrow.

This also means that no algorithm in the compiler or the runtime takes time exponential in the size of its input. Where a stronger analysis exists but would cost too much, the compiler gives the weaker answer and says so, rather than hanging.

## THE FIVE MAIN CHALLENGES OF PARALLELISM

*The Future of Computing Performance: Game Over or Next Level?*, p.82, states that there are five main challenges to parallelism:

1. Finding independent operations
2. Communicating between operations
3. Preserving locality between operations
4. Synchronizing operations
5. Balancing the load represented by the operations among the system resources

Challenges 1 and 4 are solved directly in Zed, because the data dependencies are explicit and known at compile time: independent operations are the ones with no path between them, and synchronization happens exactly at the points where paths converge, and nowhere else. (As I said in reply to Dan in 2012: blocking happens "vertically" in the DAG, at points of convergence, and there is no locking needed "in the horizontal direction".) Challenges 2, 3 and 5 are scheduling problems, and they become much easier for the compiler and runtime to solve once 1 and 4 are solved, because the cost of every node and every edge is known as a function of the input sizes, and the algebra of the operators says which regroupings are allowed. The partitioning can change at measured input-size crossovers, so that a good strategy is chosen for each input.

## WHAT THIS SOLVES

Often, a sign of a sound design decision is that it causes a great many other things to fall neatly into place. If we statically restrict a program's data dependency graph to be a DAG, a large number of longstanding problems in software engineering are solved in one go:

- **The multicore dilemma:** solved by scheduling computation in parallel according to the partial order of the program's graph, with the grain chosen by the cost model.
- **Parallelization across different architectures:** the compiler knows the cost of each operation on each kind of hardware, so it can generate a good parallelization strategy for each, from one intermediate representation.
- **Race conditions:** the DAG is a partial order over values, not variables, so there is no ambiguity in timing or ordering -- i.e. the "D" in "DAG" ensures there are no race conditions.
- **Deadlocks:** there can be no deadlocks, because there are no cycles -- i.e. the "A" in "DAG" ensures there are no deadlocks. (With the one exception above: bounded queues, whose capacity bounds the checker has to verify.)
- **Nondeterministic results:** outputs are bit-identical at any core count, floating point included.
- **Uninitialized memory:** it is impossible to read uninitialized memory, because an operation isn't scheduled until the values it reads are complete.
- **Manual memory management:** the compiler allocates and releases memory for you in exactly the right places in the generated code.
- **Dangling pointers:** it's impossible to refer to something after it has been released, because it wouldn't have been released if you still had a reference to it.
- **Double free:** it's impossible to release something twice, because the compiler releases each value exactly once.
- **Memory leaks:** it is impossible to leak memory in the traditional sense, because you can't lose a reference to memory that still needs to be read, and memory that will never be read again is released.
- **Holding memory longer than needed:** values are released as soon as their last reader is done, even if the scope that defined them is still active. Garbage collected languages can't solve this in general, because a collector can't anticipate whether a live reference will be used again.
- **Garbage collection pauses and memory overhead:** there is no garbage collector.
- **Null pointer exceptions, out-of-bounds errors, division by zero, unhandled exceptions:** these have no representation. Every possible failure is a typed value that must be handled or passed along, and the checker proves the cases that can't happen.
- **Incremental computation and caching:** recomputing only what changed, with a guarantee that the result is the same as recomputing everything, is built into the core.

Computing over a statically known DAG gives a completely general model of computation that scales from one core to many cores to GPUs to clusters: there's no reason you shouldn't be able to generate code for all of them from exactly the same source, giving programmers the Holy Grail ability to write once, parallelize anywhere.

## CONCLUSION

Zed requires the data dependency graph of a program to be determinable directly from its source code, which is equivalent to eliminating the concept of a variable's "current value". The resulting dependency graph is a DAG of morphisms, in the sense of category theory. That DAG is a partial order that directly yields a parallel execution plan for the different parts of the program, as well as a precise plan for allocating and releasing memory. By tracking the properties of values and functions -- their ranges, their algebra, their cost -- and applying basic category theory to them, Zed can safely parallelize code that looks inherently serial, choose its partitioning according to input sizes, and prove away the classic runtime faults. And by keeping time explicit (generations and waves instead of "now"), the same programs are deterministic, incremental and fully traceable.

None of these are separate features. Parallelism, memory management, determinism, incremental execution, provenance and the absence of races and deadlocks are one object -- the program's value-dependency graph -- read in different ways.

In 2010 there were 12 cores on a chip, and the case for this was strong. Today there are 192, and it is overwhelming. The Zed programming paradigm can enable us to build the next generation of programming languages, which solve the multicore dilemma by making efficient and safe use of many cores with close to zero extra programmer effort.

Hopefully this plays out as well in practice as in theory :-)

-- Luke Hutchison

## Related

- Fortress programming language
- Static single assignment form (SSA) and single-assignment languages: SISAL, pH (parallel Haskell), Id and I-structures
- Array and data-parallel programming: ZPL, Data Parallel Haskell, NESL, Intel Concurrent Collections (CnC), Java's ParallelArray and parallel streams
- Go's channels
- Dataflow programming: *Advances in Dataflow Programming Languages* (2004 review); *A history of data-flow languages* (1994); *Structured data-flow programming* (1982); CAJOLE (1981)
- Flow-based programming
- Dataflow systems: MapReduce, Spark, Flink
- D. Bacon, P. Cheng, V. Rajan, *A Unified Theory of Garbage Collection* (OOPSLA 2004)
- M. Hertz, E. Berger, *Quantifying the Performance of Garbage Collection vs. Explicit Memory Management* (OOPSLA 2005)
- J.-Y. Girard, *The phantom of transparency* (2008)
- P. Graham, *Frighteningly Ambitious Startup Ideas* (2012)
- S. H. Fuller, L. I. Millett (Eds.), *The Future of Computing Performance: Game Over or Next Level?* (National Academies Press)
