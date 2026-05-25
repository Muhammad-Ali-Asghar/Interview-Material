type: Atomic_Note
tags: [oop, encapsulation, object-oriented-programming, java, interview-prep]
links: ["[[20260316_OOP_First_Principles]]", "[[20260525_OOP_Abstraction_In_Depth]]", "[[Index_OOP]]"]

# Encapsulation — Protecting State from Chaos

> Context: What is encapsulation, how does it differ from abstraction, and how is it enforced in code?

From the perspective of **Alan Kay** (who coined the term "object-oriented programming"), encapsulation is the essence of OOP: an object is a bundle of state and behavior that communicates with the outside world only through a narrow, well-defined interface. Nothing outside should reach in and touch the internals directly.

Encapsulation prevents external code from putting an object into an invalid state. It is the mechanism that makes abstraction *safe* to use.

---

## 1. The Core Idea

Encapsulation means bundling data (fields) and the code that operates on that data (methods) into a single unit, and controlling access to that data through access modifiers.

**Real-world analogy**: An ATM. You can deposit and withdraw money (the public interface). You cannot reach into the machine and physically grab the cash drawer (the private state). The machine enforces rules — it won't let you withdraw more than your balance.

**In code**: Fields are `private`. The class exposes public `getters` and `setters` (or better, behavior methods) that enforce invariants before allowing state changes.

---

## 2. The Mechanism: Access Modifiers

| Modifier | Visibility | When to use |
|----------|-----------|-------------|
| `private` | Same class only | Fields, internal helper methods |
| `package-private` (default) | Same package | Internal utility that other classes in the package may use |
| `protected` | Subclasses + same package | Hook methods for inheritance |
| `public` | Everyone | The API contract |

**The rule of thumb**: Default to `private`. Only make something `public` if it is genuinely part of the object's contract.

---

## 3. Code Example: Without vs With Encapsulation

### Without encapsulation (the disaster):

```java
public class BankAccount {
    public double balance; // Anyone can set this to anything

    public BankAccount(double initial) {
        this.balance = initial;
    }
}

// Somewhere in the codebase, in a different file, written by a tired dev:
BankAccount acc = new BankAccount(100);
acc.balance = -5000; // No protection. Account is now in an invalid state.
```

### With encapsulation:

```java
public class BankAccount {
    private double balance; // Nobody touches this directly

    public BankAccount(double initial) {
        if (initial < 0) throw new IllegalArgumentException("Cannot start with negative");
        this.balance = initial;
    }

    // No setter for balance! The only way to change it is through behavior methods
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive");
        this.balance += amount;
    }

    public boolean withdraw(double amount) {
        if (amount <= 0) return false;
        if (amount > this.balance) return false; // Invariant enforced
        this.balance -= amount;
        return true;
    }

    public double getBalance() { // Read-only access
        return this.balance;
    }
}
```

Now `-5000` is structurally impossible. The object controls its own state.

---

## 4. The Deeper Reason: Maintainability

Without encapsulation, the internal representation of a class becomes part of its public contract — you can never change it without breaking every caller.

```java
// Version 1: stores balance as a double
public class BankAccount {
    public double balance; // Public field — now it's forever baked in
}

// Version 2: you realize double loses precision for financial calculations
// You want to switch to BigInteger or BigDecimal.
// YOU CAN'T. A thousand callers are reading/writing `acc.balance = X`.
```

```java
// With encapsulation, you can change internals freely:
public class BankAccount {
    private BigDecimal balance; // Internal representation
    // ... getBalance() returns a formatted string or a serializable DTO
    // Callers never know what's inside.
}
```

**This is the mechanical truth**: Encapsulation is not about "getters and setters." It is about creating a firewall between *what* an object exposes and *how* it stores its state. The getters and setters are just tools; the goal is independence.

---

## 5. Encapsulation vs Abstraction — The Exact Line

Interviewers love this trap. Here is the precise distinction:

| Concept | Hides | Mechanism | Everything is... |
|---------|-------|-----------|-----------------|
| **Abstraction** | Implementation complexity | Interfaces, abstract classes | Hidden behind a contract |
| **Encapsulation** | Internal data/state | Access modifiers (private) | Hidden behind a wall |

**They work together**: You abstract *behavior* behind an interface, and you encapsulate *data* inside the class that implements that interface. Abstraction says "here's what I can do." Encapsulation says "and you can't break my internal state doing it."

---

## 6. Interview Gotchas

- **"Encapsulation equals getters/setters" is wrong**. If you expose `getX()` and `setX()` for every field, you've achieved nothing — it's just public access with extra typing. True encapsulation means exposing *behavior methods* (`deposit()`, `withdraw()`) not property setters.
- **Defensive copying**: When returning a mutable object (like a `Date` or `List`), return a copy, not the original reference. Otherwise callers can modify your internal state through the returned reference.
- **Encapsulation applies at package level too**: Package-private classes are a form of encapsulation — hiding entire implementations from outside the package.
