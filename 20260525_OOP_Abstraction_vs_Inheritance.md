type: Atomic_Note
tags: [oop, abstraction, inheritance, comparison, interview-prep]
links: ["[[20260525_OOP_Abstraction_In_Depth]]", "[[20260525_OOP_Inheritance_In_Depth]]", "[[Index_OOP]]"]

# Abstraction vs Inheritance — The Most Confused OOP Concepts

> Context: What is the exact difference between abstraction and inheritance, and why do so many developers mix them up in interviews?

From the perspective of **Alan Kay** (who defined OOP at Xerox PARC), the confusion between abstraction and inheritance is the single most common conceptual failure in OOP interviews. Both involve a "parent-child" relationship in the code, but they solve fundamentally different problems and operate through completely different mechanisms.

**The headline**: Abstraction is about *hiding implementation behind a contract*. Inheritance is about *reusing implementation through a hierarchy*. They are orthogonal — you can have one without the other.

---

## 1. The Two-Minute Distinction

| Axis | Abstraction | Inheritance |
|------|-------------|-------------|
| **Relationship** | Contract → Implementation (WHAT vs HOW) | Parent → Child (IS-A) |
| **Key mechanism** | Interface, abstract class | `extends` keyword |
| **What flows** | The *contract* flows from interface to implementer | The *code* flows from parent to child |
| **Purpose** | Hide complexity, enable polymorphism | Reuse code, establish hierarchy |
| **Coupling** | Loose — depends on contract, not concrete type | Tight — child depends on parent's internal implementation |
| **Testability** | High — can mock any implementation | Low — hard to isolate child from parent behavior |

---

## 2. Mechanical Difference in Code

### Abstraction (Interface → Implementation)

```java
// Step 1: Define the contract (WHAT)
public interface Database {
    User findUserById(String id);
    void saveUser(User user);
}

// Step 2: Provide implementations (HOW)
public class PostgreSQLDatabase implements Database {
    public User findUserById(String id) {
        // SQL query, connection pool, result set mapping
    }
    public void saveUser(User user) {
        // INSERT statement, transaction handling
    }
}

public class MongoDBDatabase implements Database {
    public User findUserById(String id) {
        // BSON query, document mapping
    }
    public void saveUser(User user) {
        // upsert operation
    }
}

// The consumer depends on the CONTRACT, never the concrete class
public class UserService {
    private Database db; // Abstraction — doesn't know which DB
    public UserService(Database db) {
        this.db = db;
    }
}
```

**Key: `Database` defines *what* the system needs. `PostgreSQLDatabase` and `MongoDBDatabase` are *implementations*. There is no code flowing between them — they independently implement the contract.**

### Inheritance (Parent → Child)

```java
// Step 1: Define the base (with actual code)
public class FileLogger {
    protected OutputStream output;

    public FileLogger(String filePath) throws IOException {
        this.output = new FileOutputStream(filePath, true); // append mode
    }

    public void log(String message) {
        String formatted = "[" + LocalDateTime.now() + "] " + message + "\n";
        output.write(formatted.getBytes()); // Actually inherits this behavior
    }

    public void close() {
        output.close();
    }
}

// Step 2: Child inherits and extends
public class RotatingFileLogger extends FileLogger {
    private int maxSize;

    public RotatingFileLogger(String filePath, int maxSize) throws IOException {
        super(filePath); // Must call parent constructor
        this.maxSize = maxSize;
    }

    @Override
    public void log(String message) {
        if (output.size() > maxSize) {
            rotateLogs(); // Child adds behavior
        }
        super.log(message); // Child REUSES parent's implementation
    }

    private void rotateLogs() { ... }
}
```

**Key: `RotatingFileLogger` inherits `output`, `close()`, and the base `log()` behavior. The *code* physically flows from parent to child. If you change `FileLogger.log()`, `RotatingFileLogger` changes too.**

---

## 3. The Source of Confusion

Beginners confuse them because both involve a "two-level structure" in code:

- **Abstraction**: Interface [`Database`] → Implementation [`PostgreSQLDatabase`]
- **Inheritance**: Parent [`FileLogger`] → Child [`RotatingFileLogger`]

Both look like "something above, something below." But the nature of the connection is fundamentally different:

| | Abstraction | Inheritance |
|---|---|---|
| Direction of dependency | Implementation *depends on* contract | Child *depends on* parent |
| Direction of code reuse | None — each implementation is self-contained | Code flows **down** from parent to child |
| Can the lower level exist without the upper? | No — `PostgreSQLDatabase` needs the `Database` contract | Yes — `FileLogger` works perfectly without `RotatingFileLogger` |
| Can you swap the lower level? | Yes — swap `PostgreSQL` for `MongoDB` with one constructor arg | Not really — child is tightly coupled to parent's internals |
| Change impact | Changing interface breaks all implementations | Changing parent breaks all children |

---

## 4. Quick Test: Which Is Which?

**Scenario A**: You define a `PaymentProcessor` interface with a `charge()` method. `StripeProcessor` and `PayPalProcessor` both implement it. This is **abstraction** — they share a contract, not code.

**Scenario B**: You have a `Vehicle` class with `speed`, `fuelLevel`, and `refuel()`. `ElectricCar` extends `Vehicle` and overrides `refuel()` to call `charge()`. This is **inheritance** — the child gets `speed` and `fuelLevel` from the parent.

---

## 5. Can You Use Both Together? Yes.

This is the most common pattern in real codebases:

```java
// Abstraction layer: an interface
public interface NotificationChannel {
    void send(String message);
}

// Inheritance layer: a base class with shared logic
public abstract class BaseChannel implements NotificationChannel {
    protected String apiKey;

    public BaseChannel(String apiKey) {
        this.apiKey = apiKey;
    }

    protected String sanitize(String message) {
        return message.replaceAll("<[^>]*>", ""); // Strip HTML
    }
}

// Concrete: inherits shared logic, implements the contract
public class EmailChannel extends BaseChannel {
    public EmailChannel(String apiKey) { super(apiKey); }

    @Override
    public void send(String message) {
        String clean = sanitize(message); // Inherited helper
        // SMTP-specific sending...
    }
}
```

**Abstraction provides the contract** (`NotificationChannel`). **Inheritance provides code reuse** (`BaseChannel.sanitize()`). They are complementary, not competing.

---

## 6. Interview Cheatsheet

| Question | Answer |
|----------|--------|
| "What's the difference?" | Abstraction defines *what* something does (a contract). Inheritance provides code reuse from a parent. |
| "Which is tighter coupled?" | Inheritance — child depends on parent's internal implementation. Abstraction depends only on the interface signature. |
| "Do you need inheritance for polymorphism?" | No. Polymorphism works with interfaces alone (Java's `interface`). Inheritance-based polymorphism is just one flavor (subtype polymorphism). |
| "Should I use abstraction or inheritance?" | Default to abstraction (interfaces). Use inheritance only for shallow IS-A hierarchies where genuine code reuse exists and LSP is not violated. |
| "Can a class both abstract and inherit?" | Yes. An abstract class (inheritance mechanism) can implement an interface (abstraction mechanism). This is the Template Method pattern. |

---

## 7. The One-Sentence Takeaway

*"Abstraction hides complexity behind a contract (what vs how). Inheritance reuses code through a hierarchy (parent vs child). They solve different problems — use abstraction to decouple, use inheritance to share — and when in doubt, favor abstraction."*
