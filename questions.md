# Java Backend — Question Bank
> Scenario-based questions modeled after the Capgemini L1 exam style.

---

## Section 1: OOP & Java Basics

**Q1.** An order management platform defines a base class `OrderProcessor` with a method `processOrder()`. A subclass `ExpressOrderProcessor` overrides this method to apply priority handling. At runtime, a variable declared as `OrderProcessor` is assigned an `ExpressOrderProcessor` instance and `processOrder()` is called. Which OOP principle governs which version of the method executes, and what is the underlying mechanism Java uses to resolve it?

- A. Encapsulation — the access modifier of the overriding method determines resolution at compile time
- B. **Runtime polymorphism — JVM uses dynamic dispatch to resolve the method on the actual object type** ✅
- C. Static binding — method resolution happens at compile time based on the declared reference type
- D. Constructor chaining — the super constructor determines which method body executes

> **Explanation:** Runtime polymorphism via dynamic dispatch means the JVM resolves the actual object type at runtime, not the reference type. This is the core of method overriding in Java.

---

**Q2.** A payment gateway service has a class `PaymentGateway` whose constructor accepts a `TransactionLogger` dependency. During a code review, a colleague observes that the logger is directly instantiated inside the constructor rather than passed in. Which encapsulation and design principle is violated, and what consequence does this have during unit testing of `PaymentGateway`?

- A. Open/Closed principle — the class cannot be extended without modification
- B. **Dependency inversion principle — the class is tightly coupled to a concrete logger, making it impossible to substitute a mock during testing** ✅
- C. Liskov substitution principle — the subclass breaks the contract of the parent class
- D. Single responsibility principle — the constructor is responsible for both initialization and logging

> **Explanation:** Directly instantiating dependencies inside a constructor violates DIP and tight-couples the class, making it untestable in isolation since you cannot inject a mock.

---

**Q3.** A logistics system models `Vehicle` as an abstract class with an abstract method `calculateFuelCost()`. Both `Truck` and `ElectricVan` extend `Vehicle`. A fleet manager service iterates a `List<Vehicle>` and calls `calculateFuelCost()` on each. During testing, an engineer attempts to instantiate `Vehicle` directly to verify shared behaviour. Which statement correctly describes why this fails and what the correct approach is?

- A. Abstract classes cannot have constructors, so instantiation always throws a compile-time error regardless of context
- B. **Abstract classes cannot be instantiated directly; a concrete subclass must be used, or an anonymous class can provide the abstract method body inline** ✅
- C. Abstract classes can only be instantiated via reflection using `Class.forName()` and `newInstance()`
- D. Abstract classes compile to interfaces at bytecode level, so no concrete implementation is needed

> **Explanation:** Abstract classes cannot be instantiated. You must use a concrete subclass or an anonymous class that provides the abstract method body.

---

**Q4.** A retail inventory system has a class `Product` with private fields `sku`, `price`, and `stock`. A junior developer exposes the `stock` field as public to allow direct mutation from multiple service classes. After a release, stock counts become inconsistent under concurrent updates. Which principle was violated, and what is the safest corrective design?

- A. Inheritance — the `Product` class should extend a base `InventoryItem` class to delegate stock management
- B. **Encapsulation — the field should be private with a synchronized setter or an `adjustStock(int delta)` method that controls mutation** ✅
- C. Polymorphism — the field should be made abstract so each subclass manages its own stock
- D. Abstraction — the entire `Product` class should be replaced with an interface

> **Explanation:** Encapsulation requires private fields with controlled access. A method like `adjustStock()` can include validation and synchronization, preventing inconsistent state.

---

**Q5.** A content delivery platform defines an interface `Streamable` with a default method `getBufferSize()` returning 1024. A class `VideoStream` implements `Streamable` and also extends `MediaFile`, which contains a concrete method `getBufferSize()` returning 2048. When a `VideoStream` instance calls `getBufferSize()`, which version executes, and why does Java resolve it this way?

