# Java cheats: Java 21 update plan

This plan brings the Java cheats up to date for Java 21, covering the whole core language and the most useful standard APIs.

It's based on a review of all 44 pages on 2026-11-30. The less certain claims and snippets were checked on JDK 21.0.4.

**Current state:** The cheats cover classic Java (about Java 8) well, plus `var`, switch expressions, records, and sealed types. The biggest gaps are generics, pattern matching, modules, and modern concurrency. Some existing pages also have errors, which should be fixed before new pages build on them.

## Working notes

- **Order:** work through the phases in order.
- **Versions:** Java 21 is the baseline. Numbers in parentheses, such as "(16)", are the Java version in which a feature became **final** or an API was added.
- **Line numbers:** links point to lines as they were at the time of the review. They will drift as pages are edited, so check the surrounding text before making a change.
- **Examples:** make each one compile on its own, or clearly mark it as a fragment or intentional error. They can then be checked automatically with `javac --release 21`.
- **Structure:** core language pages go in `language/`, and standard API pages go in `apis/`.
- **New pages:** add each one to [README.adoc](README.adoc).

## Phase 1: Fix errors

### 1.1 Code that doesn't compile

This excludes examples clearly meant to fail. The errors were reproduced with minimal test cases, except the duplicate declarations, which were found by reading.

