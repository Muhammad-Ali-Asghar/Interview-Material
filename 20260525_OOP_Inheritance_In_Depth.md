type: Atomic_Note
tags: [oop, inheritance, object-oriented-programming, java, interview-prep]
links: ["[[20260316_OOP_First_Principles]]", "[[20260525_OOP_Polymorphism_In_Depth]]", "[[Index_OOP]]"]

# Inheritance — Code Reuse Through Hierarchy

> Context: What is inheritance, when should you use it (and when should you avoid it), and what traps do interviewers test for?

From the perspective of **Bertrand Meyer** (author of *Object-Oriented Software Construction* and creator of the Eiffel language), inheritance is the most powerful — and most dangerous — tool in OOP. It enables code reuse through hierarchical classification, but misused inheritance creates systems that are fragile, rigid, and impossible to refactor.

The golden rule that every interviewer expects: **Favor composition over inheritance.**

---

## 1. The Core Idea

Inheritance establishes an **IS-A** relationship: a child class is a specialized version of a parent class. The child inherits all fields and methods from the parent, and can override some of them or add new ones.

**Real-world analogy**: A "Cat" IS-A "Mammal." All mammals breathe air and produce milk. Cats do those things too, plus they purr and chase mice. The general mammal behavior is *inherited*; the cat-specific behavior is *added*.

**In code**: `class Cat extends Mammal { ... }`

---

## 2. Code Example: When Inheritance Works

```java
public class Vehicle {
    protected String licensePlate;
    protected int maxSpeed;

    public Vehicle(String licensePlate, int maxSpeed) {
        this.licensePlate = licensePlate;
        this.maxSpeed = maxSpeed;
    }

    public double calculateInsurancePremium() {
        return maxSpeed * 0.5;
    }

    public void startEngine() {
        System.out.println("Engine starting...");
    }
}

// Car IS-A Vehicle — it inherits everything
public class Car extends Vehicle {
    private int numberOfDoors;

    public Car(String plate, int speed, int doors) {
        super(plate, speed); // Must call parent constructor
        this.numberOfDoors = doors;
    }

    // Override: Car has a more complex insurance formula
    @Override
    public double calculateInsurancePremium() {
        double base = super.calculateInsurancePremium();
        return base + (numberOfDoors * 100);
    }
}
```

This is clean: the hierarchy is shallow (one level), the relationship is genuinely IS-A, and `Car` extends behavior without breaking it.

---

## 3. The Inheritance Trap (What Interviewers Test)

### The Gorilla/Banana Problem
*"You wanted a banana, but you got a gorilla holding the banana, and the entire jungle."*

When you inherit from a class, you inherit **everything** — including methods and fields you don't need. This violates the Interface Segregation Principle and forces your subclass to carry baggage.

### The Square/Rectangle Problem (LSP Violation)

```java
public class Rectangle {
    protected int width;
    protected int height;

    public void setWidth(int w) { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int getArea() { return width * height; }
}

// Seems logical: Square IS-A Rectangle, right?
public class Square extends Rectangle {
    @Override
    public void setWidth(int w) {
        super.setWidth(w);
        super.setHeight(w); // Must keep width == height
    }

    @Override
    public void setHeight(int h) {
        super.setHeight(h);
        super.setWidth(h);
    }
}

// Now this breaks:
Rectangle rect = new Square();
rect.setWidth(5);
rect.setHeight(10);
System.out.println(rect.getArea()); // Expects 50, gets 100. Bug.
```

**The mechanical truth**: A Square is *not* substitutable for a Rectangle because Square imposes an invariant (width == height) that Rectangle does not. This violates the Liskov Substitution Principle — the L in SOLID.

### Deep Inheritance Trees (The Fragility Cascade)

```java
class A { void doSomething() { ... } }
class B extends A { ... }
class C extends B { ... }
class D extends C { ... } // 4 levels deep
```

Changing a method in `A` can break `B`, `C`, and `D` in unpredictable ways. The deeper the tree, the more code you must mentally hold to make a change safely. Teams avoid this.

---

## 4. The Fix: Composition Over Inheritance

Instead of "a Car IS-A Vehicle," model "a Car HAS-A Engine, HAS-A Transmission, HAS-A Wheels":

```java
public class Car {
    private Engine engine;       // HAS-A
    private Transmission trans;  // HAS-A
    private List<Wheel> wheels;  // HAS-A

    public void start() {
        engine.ignite();   // delegate to composed object
    }
}

public class Engine {
    public void ignite() {
        // 100 lines of combustion logic
    }
}
```

**Why this is better**: `Engine` can be swapped, mocked in tests, changed independently, reused in a `Boat` class, and doesn't expose `ignite()` to unrelated subclasses. Inheritance would force `Car` to carry every method from `Vehicle`, including irrelevant ones.

---

## 5. When Inheritance IS the Right Choice

Inheritance is not evil — it's overused. Use it when:

| Condition | Example |
|-----------|---------|
| Genuine IS-A relationship | `Cat extends Mammal` |
| Subclass will not remove or break parent behavior | `Square extends Rectangle` FAILS this test |
| Hierarchy is shallow (≤ 2 levels) | `Shape → Circle, Rectangle` |
| You control both parent and child (not inheriting from library code) | Framework base classes |

**Common exception**: Extending framework base classes (e.g., `extends Thread`, `extends HttpServlet`) is normal — those frameworks are designed *for* inheritance.

---

## 6. Interview Answer Template

*"Inheritance creates an IS-A relationship where a child class gets all the parent's behavior. Its primary benefit is code reuse through hierarchy. The problem is that it creates tight coupling — changing the parent can break all children. The Liskov Substitution Principle says a child must be fully substitutable for its parent, and most real-world hierarchies fail this test. The industry consensus is to favor composition: building objects from interchangeable parts rather than inheriting behavior from a rigid tree. I use inheritance only for shallow hierarchies with a genuine IS-A relationship, or when extending a framework designed for it."*