- A. The interface default method executes because interfaces are checked before superclasses in the method resolution order
- B. **The superclass concrete method executes because class inheritance takes priority over interface default methods in Java's resolution order** ✅
- C. A compile-time ambiguity error is thrown because two definitions of the same method exist
- D. The method with the larger return value executes as Java prefers maximizing buffer allocation

> **Explanation:** Java's rule: class methods always win over interface default methods. So `MediaFile.getBufferSize()` returning 2048 executes on a `VideoStream` instance.

---

**Q6.** A bank application models accounts using a class hierarchy where `SavingsAccount` and `CurrentAccount` both extend `BankAccount`. A compliance service requires that all accounts expose `generateStatement()`. A developer marks this method abstract in `BankAccount` but forgets to implement it in `CurrentAccount`. What is the outcome and what must be done to resolve it?

- A. `CurrentAccount` silently inherits a no-op implementation from `BankAccount` and compiles without error
- B. **The compiler rejects `CurrentAccount` unless it either implements `generateStatement()` or is itself declared abstract** ✅
- C. Java generates a default stub returning `null` for unimplemented abstract methods in concrete subclasses
- D. The JVM throws `AbstractMethodError` only at the point where `generateStatement()` is first called at runtime

> **Explanation:** Any concrete class that extends an abstract class must implement all abstract methods, otherwise the compiler will refuse to compile it.

---

**Q7.** A subscription service uses constructor overloading in a `Subscription` class. A no-arg constructor sets a default plan, a one-arg constructor accepts a plan name, and a two-arg constructor accepts plan name and duration. A developer chains the two-arg constructor from the one-arg using `this()`. If the no-arg constructor also calls `this("BASIC")`, what is the consequence for object initialization order and what Java rule governs this pattern?

- A. Each constructor executes independently; calling `this()` copies state from a sibling constructor without affecting execution order
- B. **Constructor chaining via `this()` must be the first statement; Java guarantees a single constructor chain executes top-down on each object creation** ✅
- C. `this()` and `super()` can appear anywhere inside a constructor body as long as object fields are not accessed before them
- D. Constructor chaining is prohibited when more than two constructors are involved; a builder pattern must be used instead

> **Explanation:** `this()` must be the first statement in a constructor. Java guarantees only one constructor chain runs per instantiation, calling constructors in the chain order.

---

## Section 2: Collections Framework

**Q8.** A real-time analytics dashboard must maintain a list of incoming sensor event IDs in the order they were received, allow frequent insertions at arbitrary positions, and iterate over them to build a report. A developer chooses `ArrayList` for this purpose. After load testing, insertion performance degrades significantly. Which collection better suits this use case and why?

- A. `TreeSet` — it maintains sorted order automatically and provides O(log n) insertions
- B. **`LinkedList` — it provides O(1) insertions at arbitrary positions by pointer manipulation without shifting elements** ✅
- C. `HashSet` — it provides O(1) amortized insertion and retrieval with no duplicate IDs
- D. A plain array — it is faster than all collections because it avoids boxing overhead

> **Explanation:** `LinkedList` provides O(1) insertions at known positions because it only updates pointers. `ArrayList` requires shifting elements, which is O(n) for mid-list insertions.

---

**Q9.** A fraud detection service processes transaction records and must quickly determine whether a merchant ID has been flagged before, while also needing to iterate flagged IDs in the order they were first encountered for an audit report. A `HashSet<String>` is currently used. Which change correctly satisfies both the O(1) lookup requirement and the insertion-order iteration requirement?

- A. `TreeSet<String>` — it provides O(log n) lookup and iterates in natural sorted order
- B. A `HashMap<String, Boolean>` — using `true` as the value and iterating `keySet()` provides insertion-order iteration
- C. **`LinkedHashSet<String>` — it maintains insertion order internally while still offering O(1) average lookup** ✅
- D. A `PriorityQueue<String>` — it processes elements in priority order and supports contains() in O(1)

> **Explanation:** `LinkedHashSet` extends `HashSet` with a doubly linked list to maintain insertion order, giving you both O(1) average lookup and predictable iteration order.

---

**Q10.** An inventory aggregation service reads product records from multiple warehouse feeds and must group total stock quantities by product SKU, retaining the order in which SKUs were first encountered across feeds. The result is serialized to JSON and must match the encounter order for downstream consumers. Which Map implementation satisfies both aggregation and ordered serialization requirements?

