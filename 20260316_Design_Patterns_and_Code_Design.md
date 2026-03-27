type: Atomic_Note
tags: [design-patterns, code-design, clean-code]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Design_Patterns]]"]

# Design Patterns & Code Design

> Context: High-density answers for core software engineering principles.

## Design Patterns

**Globals Are Evil:** Global/static objects introduce hidden dependencies, make state unpredictable, and break parallel execution. *Example*: `static int count = 0;` shared across threads leads to race conditions.
**Inversion of Control (IoC):** Shifts the responsibility of creating and wiring dependencies away from the consuming class, usually to a container. It decouples implementation from instantiation, enabling easy testing/mocking.
**Law of Demeter:** "Don't talk to strangers." Code: `customer.getWallet().deduct(10)` (violates) vs `customer.pay(10)` (respects). It prevents structural coupling to nested objects.
**Active-Record vs Data-Mapper:** 
- *Active-Record*: The domain model encapsulates DB access (e.g., `user.save()`). Pitfall: tight coupling between logic and schema; violates Single Responsibility.
- *Data-Mapper*: Separates domain objects from DB logic. Use Active-Record for simple CRUD apps; Data-Mapper for complex domain logic (Domain-Driven Design).
**Billion Dollar Mistake (Null):** Nulls force defensive checks everywhere. Fixes: Null Object Pattern (returning a no-op implementation instead of null) or Option/Maybe monads (`Optional<T>`) which force the caller to explicitly handle absence.
**Inheritance vs Composition:** Composition > Inheritance because inheritance creates rigid, fragile hierarchies and tight coupling (the Gorilla/Banana problem). Composition builds behavior from small, interchangeable parts.
**Anti-Corruption Layer:** A translation layer between different subsystems (often legacy and modern) that prevents the legacy system's model from polluting the modern domain model.
**Singleton (Thread-Safe):** Use a private constructor and a volatile static instance with double-checked locking, or simply rely on the language's guarantee (e.g., Enum singleton in Java, or static initialization block).
**Data Abstraction:** Hiding implementation details. Violation: `class Stack { public List items; }`. Fix: `class Stack { private List items; public void push(Object o)... }`.
**DRY:** Don't Repeat Yourself. Copy-pasted logic makes maintenance a nightmare. Extract duplicate logic into shared, generalized functions/modules.
**Dependency Hell:** When nested transitive dependencies conflict (e.g., A needs Lib v1, B needs Lib v2). Solved via Semantic Versioning, lockfiles, or modular encapsulation (OSGi, Docker).
**Goto is Evil:** Goto produces "spaghetti code" by disrupting logical flow and making program state impossible to trace mentally. Structured programming (loops, conditionals) replaced it.
**Robustness Principle (Postel's Law):** "Be conservative in what you send, liberal in what you accept." It ensures systems remain interoperable even if protocols drift slightly or implementations vary in strictness.
**Separation of Concerns:** Splitting a program so each module addresses one specific job (e.g., UI, logic, DB). MVC is the classic example.

## Code Design

**High Cohesion, Loose Coupling:** High cohesion = code that changes together stays together (focused purpose). Loose coupling = modules don't depend heavily on each other's internals. It's achieved through abstractions (interfaces) and Single Responsibility.
**Index 0:** Started with C/BCPL as memory offsets. The index is the "distance" from the start of the memory block.
**TDD:** Test-Driven Development forces you to design testable code (which implies loose coupling, clear interfaces) *before* implementation, turning tests into executable specifications.
**Cohesion vs Coupling:** Cohesion is the internal glue of a module; coupling is the external glue between modules.
**Refactoring:** Restructuring code to improve internal design without changing external behavior. Useful for paying down technical debt.
**Code Comments:** Often a "code smell." If you need a comment to explain *what* the code does, the code is poorly named or structured. Comments should explain *why*.
**Design vs Architecture:** Architecture is the high-level skeleton and critical constraints (DB choice, microservices); design is the localized implementation (patterns, classes).
**Early Testing in TDD:** Writing the test first clarifies the API from the consumer's perspective before logic biases the design.
**Multiple Inheritance vs Interfaces:** Multiple inheritance causes the Diamond Problem (ambiguity in state/method resolution). Interfaces only inherit contracts, not state. Delegation explicitly passes work to a composed object, avoiding rigid parent-child relationships.
**Domain Logic in Stored Procedures:** Pros: Fast, close to data. Cons: Hard to version-control, hard to test, hard to migrate DBs, vendor lock-in.
**OOP Dominance:** It mapped well to human mental models of "things doing actions," and UI paradigms (windows, buttons) in the 80s/90s were perfectly modeled by stateful objects.
**Bad Design Symptoms:** Rigidity (hard to change), Fragility (changes break unrelated things), Immobility (hard to reuse), and Viscosity (doing things right is harder than doing a hack).