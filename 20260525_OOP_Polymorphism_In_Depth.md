type: Atomic_Note
tags: [oop, polymorphism, object-oriented-programming, java, interview-prep]
links: ["[[20260316_OOP_First_Principles]]", "[[20260525_OOP_Inheritance_In_Depth]]", "[[Index_OOP]]"]

# Polymorphism — One Interface, Many Implementations

> Context: What is polymorphism, how do compile-time and runtime polymorphism differ, and why is it the engine that makes abstraction and inheritance actually useful?

From the perspective of **Barbara Liskov** (who defined the Liskov Substitution Principle — the foundation of safe polymorphism), polymorphism is the ability of different objects to respond to the same message in their own specific way. It is the mechanism that allows code to be written against abstractions (interfaces) while working with concrete implementations.

Without polymorphism, abstraction is useless. An interface with only one implementation is just indirection with no benefit.

---

## 1. The Core Idea

Polymorphism ("many forms") means that code written to an interface automatically works with any class that implements that interface — even classes that didn't exist when the code was written.

**Real-world analogy**: A universal remote's "Power" button. Pressing it sends an infrared signal. The TV interprets it as "turn on/off." The soundbar interprets it as "mute/unmute." Same button, different behavior per device. The remote doesn't know or care what device it's talking to — it just sends the signal.

**In code**: A `List<Shape>` containing `Circle`, `Square`, and `Triangle`. You call `.draw()` on each one, and each renders itself differently.

---

## 2. The Two Types of Polymorphism

### A. Runtime Polymorphism (Method Overriding)

The JVM decides at runtime which method to call based on the object's actual type.

```java
public interface NotificationSender {
    void send(String message);
}

// Three implementations, each does something completely different
public class EmailSender implements NotificationSender {
    public void send(String message) {
        // SMTP connection, HTML template, send via AWS SES
        System.out.println("Email sent: " + message);
    }
}

public class SMSSender implements NotificationSender {
    public void send(String message) {
        // Twilio API call, check character count, handle delivery receipts
        System.out.println("SMS sent: " + message);
    }
}

public class PushSender implements NotificationSender {
    public void send(String message) {
        // Firebase Cloud Messaging, handle device tokens, retry on failure
        System.out.println("Push notification sent: " + message);
    }
}

// The magic — this code never changes when you add a new sender type
public class NotificationService {
    private List<NotificationSender> senders;

    public NotificationService(List<NotificationSender> senders) {
        this.senders = senders;
    }

    public void notifyAll(String message) {
        for (NotificationSender sender : senders) {
            sender.send(message); // Which send() runs? Depends on the object.
        }
    }
}

// Usage — add new senders without modifying NotificationService
List<NotificationSender> channels = Arrays.asList(
    new EmailSender(),
    new SMSSender(),
    new PushSender()
);
new NotificationService(channels).notifyAll("Your order has shipped!");
```

**Why this matters**: You can add `WhatsAppSender` or `SlackSender` a year later without touching `NotificationService`. This is the Open/Closed Principle in action — open for extension, closed for modification.

### B. Compile-Time Polymorphism (Method Overloading)

The compiler decides which method to call based on the **number and types** of arguments at compile time.

```java
public class Logger {
    // Same method name, different parameters → overloading
    public void log(String message) {
        System.out.println("[INFO] " + message);
    }

    public void log(String message, LogLevel level) {
        System.out.println("[" + level + "] " + message);
    }

    public void log(String message, Throwable error) {
        System.out.println("[ERROR] " + message);
        error.printStackTrace();
    }
}

// Usage:
Logger logger = new Logger();
logger.log("User logged in");              // Calls version 1
logger.log("Payment failed", LogLevel.WARN); // Calls version 2
logger.log("Null pointer", exception);      // Calls version 3
```

**Key distinction**: Overloading is resolved at compile time by the compiler. Overriding is resolved at runtime by the JVM.

---

## 3. Why Polymorphism Is the Engine of OOP

Without polymorphism, your code is full of `if/else` or `switch` chains:

```java
// WITHOUT polymorphism — every new shape requires modifying this method
public void drawShape(String shapeType) {
    if (shapeType.equals("circle")) {
        // draw circle logic
    } else if (shapeType.equals("square")) {
        // draw square logic
    } else if (shapeType.equals("triangle")) {
        // draw triangle logic
    }
    // Every new shape = new else-if branch
}
```

```java
// WITH polymorphism — never modify this code again
public void drawShape(Shape shape) {
    shape.draw(); // The shape knows how to draw itself
}
```

**The mechanical truth**: The `if/else` chain version is **not open for extension**. Adding a new shape requires modifying existing, working code. The polymorphic version is infinitely extensible — add `Hexagon` tomorrow and it works without touching `drawShape`.

---

## 4. The Foundation: Polymorphism Requires LSP

Polymorphism only works if every implementation obeys the **Liskov Substitution Principle**: you must be able to replace a parent type with a child type without changing the correctness of the program.

```java
// This only works because Square can substitute Rectangle (if designed correctly)
void printArea(Rectangle rect) {
    rect.setWidth(5);
    rect.setHeight(4);
    System.out.println(rect.getArea());
}
// If Square breaks this, polymorphism fails — the program crashes or computes wrong values
```

---

## 5. Interview Trap: Overloading vs Overriding

| | Overloading | Overriding |
|---|---|---|
| **When resolved** | Compile time | Runtime |
| **Binding** | Static (early) | Dynamic (late) |
| **Parameters** | Must differ | Must match exactly |
| **Return type** | Can differ | Must be covariant |
| **Method must be** | Any | Not `private`, `static`, or `final` |
| **Purpose** | Convenience (same operation, different inputs) | Specialization (different behavior for same input) |

Interviewers often ask: *"Can you override a `private` method?"* No — `private` methods are not visible to subclasses, so they cannot be overridden. If you declare the same method in a child class, it's a *new* method, not an override.

---

## 6. The One-Sentence Answer

*"Polymorphism lets code written against an interface automatically work with any implementation of that interface — including ones that haven't been written yet. It eliminates `if/else` chains and makes systems extensible without modification."*