- A. `HashMap<String, Integer>` — provides O(1) put/get and is sufficient since JSON serializers sort keys automatically
- B. `TreeMap<String, Integer>` — maintains keys in natural alphabetical order, which matches encounter order in most real datasets
- C. **`LinkedHashMap<String, Integer>` — maintains insertion order while providing O(1) average put/get, preserving SKU encounter order** ✅
- D. An `EnumMap` keyed by an SKU enum — provides the fastest access with predictable ordering

> **Explanation:** `LinkedHashMap` preserves insertion order unlike `HashMap`, and unlike `TreeMap` which sorts keys alphabetically rather than by encounter order.

---

**Q11.** A concurrent order processing system uses an `Iterator` to remove cancelled orders from an `ArrayList` during iteration inside a for-each loop. After deployment, the service intermittently throws `ConcurrentModificationException`. Which statement correctly identifies the root cause and the proper fix?

- A. The `ArrayList` is not thread-safe; the fix is to replace it with `CopyOnWriteArrayList` in all cases
- B. **Removing elements via the collection's `remove()` method during for-each iteration modifies the structural modification count, triggering `ConcurrentModificationException`; use `Iterator.remove()` instead** ✅
- C. The for-each loop caches the list size at the start; using a traditional index-based for loop and decrementing the index after removal is the only safe approach
- D. Java prohibits mutation of collections inside any loop construct; a second collection must always be used to collect items to remove, then `removeAll()` called after

> **Explanation:** For-each uses an Iterator internally. Calling the collection's own `remove()` during iteration modifies `modCount`, causing `ConcurrentModificationException`. Use `iterator.remove()` which updates the count safely.

---

**Q12.** A recommendation engine builds a sorted catalog of product scores where the same product may be scored multiple times and all scores must be retained. The iteration must always proceed from the lowest to the highest score for threshold filtering. A developer uses `TreeSet<Double>` to store scores. After testing, duplicate scores are silently discarded. Which data structure preserves all scores with automatic ascending-order iteration?

- A. Use `ArrayList<Double>` and call `Collections.sort()` before each iteration — sorting is O(n log n) and preserves duplicates
- B. Use a `TreeMap<Double, List<Product>>` to group products by score, iterating by key in ascending order
- C. **Use `PriorityQueue<Double>` which maintains a min-heap, dequeuing elements in ascending order while retaining duplicates** ✅
- D. Both A and C are valid; choose based on whether random access or streaming dequeue is needed

> **Explanation:** `PriorityQueue` is a min-heap that retains all elements including duplicates and polls them in ascending order. `TreeSet` eliminates duplicates via its comparator.

---

**Q13.** A product search service caches category-to-product-list mappings in a `HashMap`. During a load spike, multiple threads simultaneously compute and write values for missing keys, resulting in duplicate work and occasional data loss. A developer proposes using `putIfAbsent()` as a fix. Under which condition does `putIfAbsent()` on a plain `HashMap` still fail to prevent race conditions, and what is the correct thread-safe alternative?

- A. `putIfAbsent()` is atomic on `HashMap` and prevents races; the real problem is that the value computation itself is slow
- B. **On a plain `HashMap`, `putIfAbsent()` is not atomic — two threads can both pass the null-check before either writes; use `ConcurrentHashMap.computeIfAbsent()` instead** ✅
- C. Replace `HashMap` with `Hashtable` since all its methods are synchronized, making `put` and `get` atomic together
- D. Wrap the `HashMap` with `Collections.synchronizedMap()` and use `putIfAbsent()` inside a synchronized block

> **Explanation:** `HashMap` is not thread-safe. `putIfAbsent` on it is not atomic. `ConcurrentHashMap.computeIfAbsent()` atomically checks, computes, and inserts, preventing duplicate computation.

---

**Q14.** A billing aggregation pipeline receives a `List<Invoice>` and must produce a `Map` where each billing cycle (String) maps to the list of invoice amounts (`List<Double>`), preserving the order in which billing cycles first appear in the input list, and retaining all invoice amounts including duplicates. Which collector and map factory combination achieves this correctly?