- [x] **[sealed-classes.adoc:31-32](language/oop/sealed-classes.adoc#L31-L32):** a permitted class **must** directly extend its sealed parent, so `class D {}` is invalid. The comment says the opposite.
- [x] **[sealed-classes.adoc:46](language/oop/sealed-classes.adoc#L46):** sealed interface `Y` has no subtypes. Make it `non-sealed` or add one.
- [x] **[primitives.adoc:151](language/types/primitives.adoc#L151):** `'\u000d'` becomes a line break before parsing. Use `'\r'`, or `'A'` to show a Unicode escape.
- [x] **[collection.adoc:222](apis/structs/collection.adoc#L222):** an expression lambda can't contain `return`. Use `Comparator.comparingInt(s -> s.age)`, which also fixes this line's comparator bug (see 1.2).
- [x] **[stream.adoc:55-58](apis/structs/stream.adoc#L55-L58), [70](apis/structs/stream.adoc#L70):** `reduce()` returns an `Integer`, not a `Stream`. `sum` is redeclared on lines 58 and 70. The chain also reuses `stream`; start it from `numbers.stream()`.
- [x] **[record-classes.adoc:118](language/structs/record-classes.adoc#L118), [135](language/structs/record-classes.adoc#L135):** `id` doesn't exist. For a positive age, check `age <= 0`. This would also reject the earlier example's default age of 0, so choose one rule.
- [x] **[classes.adoc:173](language/oop/classes.adoc#L173):** `result` isn't declared.
- [x] **[loops.adoc:15-20](language/control-flow/loops.adoc#L15-L20):** everything after `while (true)` is unreachable. Put the infinite loop in its own snippet.
- [x] **[annotations.adoc:51](language/annotations/annotations.adoc#L51), [64-65](language/annotations/annotations.adoc#L64-L65):** the example claims to print "A", but `@Override` makes the typo a compile error. Show separate before and after versions.
- [x] **[maps.adoc:22-24](apis/structs/maps.adoc#L22-L24):** `students` is declared twice. Split the alternatives into separate snippets.
- [x] **[arrays.adoc:122-126](language/types/arrays.adoc#L122-L126):** `students` is declared twice. Split the alternatives into separate snippets.

### 1.2 Serious mistakes

- [x] **Comparators never return 0** ([collection.adoc:172-184](apis/structs/collection.adoc#L172-L184), [206](apis/structs/collection.adoc#L206), [222](apis/structs/collection.adoc#L222), [308](apis/structs/collection.adoc#L308)): this breaks the comparison contract. The same logic threw `Comparison method violates its general contract!` in **176 of 200** test sorts (500 values each, with many duplicates). Use `Integer.compare()`. The result means less than, equal to, or greater than, not "swap".
- [x] **`equals()` and `hashCode()`** ([tostring-hashcode.adoc:16-18](language/oop/tostring-hashcode.adoc#L16-L18), [73-78](language/oop/tostring-hashcode.adoc#L73-L78)): `equals()` doesn't call `hashCode()`; by default it compares identity. The default hash is an `int` that isn't guaranteed to be unique or based on field values. Equal objects must have equal hashes, but equal hashes don't mean equal objects.
- [x] **Default values** ([variables.adoc:35](language/types/variables.adoc#L35)): only fields and array elements get them. Reading an unassigned local variable is a compile error. There's also no `number` type.
- [x] **Strings** ([strings.adoc:12-18](language/types/strings.adoc#L12-L18), [45-49](language/types/strings.adoc#L45-L49), [64](language/types/strings.adoc#L64)): `new String()` creates a separate object, and a `char[]` isn't a `String`. Runtime concatenation doesn't automatically add its result to the string pool. The printed capacity is **22**, not 16.
- [x] **Overriding** ([method-overriding.adoc:3](language/oop/method-overriding.adoc#L3)): this is backwards. Subclass methods override **superclass** methods. `@Override` is also missing its closing backtick.
- [x] **Threads** ([threads.adoc:182](apis/concurrency/threads.adoc#L182), [253](apis/concurrency/threads.adoc#L253), [264-292](apis/concurrency/threads.adoc#L264-L292)):
  - Java's thread states are `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, and `TERMINATED`; there's no `RUNNING`. `sleep()` uses `TIMED_WAITING`.
  - After `notify()`, a thread must reacquire the monitor before it continues.
  - `stop()` now throws `UnsupportedOperationException`.
  - Thread-safe doesn't mean one thread at a time.
  - The keyword is `synchronized`, not `synchronization`.
- [x] **Exception advice** ([exceptions.adoc:52-55](language/errors/exceptions.adoc#L52-L55), [71-73](language/errors/exceptions.adoc#L71-L73), [97](language/errors/exceptions.adoc#L97), [99-101](language/errors/exceptions.adoc#L99-L101), [try-finally.adoc:70-73](language/errors/try-finally.adoc#L70-L73)):
  - Don't routinely catch unchecked exceptions or `Exception`. Fix programming errors, and catch exceptions where you can recover, add context, or handle them at an application boundary.
  - An uncaught exception ends its thread, not necessarily the program.
  - A checked exception must be caught or declared, so `throws` isn't just a SHOULD.
- [x] **Resource cleanup** ([try-finally.adoc:3](language/errors/try-finally.adoc#L3), [26](language/errors/try-finally.adoc#L26)): try-with-resources doesn't need `catch` or `finally`. In the older example, `reader` could be null in `finally`.
- [x] **Maps** ([maps.adoc:9-11](apis/structs/maps.adoc#L9-L11)): `Hashtable` is a legacy class and, unlike `HashMap`, rejects nulls. Use `ConcurrentHashMap` for concurrent access.
- [x] **Collections** ([collection.adoc:27](apis/structs/collection.adoc#L27), [40](apis/structs/collection.adoc#L40), [47-50](apis/structs/collection.adoc#L47-L50), [133](apis/structs/collection.adoc#L133)): `DeQueue` doesn't exist. `Deque` is an interface, implemented by classes such as `ArrayDeque`. Generics don't let collections store primitives. Some sets are ordered, including `LinkedHashSet`.
- [x] **Parallel streams** ([stream.adoc:64-67](apis/structs/stream.adoc#L64-L67)): `sorted()` is safe, though it can be expensive. The real risks are shared mutable state, interference with the source, and non-associative reductions.
- [x] **Records** ([record-classes.adoc:75](language/structs/record-classes.adoc#L75), [104-107](language/structs/record-classes.adoc#L104-L107), [141-143](language/structs/record-classes.adoc#L141-L143)): they became final in **16**, not 17. A non-canonical constructor must start by calling another constructor, not necessarily the canonical one. Drop the `Cloneable` advice, as immutable records rarely need cloning.
- [x] **Switch history** ([conditionals.adoc:56-57](language/control-flow/conditionals.adoc#L56-L57), [75](language/control-flow/conditionals.adoc#L75), [91](language/control-flow/conditionals.adoc#L91), [108](language/control-flow/conditionals.adoc#L108)): strings arrived in **7**; Java 5 added enums and wrapper types. Arrow labels, multiple labels per `case`, and switch expressions previewed in 12. `yield` previewed in 13, and all of them became final in **14**.

### 1.3 Smaller corrections

- [x] **[README.adoc:28](README.adoc#L28):** the sealed classes link ends in `.adoc.adoc`. It's the only broken page link in the index.
- [x] **[arithmetic.adoc:86-87](language/operators/arithmetic.adoc#L86-L87):** `7 % 3` is **1**, and the explanation has the operands backwards. `%` is remainder, so `-7 % 3` is `-1`, while `Math.floorMod(-7, 3)` is `2`.
- [x] **[type-conversion-and-casting.adoc:61](language/types/type-conversion-and-casting.adoc#L61), [86-88](language/types/type-conversion-and-casting.adoc#L86-L88):** integer narrowing keeps the low-order bits; it isn't just `% 256`. `(byte) 200` is `-56`. With `byte * byte`, the operands are promoted before multiplication.
- [x] **[primitives.adoc:14](language/types/primitives.adoc#L14), [42](language/types/primitives.adoc#L42), [90](language/types/primitives.adoc#L90):** primitive types aren't literals. `boolean` has no specified storage size, and `e` means exponent, not epsilon.
- [x] **[arrays.adoc:8](language/types/arrays.adoc#L8), [22](language/types/arrays.adoc#L22):** primitive arrays hold values, not references. Arrays are built into the language, not supplied by `java.lang` (see also [lines 4-5](language/types/arrays.adoc#L4-L5)). The class is `ArrayList`, not `ArrayLists`.
- [x] **[wrapper-classes.adoc:22-23](language/types/wrapper-classes.adoc#L22-L23):** boxing itself isn't deprecated. `new Integer()` is deprecated for removal, and by default gives a **warning**, not an error. Use `Integer.valueOf()`.
- [x] **[type-inference.adoc:6](language/types/type-inference.adoc#L6), [67-70](language/types/type-inference.adoc#L67-L70):** inference predates Java 8: generic methods had it in 5 and diamond in 7. Replace the raw `ArrayList` examples with `ArrayList<String>`.
- [x] **[classes.adoc:101-107](language/oop/classes.adoc#L101-L107):** constructors aren't the only way to initialize instance fields. Static initialization doesn't require `Class.forName()` either; calling a static method also triggers it, for example.
- [x] **[constructors.adoc:8](language/oop/constructors.adoc#L8):** this describes overloading, not variadic parameters.
- [x] **[super.adoc:3](language/oop/super.adoc#L3), [6-11](language/oop/super.adoc#L6-L11):** `super` is a keyword, not a function. Constructors starting with `this(...)` don't get an implicit `super()`, and neither does `Object`. An implicit call needs an accessible no-argument parent constructor.
- [x] **[sealed-classes.adoc:6-7](language/oop/sealed-classes.adoc#L6-L7), [15](language/oop/sealed-classes.adoc#L15), [27](language/oop/sealed-classes.adoc#L27):** abstract classes don't have to be extended, and `permits` isn't always required. The comment should say `C` can be extended by `F`. Records can implement sealed interfaces without a modifier because they're implicitly final (see also [lines 49-57](language/oop/sealed-classes.adoc#L49-L57)).
- [x] **[interfaces.adoc:5](language/oop/interfaces.adoc#L5), [19](language/oop/interfaces.adoc#L19), [41-42](language/oop/interfaces.adoc#L41-L42):** the three "types" are informal categories. Not all interface methods are abstract, public, or required in implementing classes.
- [x] **[inner-classes.adoc:36](language/oop/inner-classes.adoc#L36), [50](language/oop/inner-classes.adoc#L50):** "static inner class" should be "static nested class".
- [x] **[functional-interfaces.adoc:31](language/functional/functional-interfaces.adoc#L31):** the example is specifically an *anonymous* class.
- [x] **[lambda-expressions.adoc:38](language/functional/lambda-expressions.adoc#L38), [62](language/functional/lambda-expressions.adoc#L62):** lambdas aren't just shorthand for anonymous classes; `this` and scope work differently. The optional parentheses go around the parameter.
- [x] **[access-modifiers.adoc:6](language/oop/access-modifiers.adoc#L6):** this applies only to top-level classes. Across modules, `public` types also need an exported package and module readability.
- [x] **[enums.adoc:10](language/structs/enums.adoc#L10), [46-52](language/structs/enums.adoc#L46-L52), [86](language/structs/enums.adoc#L86):** enums directly extend `java.lang.Enum`. Avoid setters, because constants are shared across the program. Java 21 also allows `case Status.Running`.
- [x] **[platform.adoc:5](language/basics/platform.adoc#L5), [27](language/basics/platform.adoc#L27):** mention JIT compilation. The nested JRE diagram is dated: modern JDKs are modular, and many vendors no longer ship a separate JRE. `jlink` can build custom runtimes.
- [x] **[compilation-execution.adoc:14](language/basics/compilation-execution.adoc#L14), [27](language/basics/compilation-execution.adoc#L27):** `java` takes a class name, not a filename, unless you're launching source code. The second snippet should be marked `sh`. The single-file limit is correct for 21.
- [x] **[importing-packages.adoc:20](language/basics/importing-packages.adoc#L20):** `*` makes a package's accessible types available by simple name; it doesn't import `.java` files.
- [x] **[exceptions.adoc:61-63](language/errors/exceptions.adoc#L61-L63), [75](language/errors/exceptions.adoc#L75), [121](language/errors/exceptions.adoc#L121), [126-128](language/errors/exceptions.adoc#L126-L128):**
  - `ThreadDeath` is deprecated for removal.
  - `Throwable` and its direct custom subclasses are also checked, except `Error` and its subclasses.
  - The current MySQL driver is `com.mysql.cj.jdbc.Driver`, which normally loads automatically.
  - `main` can declare `throws`, which is fine for small tools. By default, an uncaught exception prints a stack trace.
- [x] **[console-input.adoc:5](apis/io/console-input.adoc#L5), [42](apis/io/console-input.adoc#L42), [48](apis/io/console-input.adoc#L48), [70](apis/io/console-input.adoc#L70):** `read()` returns a byte (0–255) or `-1` at end of input, not an ASCII character. Closing either reader also closes `System.in`, so later reads fail. `BufferReader` should be `BufferedReader`. Add `Console`, formatted output, and the `nextInt()`/`nextLine()` pitfall.

### 1.4 State the baseline

- [x] State the Java 21 baseline in [README.adoc](README.adoc), and label features with the version where they became **final**. Java 25 is a newer long-term support (LTS) release, but Java 21 is still a sensible baseline.

## Phase 2: Add the highest-priority language features

- [x] **Generics:** only collection usage and `<>` are covered. Add generic classes, methods, and constructors, bounds, wildcards (PECS: producer `extends`, consumer `super`), invariance, type erasure, raw types, heap pollution, and `@SafeVarargs`.
- [x] **Pattern matching:** `instanceof` isn't covered at all. Add its classic form, type patterns (16), and pattern scope.
- [x] **Record patterns (21):** nested deconstruction, and `var` or generic inference inside patterns.
- [x] **Pattern matching for `switch` (21):** type patterns, `when` guards, `case null`, `case null, default`, dominance, exhaustiveness, `MatchException`, and qualified enum constants. Include a sealed types + records example.
- [x] **Text blocks (15):** indentation rules, `\` line continuation, and `\s`.
- [x] **Method references:** all four kinds: static, bound instance, unbound instance, and constructor (including array constructors).
- [x] **Reorganize:** move lambdas and functional interfaces into a "Functional programming" section, alongside method references.

## Phase 3: Complete the core language

### 3.1 New pages

- [x] **Modules (9):** `module-info.java`, `requires` (`transitive`, `static`), `exports`, `opens`, `uses`/`provides`, and module path vs. classpath.
- [x] **Operators:** bitwise, shift (`<<`, `>>`, `>>>`), non-short-circuit `&`/`|`/`^`, all compound assignments (including their implicit cast), string `+`, precedence, and evaluation order.
- [x] **Methods:** varargs, pass-by-value, overload resolution, recursion, and `this` (including passing or returning it).
- [x] **Initialization:** field initializers, instance initializer blocks, and class and instance initialization order.
- [x] **Inheritance:** `extends`, field and static method hiding, and `super.method()`.
- [x] **Object equality:** `==` vs. `equals()`, and the `equals()`/`hashCode()` contract.
- [x] **Scope and names:** scope, shadowing, identifiers, and reserved vs. contextual keywords.
- [x] **Comments and Javadoc:** include `{@snippet}` (18).
- [x] **Other keywords:** `assert`, `transient`, `volatile`, `native`, and `strictfp` (redundant since 17).

### 3.2 Gaps in existing pages

- [x] **[Compilation](language/basics/compilation-execution.adoc):** classpath, `-d`, `--release`, packages, and JARs. Add compact source files to a "newer than 21" note.
- [x] **[Imports](language/basics/importing-packages.adoc):** static imports and name conflicts.
- [x] **[Variables](language/types/variables.adoc):** definite assignment, and local variables vs. fields.
- [x] **[Primitives](language/types/primitives.adoc):** overflow, floating-point precision, `NaN`/infinity, hexadecimal floating-point literals, and escape sequences. A `char` is a UTF-16 code unit, not always a full character.
- [x] **[Conversions](language/types/type-conversion-and-casting.adoc):** the full widening and narrowing rules, numeric promotion, constant narrowing, and reference casts (`ClassCastException`).
- [x] **[Wrapper classes](language/types/wrapper-classes.adoc):** the `Integer` cache (`==` is `true` for two boxed 127s, but `false` for 128s by default), and `NullPointerException` on unboxing null.
- [x] **[Arrays](language/types/arrays.adoc):** preferred `int[] a` syntax, array initializers, covariance (`ArrayStoreException`), cloning, and `Arrays` methods.
- [x] **[Type inference](language/types/type-inference.adoc):** `var` in loops, try-with-resources, and lambda parameters (11), plus where it isn't allowed and generic method/diamond inference.
- [x] **[Access](language/oop/access-modifiers.adoc):** private, protected, and package-private nested types, private constructors, nestmates (11), and the cross-package `protected` rule.
- [x] **[Nested types](language/oop/inner-classes.adoc):** local classes, capture, `Outer.this`, static members in inner classes (16), and local records, enums, and interfaces (16).
- [x] **[Interfaces](language/oop/interfaces.adoc):** default, static, and private (9) method examples, plus conflict resolution with `X.super.method()`.
- [x] **[Abstract classes](language/oop/abstract-classes.adoc):** constructors, state, and abstract class vs. interface.
- [x] **[Overriding](language/oop/method-overriding.adoc):** covariant return types, access and checked exception rules, and why static and private methods can't be overridden.
- [x] **[`final`](language/oop/final.adoc):** parameters, blank final fields, effectively final variables, compile-time constants, and why a final reference doesn't make its object immutable.
- [x] **[Lambdas](language/functional/lambda-expressions.adoc):** capture, the meaning of `this`, target typing, checked exceptions, and intersection casts.
- [x] **[Enums](language/structs/enums.adoc):** constant-specific bodies, abstract methods, interfaces, `valueOf()`, and implicit `final`/`sealed` rules.
- [x] **[Records](language/structs/record-classes.adoc):** shallow immutability, defensive copies, accessor overrides, static members, generic records, annotations on components, and restrictions (no extra instance fields or `extends`).
- [x] **[Sealed types](language/oop/sealed-classes.adoc):** optional `permits` in the same source file, same-module/package rules, record and enum implementations, and exhaustiveness.
- [x] **[Annotations](language/annotations/annotations.adoc):** custom annotations, elements and defaults, `@Retention`, `@Target`, `@Inherited`, `@Documented`, `@Repeatable`, type annotations, and built-ins such as `@SuppressWarnings`.
- [x] **Control flow ([conditionals](language/control-flow/conditionals.adoc), [loops](language/control-flow/loops.adoc)):** `break`, `continue`, labels, multiple `for` variables, fall-through, arrow vs. colon scope, and exhaustive switch expressions.
- [x] **[Exceptions](language/errors/exceptions.adoc):** multi-catch, precise rethrow, chaining, suppressed exceptions, helpful `NullPointerException` messages (14), and custom checked exceptions.
- [x] **[Try-with-resources](language/errors/try-finally.adoc):** multiple resources, close order, existing effectively final variables (9), and why not to `return` from `finally`.

## Phase 4: Update the main APIs

These and the Phase 5 APIs aren't language features. Phase 4 and the strings and text item in Phase 5 take priority because everyday Java relies on them.

### 4.1 Collections

Split [collection.adoc](apis/structs/collection.adoc) into smaller pages as part of this work.

- [ ] **Sequenced collections (21):** `SequencedCollection`, `SequencedSet`, and `SequencedMap` (`getFirst()`, `reversed()`, etc.).
- [ ] **Lists, sets, and queues:** `List/Set/Map.of()`, `copyOf()`, unmodifiable views vs. copies, `ArrayDeque`, `PriorityQueue`, fail-fast iteration, and `Comparator.comparing().thenComparing()`.
- [ ] **[Maps](apis/structs/maps.adoc):** `LinkedHashMap`, `TreeMap`, `EnumMap`, `ConcurrentHashMap`, `entrySet()`, `getOrDefault()`, `computeIfAbsent()`, and `merge()`.

### 4.2 Functional and streams

- [ ] **Functional:** `java.util.function` and `Optional`.
- [ ] **[Stream operations](apis/structs/stream.adoc):** lazy evaluation, `flatMap()`, `mapMulti()` (16), `toList()` (16), `takeWhile()`/`dropWhile()` (9), and primitive streams.
- [ ] **Collectors:** grouping, partitioning, and `teeing()` (12).

### 4.3 Concurrency

Split [threads.adoc](apis/concurrency/threads.adoc) into smaller pages as part of this work.

- [ ] **Virtual threads (21):** creation, one per task, don't pool them, and pinning. In Java 21, blocking inside `synchronized` can pin the carrier thread.
- [ ] **Tasks:** `ExecutorService` (`AutoCloseable` since 19), `Callable`, `Future`, and `CompletableFuture`.
- [ ] **Coordination:** the Java Memory Model (happens-before), `volatile`, atomics, locks, synchronizers, interruption, deadlock, `ThreadLocal`, and correct `wait()`/`notify()` use.

## Phase 5: Add other APIs, platform tools, and newer features

- [ ] **[Strings](language/types/strings.adoc) and text:** common `String` methods, including `isBlank()`, `strip()`, `lines()`, and `repeat()` (11), plus `formatted()` (15). Also cover `String.format()`, regex, `StringBuilder.repeat()` (21), and Unicode code points.
- [ ] **Math and objects:** `Math`, `BigInteger`/`BigDecimal`, `Objects`, and random generators (17).
- [ ] **Dates and times:** `java.time`.
- [ ] **Files and encoding:** `Path`/`Files`, and character encodings (UTF-8 by default since 18).
- [ ] **Other APIs:** serialization and its risks, `HttpClient` (11), reflection, and `System.Logger`.
- [ ] **[Platform](language/basics/platform.adoc):** JIT compilation, class loading, and memory and garbage collection (including generational ZGC in 21).
- [ ] **Platform tools:** `jar`, `javadoc`, `jdeps`, `jlink`, `jpackage`, and `jwebserver` (18).
- [ ] **Preview and newer features:** add a separate page for the features below.

### Keep out of the Java 21 baseline

These are **preview features in 21**, so they need `--enable-preview`:

| Feature | Status after 21 |
|---|---|
| Unnamed variables and patterns (`_`) | Final in 22 |
| Unnamed classes and instance `main` methods | Final in 25, as compact source files and instance `main` methods |
| Scoped values | Final in 25 |
| Structured concurrency | Still in preview in 25 |
| String templates | **Withdrawn**: previewed in 21 and 22, then removed in 23 |

The Foreign Function & Memory API was also in preview in 21 and became final in 22. The Vector API was still incubating in 21.
