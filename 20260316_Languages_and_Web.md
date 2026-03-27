type: Atomic_Note
tags: [languages, web-development, programming-paradigms]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Languages]]"]

# Languages & Web Development

> Context: High-density answers for language paradigms and web development core concepts.

## Languages

**3 Worst Defects (Example: Java):** Verbosity, Type Erasure in Generics, Null Pointer Exceptions.
**Functional Programming Rise:** FP eliminates shared mutable state, solving concurrency inherently. Pure functions map outputs to inputs, making testing and parallelization trivial.
**Closures:** A function bound to its lexical environment (variables outside its scope). Useful for callbacks and encapsulation (similar to an object with one method).
**Generics:** Enables types to be parameters (e.g., `List<T>`). Useful for type safety without duplicating code for different classes.
**High-Order Functions:** Functions that accept functions as arguments or return them (e.g., `map`, `filter`, `reduce`).
**Loops vs Recursion:** `const sum = (arr) => arr.length === 0 ? 0 : arr[0] + sum(arr.slice(1));`. Loop modifies state (`let total`); recursion creates a new call frame using immutable structures. Tail recursion optimizes the call stack.
**First-Class Citizens:** Functions can be assigned to variables, passed, and returned. Critical for building FP compositions and event-driven architectures.
**Anonymous Functions:** `list.map(x => x*2)`. Useful for throwaway, single-use logic where naming adds noise.
**Static vs Dynamic Typing:** Static catches type errors at compile time (Enterprise software, huge codebases). Dynamic allows rapid prototyping but risks runtime type errors.
**Namespaces:** Prevent naming collisions. Alternative: deep module paths or unique prefixes.
**Interoperability:** Java and C# run on VMs (JVM, CLR). They interop via native interfaces (JNI) or platform-neutral protocols (gRPC, REST, Thrift).
**Hate for Java:** Verbose syntax, historical heavyweight enterprise frameworks (EJB), slow startup times, and checked exceptions.
**Good/Bad Languages:** Good languages have orthogonal features, clear idioms, strong community. Bad ones have unpredictable edge cases (e.g., JS `[] + {}`), verbose boilerplate, and poor tooling.
**Referential Transparency:** `const add = (a, b) => a + b` (transparent: same input = same output). `const addRandom = (a) => a + Math.random()` (opaque: depends on external state).
**Stack vs Heap:** Stack stores local variables and call frames (LIFO, fast). Heap stores dynamic objects (slower, requires GC/freeing). Stack overflow: infinite recursion exhausting the stack.
**Pattern Matching:** Like a structurally aware `switch` that extracts variables while matching forms (e.g., matching a `Some(value)` vs `None` in Rust/Scala).
**Exceptions vs Errors as Values:** Go/Rust avoid exceptions because exceptions break control flow. Returning errors as explicit values forces developers to handle them at the call site.
**Variance (Contravariance):** If `Cat` is an `Animal`, `TakeCare<Animal>` can accept a `Cat` (contravariant), but returning a `Cat` is covariant.
**Constructors and Interfaces:** Constructors define instantiation; interfaces define behavior after instantiation. You can't enforce how something is built via an interface.
**Node.js Hype:** JavaScript everywhere (front/back end), asynchronous non-blocking I/O made it excellent for real-time web sockets and high-concurrency APIs.
**Time-Traveling (Java):** Removing checked exceptions and implementing reified generics (no type erasure).
**Eliminating Null:** Use an `Option<T>` or `Result<T, E>` monad. Consequence: slightly more verbose but guarantees absolute safety from NPEs.

## Web Development

**1st vs 3rd Party Cookies:** 1st party is set by the site visited (keeps you logged in). 3rd party is set by trackers (ads). Browsers block 3rd party to preserve privacy.
**API Versioning:** URL path (`/v1/api`), headers (`Accept: application/vnd.company.v1+json`), or query parameters.
**SPAs (Backend perspective):** Disadvantage: initial payload size, SEO challenges (requires SSR), and complex state management on the client.
**Statelessness:** Crucial for horizontal scaling. If state is stored locally, the load balancer needs "sticky sessions." Stateless APIs use tokens (JWT) so any server can handle the request.
**REST vs SOAP:** REST for lightweight, standard CRUD via HTTP verbs. SOAP for complex enterprise contracts (WSDL) with built-in security and transaction compliance.
**MVC and MVVM:** MVC separates logic (Controller), UI (View), and data (Model). MVVM uses data-binding (ViewModel) to sync the View and Model automatically, prominent in Angular/React/WPF.