- A. `Collectors.toMap(Invoice::getCycle, Invoice::getAmount)` — simple key-value mapping
- B. `Collectors.groupingBy(Invoice::getCycle)` — groups into a `HashMap` by default, which does not preserve insertion order
- C. **`Collectors.groupingBy(Invoice::getCycle, LinkedHashMap::new, Collectors.mapping(Invoice::getAmount, Collectors.toList()))` — groups into a `LinkedHashMap` preserving cycle encounter order** ✅
- D. A manual `forEach` with `computeIfAbsent` on a `LinkedHashMap` — the only correct approach since Streams cannot produce ordered grouped maps

> **Explanation:** `groupingBy` with a map factory of `LinkedHashMap::new` and a downstream `Collectors.mapping` collector achieves ordered grouping with all amounts retained.

---

## Section 3: Exception Handling

**Q15.** A payment processing service catches `SQLIntegrityConstraintViolationException` in the repository layer and wraps it into a domain-specific `DuplicatePaymentException` before propagating it to the service layer. The service layer maps it to a 409 HTTP response via `@ExceptionHandler`. During an incident, the on-call engineer needs the original database error for root-cause analysis but cannot find it in logs. Which design flaw caused this and what is the correct fix?

- A. The repository layer should propagate the raw SQL exception directly to the controller to preserve all diagnostic information
- B. **The `DuplicatePaymentException` was constructed without passing the original exception as the cause; always pass the caught exception to the wrapping exception's constructor to preserve the causal chain** ✅
- C. The service layer should catch the SQL exception directly and skip domain exception translation entirely
- D. The `@ExceptionHandler` is suppressing the original exception; it should re-throw it after logging

> **Explanation:** Always pass the original exception as the cause when wrapping: `new DuplicatePaymentException(message, original)`. This preserves the full stack trace for diagnostics.

---

**Q16.** A file export service uses try-with-resources to open a `FileOutputStream` and a `GZIPOutputStream` wrapping it. During export, the business logic throws an `IOException`. While closing `GZIPOutputStream`, a second `IOException` is thrown internally. The original business exception is caught by the calling code. Which statement correctly describes what happened to the close exception and how to retrieve it for investigation?

- A. The close exception replaces the original exception because resource cleanup always takes priority in try-with-resources
- B. **The close exception is automatically suppressed and attached to the primary exception; it can be retrieved via `primaryException.getSuppressed()`** ✅
- C. Both exceptions are lost; try-with-resources only guarantees that resources are closed, not that exceptions from closing are preserved
- D. The JVM logs the close exception independently to stderr and the primary exception propagates unchanged with no linkage

> **Explanation:** Java's try-with-resources suppresses secondary exceptions from `close()` calls and attaches them to the primary exception, retrievable via `getSuppressed()`.

---

**Q17.** A shipping rate calculator declares a method signature `double calculateRate(String origin, String destination) throws RateNotFoundException`. A junior developer wraps every call site in `try { ... } catch (Exception e) { return 0.0; }` to suppress the exception. During production, invalid routes silently return a zero rate and orders are shipped at no cost. Which exception handling principle is violated and what is the recommended corrective pattern?

- A. The method should throw a `RuntimeException` instead of a checked exception so callers are not required to handle it
- B. **Catching broad `Exception` and returning a default value silently swallows failures; callers should either handle `RateNotFoundException` meaningfully or let it propagate, optionally wrapping it in an unchecked exception with full context** ✅
- C. The method signature is wrong; business logic exceptions should always be logged and swallowed at the service boundary
- D. The fix is to add a finally block that logs the suppressed exception before returning the default value

> **Explanation:** Catching broad exceptions and returning defaults hides bugs. Handle exceptions specifically, add context when wrapping, and never swallow failures silently in business logic.

---

**Q18.** A microservice validates incoming order payloads before persisting them. When a required field is missing, the service throws an `IllegalArgumentException` with only a generic message `'Validation failed'`. In production, support engineers cannot identify which field caused the failure without reading source code. Which custom exception design best preserves diagnosability across controller, service, and log correlation boundaries?

