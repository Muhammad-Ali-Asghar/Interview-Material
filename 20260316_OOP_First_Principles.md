type: Atomic_Note
tags: [oop, object-oriented-programming, solid, design-patterns, interview-prep]
links: ["[[20260316_Design_Patterns_and_Code_Design]]", "[[Index_Interview_Prep]]"]

# OOP First Principles (Interview Cheatsheet)

> Context: What are the foundational principles of Object-Oriented Programming, and what are the "gotchas" that interviewers test for?

From the perspective of **Alan Kay** (who coined the term OOP) and **Robert C. Martin** (advocate of SOLID), OOP is not just about organizing code into classes; it is about managing dependencies and state changes across a large codebase.

Here are the 4 Pillars of OOP and the 5 SOLID Principles stripped down to their exact mechanical truths for interviews.

---

## Part 1: The 4 Pillars of OOP

### 1. Encapsulation (The Protective Shield)
**Definition:** Bundling the data (variables) and the code that acts on that data (methods) into a single unit (a class), and restricting direct access to some of the object's components.
**Interview Intuition:** Think of a medicine capsule. The chemicals are inside, you just swallow the capsule. In code, you make variables `private` and provide public `getters` or `setters`.
**Why it matters:** It prevents external code from putting your object into an invalid state (e.g., stopping a user from setting `bankAccount.balance = -500` directly).

### 2. Abstraction (The Dashboard)
**Definition:** Hiding the complex background implementation details and exposing only the essential, high-level operations to the user.
**Interview Intuition:** When you drive a car, you press the gas pedal (the abstraction). You don't manually inject fuel into the combustion chamber (the implementation).
**How it's done:** Using `Interfaces` or `Abstract Classes` that define *what* a system should do, without specifying *how* it does it.

### 3. Inheritance (The IS-A Relationship)
**Definition:** A mechanism where a new class derives properties and behaviors from an existing class.
**Interview Trap:** Interviewers love asking about the dangers of inheritance. Mention the **"Gorilla/Banana Problem"** (You wanted a banana, but you got a gorilla holding the banana, and the entire jungle). Deep inheritance trees become incredibly fragile.
**The Golden Rule:** Always favor **Composition** (HAS-A) over **Inheritance** (IS-A). Instead of `Car extends Engine`, use `Car has an Engine`.

### 4. Polymorphism (Many Forms)
**Definition:** The ability of different objects to respond to the exact same method call in their own unique way.
**Interview Intuition:** If you have an interface `Animal` with a method `speak()`, both `Dog` and `Cat` implement it. You can loop through a `List<Animal>` and call `speak()`, and Java will figure out dynamically whether to bark or meow.
**The Two Types:**
1. *Compile-time (Overloading):* Two methods with the same name but different parameters (e.g., `print(String)` vs `print(Int)`).
2. *Run-time (Overriding):* A child class providing a specific implementation of a method defined in its parent.

---

## Part 2: The SOLID Principles

These are the 5 architectural rules for maintaining clean OOP codebases.

### 1. S: Single Responsibility Principle (SRP)
**Rule:** A class should have one, and only one, reason to change.
**Violation:** A `User` class that calculates taxes, sends emails, and saves itself to the database.

### 2. O: Open/Closed Principle (OCP)
**Rule:** Classes should be open for extension, but closed for modification.
**Violation:** A huge `switch` statement checking `if (userType == "ADMIN")`. If you add a new user type, you have to modify existing, tested code.
**Fix:** Use Polymorphism. Make an `AbstractUser` class, and extend it with `AdminUser` and `GuestUser` providing their own logic.

### 3. L: Liskov Substitution Principle (LSP)
**Rule:** If `Class B` is a child of `Class A`, you should be able to replace `A` with `B` without breaking the program.
**Violation:** The classic Square/Rectangle problem. A Square inherits from Rectangle. But if a program calls `rectangle.setHeight(10)` and `rectangle.setWidth(5)`, a Square will break the laws of geometry because its width and height must always be equal. Therefore, a Square is *not* substitutable for a Rectangle.

### 4. I: Interface Segregation Principle (ISP)
**Rule:** No client should be forced to depend on methods it does not use.
**Violation:** An interface `Worker` with methods `work()` and `eat()`. If a `RobotWorker` implements this, it is forced to implement `eat()`, which makes no sense.
**Fix:** Split into two smaller interfaces: `Workable` and `Eatable`.

### 5. D: Dependency Inversion Principle (DIP)
**Rule:** High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces).
**Violation:** A `PaymentProcessor` class directly instantiating a `StripeAPI` class (`StripeAPI api = new StripeAPI()`).
**Fix:** The `PaymentProcessor` should take an interface `PaymentGateway` in its constructor (Dependency Injection). This allows you to easily swap Stripe for PayPal, or pass in a Mock Gateway for unit testing.