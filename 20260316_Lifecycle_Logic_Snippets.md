type: Atomic_Note
tags: [software-lifecycle, team-management, logic, code-snippets, security]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Software_Lifecycle]]"]

# Software Lifecycle, Logic & Snippets

> Context: High-density answers for management, logical puzzles, security basics, and refactoring snippets.

## Software Lifecycle & Team Management
**Agility:** The ability to rapidly adapt software to changing requirements by delivering small increments and gathering feedback frequently.
**Legacy Code:** Code without automated tests (Michael Feathers). You deal with it by writing characterization tests before refactoring the core logic (strangler fig pattern).
**ELI5 Legacy Code:** It's a Jenga tower. The more blocks (features) you pull out without replacing them properly, the more unstable it gets. Code quality is the foundation that prevents collapse.
**Kanban:** Visualize work, limit work in progress (WIP), manage flow. Predictable delivery over crunch-time heroics.
**Agile vs Waterfall:** Iterative cycles with continuous feedback vs sequential phases with final delivery at the end.
**Death by Meetings:** Implement "No Meeting" days. Require agendas, timeboxes, and optional attendance. Move status updates to async text.
**Late Projects:** Brooks's Law: "Adding manpower to a late software project makes it later." Cut scope, prioritize MVP features, simplify architecture.
**Agile Manifesto:** Emphasize that tools and contracts are secondary to team collaboration and building exactly what the customer actually needs.
**CTO Decisions:** Automate testing/deployment (CI/CD). Mandate blameless post-mortems. Establish technical debt budgets (e.g., 20% time).
**PMs:** Useful if they shield devs from organizational noise and translate vague business goals into actionable requirements.
**Team Organization:** Core hours for syncs (e.g., 10-2 PM). Async-first communication. Trust-based performance evaluation (outputs over hours).
**Turn Over:** Lack of autonomy, mastery, or purpose causes turnover. Provide mentorship, exciting tech challenges, and clear career progression ladders.

## Logic & Algorithms
**FIFO with LIFO:** Queue with two Stacks. Enqueue: Push to Stack1. Dequeue: If Stack2 empty, pop all from Stack1 to Stack2. Pop Stack2.
**Stack Overflow (Code):** `function recurse() { recurse(); } recurse();`
**Tail Recursive n!:** `function fact(n, acc = 1) { return n <= 1 ? acc : fact(n - 1, n * acc); }`
**Memory Leak (Code):** Appending event listeners continuously without removing them, or keeping objects in a static global `List` forever.
**Sorting Huge Files:** External Merge Sort. Divide 10GB into 1GB chunks, sort in memory, write to disk. Read sequentially from chunks and merge. For 10TB, use distributed MapReduce (Hadoop/Spark).
**Duplicates:** Hash the files (SHA-256). Files with identical sizes and hashes are duplicates.

## Security
**Security by Default:** Using parameterized queries (prevents SQL injection), encoding output (prevents XSS), CSRF tokens. It's a shared developer duty, though AppSec sets guardrails.
**Don't Invent Crypto:** Because attackers are infinitely creative. Use proven, peer-reviewed libraries (e.g., libsodium, bcrypt).
**2-FA:** Requires something you know (password) and something you have (TOTP token from an authenticator app, generated via HMAC).
**Confidential Data in Logs:** Redact PII/passwords before logging. Hash sensitive identifiers.
**SQL Injection (Code):** `SELECT * FROM users WHERE name = '` + input + `'`. Fix: `SELECT * FROM users WHERE name = ?` (Prepared Statements).
**XSS:** Injecting malicious JavaScript into a page viewed by other users. Fix: Sanitize/Escape all user inputs before rendering.
**CSRF:** Forging a request from a trusted user's browser (e.g., banking transfer). Fix: Anti-CSRF tokens embedded in forms that validate the origin.
**HTTPS:** Encrypts data in transit using TLS. Verifies server identity via certificates (prevents MITM).

## Code Snippets
**Beware the Closure:** Alert outputs `3` three times. `var` is function-scoped. By the time the click happens, the loop finished and `i` is 3. Fix: Use `let` (block-scoped) or an IIFE.
**Type Erasure (Java):** True. At runtime, both are just `ArrayList`. Generics are compile-time only.
**Memory Leak Snippet:** `elements[--size]` leaves the old reference sitting at `elements[size]`. The garbage collector cannot free it. Fix: `elements[size] = null;` before returning.
**Kill the witch (Switch refactor):** Polymorphism. Create a `ResponseStrategy` interface with `execute(input)` method. Map responses to strategies (e.g., `FailStrategy`, `OkStrategy`).
**Kill the if-chain:** Guard clauses (Return early). 
`if (FAILED(Operation1())) return OPERATION1FAILED;`
`if (FAILED(Operation2())) return OPERATION2FAILED;`
`return S_OK;`