- A. Replace the exception message with a JSON string containing all field errors so log parsers can extract them easily
- B. **Define a custom `ValidationException` carrying the field name, the rejected value, and the expected invariant, and ensure all three are included in the log message and API error response** ✅
- C. Use multiple exception types, one per field, so the stack trace class name identifies the failing field without needing a message
- D. Catch `IllegalArgumentException` at the controller and translate it to a 400 response; diagnostic information is irrelevant beyond the HTTP status code

> **Explanation:** A well-designed custom exception carries structured context (field name, value, invariant) to enable fast diagnosis without source code access.

---

**Q19.** An inventory reservation service uses a try-catch-finally block. The try block reserves stock and returns a confirmation ID. The finally block calls `releaseTemporaryLock()` which itself throws a `RuntimeException` due to a downstream timeout. The original confirmation ID return value is expected by the caller. What actually happens to the return value and the original exception context in this scenario?

- A. The finally block exception is silently suppressed and the confirmation ID is returned as expected
- B. **The finally block exception replaces the normal flow entirely; the confirmation ID is lost and the `RuntimeException` from `releaseTemporaryLock()` propagates to the caller** ✅
- C. Java queues both the return value and the finally exception; the caller receives a `MultipleReturnException` wrapping both
- D. The finally block runs in a separate thread and its exception does not affect the main return path

> **Explanation:** A `finally` block that throws replaces the normal return value. The original return value is discarded and the finally exception propagates — a common dangerous anti-pattern.

---

**Q20.** A document parsing service chains multiple transformation steps. Each step is a checked exception-throwing method. A developer wraps all steps in a single top-level catch block catching `Exception`, logs a generic error, and returns `Optional.empty()`. A quality engineer flags this in a code review. Which two specific risks does this design introduce in a production observability context?

- A. The catch block introduces a memory leak because exceptions hold references to their stack frames permanently
- B. **The generic catch loses the exception type and context needed to distinguish a transient network failure from a data corruption bug; and returning `Optional.empty()` silently discards the failure, making it invisible to callers who may proceed incorrectly** ✅
- C. Catching `Exception` at this level triggers a JVM security check that downgrades the thread priority permanently
- D. The `Optional.empty()` return forces callers to always throw `NoSuchElementException`, creating a secondary exception storm

> **Explanation:** Generic catches lose exception type context (needed to distinguish failure categories) and silent fallback values hide failures from callers, undermining observability.

---

## Section 4: Java 8+ Features — Part 1 (Lambdas, Functional Interfaces, Method References)

**Q21.** An order fulfillment service builds a stream processing pipeline that maps incoming request payloads, mutates a captured `RequestContext` object inside a lambda after the pipeline is constructed, and then executes terminal operations asynchronously through a shared executor during retry cycles. After a timeout recovery, downstream enrichment produces inconsistent data. Which lambda capture behavior explains this inconsistency?

- A. **Deferred stream evaluation exposes mutated captured state across asynchronous terminal execution boundaries** ✅
- B. Eager lambda invocation freezes captured values before pipeline construction completes inside the service
- C. Effective final variable enforcement clones mutable objects for each worker thread automatically
- D. ForkJoin scheduling preserves request context snapshots before intermediate operations execute within queues

> **Explanation:** Lambdas in Java capture the reference, not a snapshot. If the referenced object is mutated after capture but before async execution, the lambda sees the mutated state, causing inconsistency.

---

**Q22.** A notification routing engine must select a dispatch strategy at runtime based on channel type. The strategies are defined as method references on a `DispatchService` instance. A `Map<String, Consumer<Notification>>` stores the channel-to-strategy mapping. When a channel key is missing, the service must log a warning and use a fallback strategy without throwing. Which functional interface and `Map` method combination achieves this without explicit null checks?

- A. `Function<String, Notification>` with `map.get()` and a ternary null check before invocation
- B. **`Consumer<Notification>` stored in the map, retrieved with `map.getOrDefault(channel, fallbackConsumer)` and invoked directly** ✅
- C. `Predicate<String>` to test key presence, then `map.get()` only when `true` is returned
- D. `Supplier<Consumer<Notification>>` wrapping the fallback, called only when `map.computeIfAbsent()` returns null

> **Explanation:** `Consumer<Notification>` is the right functional interface for side-effect-only dispatch. `getOrDefault` avoids null checks by returning the fallback consumer when the key is absent.

---

**Q23.** A pricing rules engine applies a sequence of discount transformations to a base price. Each transformation is represented as a `Function<Double, Double>`. The business requires that transformations be composable in any order at runtime based on campaign configuration. A developer uses `Function.andThen()` to chain them. If a transformation throws an unchecked exception mid-chain, which part of the composed function propagates the exception and what is the impact on remaining transformations?

- A. The `andThen` composition wraps each step in a try-catch; remaining steps execute with a default value if one step fails
- B. **The exception propagates from the failing function immediately, unwinding the composed chain; no subsequent `andThen` step executes** ✅
- C. Java's functional composition guarantees atomic rollback of all prior transformations when any function in the chain throws
- D. The exception is captured in the returned `Function`'s result type and surfaces only when the caller inspects the output

> **Explanation:** `andThen` composed functions are not wrapped in exception handling. A runtime exception in any step propagates immediately and aborts the remaining chain.

---

**Q24.** A compliance audit service must filter a list of transaction records to retain only those flagged for review, then transform each retained record into an audit summary DTO, and finally count the total. A developer implements this as three separate for-loops with intermediate lists. A tech lead asks for a refactoring using lambda expressions and method references. Which pipeline structure is most idiomatic and avoids creating intermediate collections?

- A. `records.stream().filter(Transaction::isFlagged).map(AuditSummary::from).collect(Collectors.toList()).size()` — collects to a list first, then takes the size
- B. **`records.stream().filter(Transaction::isFlagged).map(AuditSummary::from).count()` — lazy pipeline with a terminal count operation, no intermediate collection** ✅
- C. `records.parallelStream().filter(Transaction::isFlagged).count()` — parallel stream avoids intermediate collections by processing in parallel
- D. Functional interfaces require intermediate collections; the three-loop approach is unavoidable for type safety

> **Explanation:** Streams are lazy. `filter().map().count()` evaluates the pipeline without any intermediate collection. The count terminal operation triggers evaluation.

---

**Q25.** A reporting service uses a `Predicate<Order>` to filter high-value orders and a separate `Predicate<Order>` to filter orders from premium customers. For one report, both conditions must hold; for another, either condition is sufficient. A developer wants to compose these predicates at runtime without rewriting them. Which `Predicate` composition methods achieve logical AND and logical OR respectively, and what is the return type?

- A. `combine()` and `merge()` — both return `boolean` directly
- B. **`.and()` and `.or()` — both return a new `Predicate<Order>` that can be stored, passed, or composed further** ✅
- C. `.filter()` and `.anyMatch()` — both operate at the stream level and return a `Stream<Order>`
- D. Predicates cannot be composed; a new lambda must be written for each combination of conditions

> **Explanation:** `Predicate.and()` and `Predicate.or()` return new `Predicate` instances, enabling runtime composition. They are lazy and reusable across multiple stream pipelines.

---

**Q26.** A customer onboarding workflow accepts a `String` username, converts it to lowercase, trims whitespace, and validates it against a regex. A developer wants to model this as a reusable composed `Function<String, String>` pipeline using method references where possible. If the validation step must signal failure differently from transformation failure, which design correctly separates concerns while maintaining composability?

- A. Use `Function.andThen()` for all three steps including validation; throw a `RuntimeException` from the validation function to break the chain on failure
- B. **Compose the two transformation steps with `Function.andThen()` producing a clean `Function<String, String>`, and apply the validation step separately as a `Predicate<String>` test before invocation** ✅
- C. Use a single `UnaryOperator<String>` that performs all three steps in sequence; validation failure sets a static flag
- D. Use `Consumer<String>` for each step and chain them with `Consumer.andThen()` since consumers are the correct type for pipeline stages that transform data

> **Explanation:** Transformation and validation are different concerns. Compose transforms with `andThen()` into a `Function`, then test with `Predicate` separately. This keeps validation signalling clean and reusable.

---

## Section 5: Java 8+ Streams, Collectors & Optional

**Q27.** A billing aggregation pipeline receives a `List<Line>` of sales records. Each line carries a product name, quantity, unit price in cents, a boolean `reversed` flag, and must ignore reversed entries. The pipeline must compute total amount per product, sort results by total descending then product ascending, and join them as `'product=total'` pairs separated by `|`. The task requires a deterministic result from a parallel stream. Which design choice is critical to ensure determinism when using `parallelStream()`?

- A. Use `parallelStream()` with `collect(Collectors.toMap())` directly; parallel streams automatically serialize the final output
- B. Collect into a thread-safe `ConcurrentHashMap` via `groupingBy`, then stream the entry set for sorting and joining — shared mutable state in the collector guarantees order
- C. **Use `parallelStream().filter().collect(Collectors.groupingBy(..., Collectors.summingInt(...)))` into a `LinkedHashMap`, then stream the entry set sequentially for sorting and joining** ✅
- D. Replace `parallelStream()` with sequential `stream()` since deterministic sorted output from parallel streams is impossible

> **Explanation:** Grouping with `summingInt` into a map is a safe parallel operation. Sorting and joining must happen after on the sequential entry set stream to guarantee deterministic output.

---

**Q28.** A customer service platform exposes an API that returns an `Optional<CustomerProfile>` for a given customer ID. Callers need to extract the email address from the profile if present, convert it to uppercase, and return it, or return a default support email if the profile is absent or the email field itself is null or empty. Which `Optional` chain correctly handles all three absence cases without nested null checks?

- A. **`optional.map(CustomerProfile::getEmail).filter(e -> !e.isEmpty()).map(String::toUpperCase).orElse(DEFAULT_EMAIL)`** ✅
- B. First call `optional.isPresent()`, then `get()` and manually check email for null and empty before transforming
- C. Use `optional.get()` inside a try-catch `NoSuchElementException` and treat the exception as the absent case
- D. Use `optional.ifPresent(p -> result = p.getEmail().toUpperCase())` with a pre-initialized result variable set to the default

> **Explanation:** `map` safely short-circuits on empty Optional, `filter` removes empty strings, and `orElse` provides the default. This handles all three absence cases idiomatically.

---

**Q29.** A duplicate-key aggregation pipeline processes `List.of("B:4","A:3","B:5","C:2","A:6")`. It must retain first-key encounter order, sum duplicate numeric values, and join only entries with totals greater than seven as `'key=total'` pairs separated by commas. The reference implementation uses `Collectors.toMap` with `LinkedHashMap::new` and `Integer::sum`. An alternative uses `Collectors.toMap` with `TreeMap::new`. What output difference would the alternative produce?

- A. The `TreeMap` version produces the same output because sums are computed before sorting
- B. **The `TreeMap` version sorts keys alphabetically, producing `A=9,B=9` while the `LinkedHashMap` version preserves encounter order producing `B=9,A=9`** ✅
- C. The `TreeMap` version throws `DuplicateKeyException` because it does not support merge functions
- D. The `TreeMap` version joins all entries regardless of the filter condition because `TreeMap` bypasses stream intermediate operations

> **Explanation:** `TreeMap` sorts keys naturally (A before B), while `LinkedHashMap` preserves insertion (encounter) order. The filter `>7` applies to both, but iteration order differs.

---

**Q30.** A cache cleanup service must safely remove keys starting with `'A'` from a mutable `ArrayList` initialized as `new ArrayList<>(List.of("A1","B2","A3","C4"))` and print the remaining elements as `[B2, C4]`. The current implementation uses a for-each loop with `list.remove(key)` inside, causing `ConcurrentModificationException`. Which implementation safely removes matching keys and prints the correct result?

- A. Use a traditional index-based for-loop iterating forward; call `list.remove(i)` and increment `i` unconditionally — the loop counter compensates for index shifting automatically
- B. **Use `Iterator<String> it = list.iterator(); while(it.hasNext()) { if(it.next().startsWith("A")) it.remove(); }` — iterator removal is safe during traversal** ✅
- C. Use `List<String> retired = List.of("A"); keys.removeAll(retired)` — but this only removes exact matches, not prefix matches
- D. Use `list.stream().filter(k -> !k.startsWith("A")).collect(Collectors.toList())` and reassign — but the original list reference is unchanged for other holders

> **Explanation:** `Iterator.remove()` is the safe way to remove elements during traversal. It updates the internal modCount correctly, preventing `ConcurrentModificationException`.

---

**Q31.** A monthly review date generator starts from `LocalDate.of(2024, 1, 31)` — a leap year. It uses `IntStream.rangeClosed(1, 3).mapToObj(anchor::plusMonths).collect(Collectors.toList())` to generate three dates. What does `LocalDate.plusMonths` actually produce for Jan 31 + 1, + 2, and + 3 months in a 2024 leap year context, and which option correctly reflects this output?

- A. Feb 28, Mar 31, Apr 30 — `plusMonths` always caps at 28 for February regardless of leap year status
- B. **Feb 29, Mar 31, Apr 30 — `plusMonths` adjusts to the last valid day of each target month; 2024 is a leap year so Feb has 29 days** ✅
- C. Feb 29, Mar 29, Apr 29 — `plusMonths` preserves the day-of-month from the adjusted February result in subsequent additions
- D. Feb 28, Mar 28, Apr 28 — `plusMonths` anchors to the shortest month encountered and caps all subsequent results

> **Explanation:** `plusMonths` adjusts to the last valid day of the target month each time independently. Jan 31 + 1 month = Feb 29 (2024 leap year), + 2 months = Mar 31, + 3 months = Apr 30.

---

**Q32.** A token ingestion service splits the string `"ORD|*|PENDING|*||*|A-19|*|"` using the literal delimiter `"|*|"`. The final empty segment is meaningful for downstream reconciliation. A developer uses `line.split(delimiter, -1)` but the delimiter contains regex metacharacters. Which implementation correctly splits only on the literal delimiter, preserves the trailing empty field, and uses a `StringJoiner` with `'#'` separator for reconstruction?

- A. Use `line.split(java.util.regex.Pattern.quote(delimiter))` without the `-1` limit — the default split drops trailing empty strings automatically
- B. **Use `line.split(java.util.regex.Pattern.quote(delimiter), -1)` with limit `-1` to preserve trailing empty fields, then reconstruct with `StringJoiner('#')`** ✅
- C. Use `line.split(delimiter, -1)` directly since the JVM escapes metacharacters in simple string delimiters automatically
- D. Use `line.split(java.util.regex.Pattern.quote(line), -1)` — quoting the entire line rather than the delimiter ensures literal matching

> **Explanation:** `Pattern.quote()` escapes all regex metacharacters. The limit `-1` prevents dropping trailing empty strings. Together they give correct literal splitting with all fields preserved.

---

**Q33.** A ledger class protects its internal `int[] slots` array by cloning on both construction and in the `snapshot()` method. External code creates a `Ledger` with `{3,5,7}`, mutates the original seed array index 1 to `50`, calls `snapshot()`, mutates the snapshot's index 0 to `99`, and calls `apply(2,-2)`. The print statement is `ledger.total() + ":" + ledger.snapshot()[0] + ":" + ledger.snapshot()[1]`. What is printed?

- A. 13:99:5 — snapshot mutations affect the ledger because clone is shallow for primitive arrays
- B. **13:3:5 — seed mutation after construction does not affect the ledger; snapshot mutations do not affect the ledger; apply modifies slot 2 from 7 to 5** ✅
- C. 8:3:50 — the seed mutation to index 1 propagates into the ledger after construction
- D. 99:99:50 — all mutations propagate because int arrays are always passed by reference in Java

> **Explanation:** Cloning on construction isolates the ledger from seed mutations. Cloning on snapshot isolates callers from ledger state. `apply(2,-2)` changes slot 2: 7-2=5. Total = 3+5+5=13. snapshot()[0]=3, [1]=5.

---

*End of question bank — 33 questions across 5 topics.*
