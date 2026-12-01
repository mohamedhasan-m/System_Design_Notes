# OOP – Abstraction, Encapsulation, Inheritance & Polymorphism

Object-Oriented Programming (OOP) is a programming paradigm based on objects and classes.

The four major pillars of OOP are:

1. Encapsulation
2. Abstraction
3. Inheritance
4. Polymorphism

These concepts are important for Low-Level Design (LLD) and System Design because they help us create code that is modular, reusable, maintainable, and extensible.

---

# Part 1 – Abstraction

## 1. What is Abstraction?

Abstraction is the process of hiding unnecessary implementation details and exposing only the essential functionality to the user.

In simple words:

> Abstraction means showing WHAT an object does while hiding HOW it does it.

---

## 2. Real-World Example

Consider an ATM.

When we use an ATM, we see options such as:

    Withdraw Money
    Deposit Money
    Check Balance

We don't need to know the internal implementation:

    Card Validation
          ↓
    Authentication
          ↓
    Bank Server
          ↓
    Account Verification
          ↓
    Transaction Processing
          ↓
    Cash Dispensing

The ATM hides these internal details.

We only interact with the required functionality.

This is Abstraction.

---

## 3. Abstraction in Java

Java provides abstraction mainly through:

1. Abstract Classes
2. Interfaces

---

## 4. Abstract Class

An abstract class is a class that can contain abstract and non-abstract methods.

An abstract method does not have an implementation in the abstract class.

Example:

    abstract class Vehicle {

        abstract void start();

        void stop() {
            System.out.println("Vehicle stopped");
        }
    }

A child class provides the implementation:

    class Car extends Vehicle {

        @Override
        void start() {
            System.out.println("Car starts using engine");
        }
    }

Usage:

    Vehicle vehicle = new Car();
    vehicle.start();
    vehicle.stop();

The user of Vehicle does not need to know the internal implementation of start().

---

## 5. Interface

An interface defines a contract that implementing classes must follow.

Example:

    interface Payment {

        void pay();
    }

Different classes can implement the interface:

    class CreditCardPayment implements Payment {

        @Override
        public void pay() {
            System.out.println("Payment using credit card");
        }
    }

    class UpiPayment implements Payment {

        @Override
        public void pay() {
            System.out.println("Payment using UPI");
        }
    }

The calling code can depend on the Payment interface rather than a specific implementation.

---

## 6. Why Abstraction is Useful

Abstraction helps us:

- Hide implementation complexity
- Reduce unnecessary dependencies
- Define clear contracts
- Make code easier to understand
- Make systems easier to extend
- Support loose coupling

---

# Part 2 – Encapsulation

## 7. What is Encapsulation?

Encapsulation is the process of bundling data and the methods that operate on that data inside a class while controlling access to the data.

In simple words:

> Encapsulation means keeping data and related behavior together and protecting the internal state from direct access.

---

## 8. Real-World Example

Consider a bank account.

A user should not directly modify the account balance.

Incorrect:

    account.balance = -50000;

Instead, the account should control how the balance changes.

For example:

    account.deposit(5000);
    account.withdraw(1000);

The internal balance remains protected.

---

## 9. Encapsulation in Java

Encapsulation is commonly achieved using:

- private fields
- public methods
- getters
- setters
- validation

Example:

    class BankAccount {

        private double balance;

        public void deposit(double amount) {
            if (amount > 0) {
                balance += amount;
            }
        }

        public double getBalance() {
            return balance;
        }
    }

The balance cannot be directly accessed:

    account.balance = 10000;

This will not work because balance is private.

Instead:

    account.deposit(10000);

This allows the class to control how its data is modified.

---

## 10. Why Encapsulation is Useful

Encapsulation provides:

- Data protection
- Controlled access
- Validation
- Better maintainability
- Reduced coupling
- Improved modularity

---

# Part 3 – Abstraction vs Encapsulation

| Abstraction | Encapsulation |
|---|---|
| Hides implementation details | Protects internal data |
| Focuses on WHAT | Focuses on HOW data is controlled |
| Reduces complexity | Provides data protection |
| Achieved using abstract classes/interfaces | Achieved using access modifiers/classes |
| Example: Payment interface | Example: private balance |

### Easy Memory

> Abstraction = Hide complexity

> Encapsulation = Protect data

---

# Part 4 – Inheritance

## 11. What is Inheritance?

Inheritance is a mechanism through which one class acquires properties and behavior from another class.

In simple words:

> Inheritance allows a child class to reuse functionality from a parent class.

It represents an "is-a" relationship.

Example:

    Animal
       |
       ↓
      Dog

A Dog is an Animal.

---

## 12. Java Inheritance Example

Parent class:

    class Animal {

        void eat() {
            System.out.println("Animal eats");
        }
    }

Child class:

    class Dog extends Animal {

        void bark() {
            System.out.println("Dog barks");
        }
    }

Usage:

    Dog dog = new Dog();

    dog.eat();
    dog.bark();

The Dog class can use the inherited eat() method.

---

## 13. Why Use Inheritance?

Inheritance can provide:

- Code reuse
- Extensibility
- Hierarchical organization
- Method overriding
- Polymorphism

However, inheritance should be used carefully.

If two classes don't have a genuine "is-a" relationship, inheritance may not be appropriate.

---

# Part 5 – Types of Inheritance

Java supports several inheritance structures.

## 14. Single Inheritance

One child inherits from one parent.

    Animal
       |
       ↓
      Dog

Example:

    class Animal {
    }

    class Dog extends Animal {
    }

---

## 15. Multilevel Inheritance

Inheritance happens across multiple levels.

    Animal
       |
       ↓
      Dog
       |
       ↓
    Labrador

Example:

    class Animal {
    }

    class Dog extends Animal {
    }

    class Labrador extends Dog {
    }

---

## 16. Hierarchical Inheritance

Multiple child classes inherit from the same parent.

    Animal
     /   \
    ↓     ↓
   Dog   Cat

Example:

    class Animal {
    }

    class Dog extends Animal {
    }

    class Cat extends Animal {
    }

---

## 17. Multiple Inheritance

Multiple inheritance means a class directly inherits from multiple classes.

Java does not support multiple inheritance using classes.

For example, Java does not allow:

    class C extends A, B {
    }

This is avoided mainly because it can create ambiguity.

Java can achieve multiple-type behavior through interfaces.

Example:

    interface A {
    }

    interface B {
    }

    class C implements A, B {
    }

---

# Part 6 – Polymorphism

## 18. What is Polymorphism?

Polymorphism means "many forms."

It allows the same interface, method, or reference to represent different behaviors.

In simple words:

> Polymorphism allows the same operation to behave differently depending on the object or context.

---

# 19. Types of Polymorphism in Java

The two commonly discussed types are:

1. Compile-Time Polymorphism
2. Runtime Polymorphism

---

## 19.1 Compile-Time Polymorphism

Compile-time polymorphism is commonly achieved using method overloading.

Method overloading means multiple methods have the same name but different parameters.

Example:

    class Calculator {

        int add(int a, int b) {
            return a + b;
        }

        int add(int a, int b, int c) {
            return a + b + c;
        }
    }

Here:

    add(10, 20)

and:

    add(10, 20, 30)

use the same method name with different parameter lists.

The compiler determines which method to call.

Therefore, it is called compile-time polymorphism.

---

# 20. Runtime Polymorphism

Runtime polymorphism is commonly achieved using method overriding.

A child class provides its own implementation of a method defined by the parent class.

Example:

    class Animal {

        void sound() {
            System.out.println("Animal makes sound");
        }
    }

    class Dog extends Animal {

        @Override
        void sound() {
            System.out.println("Dog barks");
        }
    }

    class Cat extends Animal {

        @Override
        void sound() {
            System.out.println("Cat meows");
        }
    }

Now:

    Animal animal;

    animal = new Dog();
    animal.sound();

    animal = new Cat();
    animal.sound();

The same reference:

    Animal

can refer to different objects.

The actual method executed depends on the object at runtime.

This is runtime polymorphism.

---

# 21. Why Polymorphism is Useful

Polymorphism allows us to write flexible and extensible code.

For example:

    interface Payment {
        void pay();
    }

    class UpiPayment implements Payment {
        public void pay() {
            System.out.println("UPI Payment");
        }
    }

    class CardPayment implements Payment {
        public void pay() {
            System.out.println("Card Payment");
        }
    }

We can write:

    Payment payment;

    payment = new UpiPayment();
    payment.pay();

    payment = new CardPayment();
    payment.pay();

The calling code depends on the Payment abstraction rather than a specific payment implementation.

This is extremely useful in LLD and System Design.

---

# 22. Abstraction + Encapsulation + Inheritance + Polymorphism

These four concepts work together.

Example: Payment System

    Payment
       |
       +----------------+
       |                |
       ↓                ↓
    UPI Payment      Card Payment

### Abstraction

Payment defines what a payment should do.

### Encapsulation

Each payment class protects its internal data and logic.

### Inheritance

Concrete classes can inherit from a common base class when appropriate.

### Polymorphism

The same Payment reference can represent different payment implementations.

---

# 23. OOP Concepts in System Design

OOP is especially important for Low-Level Design.

A system may contain classes such as:

    User
    Order
    Product
    Payment
    Notification
    Cart

We need to decide:

- What data belongs to each class?
- What methods should each class have?
- How should classes interact?
- Which classes should inherit?
- Which interfaces should be created?
- How can we keep the code flexible?

These decisions form an important part of LLD.

---

# 24. Quick Comparison

| Concept | Main Idea |
|---|---|
| Abstraction | Hide implementation complexity |
| Encapsulation | Protect and control data |
| Inheritance | Reuse behavior through parent-child relationship |
| Polymorphism | Same interface/reference, different behavior |

---

# 25. Easy Memory Trick

Remember:

    ABSTRACTION
    ↓
    Hide complexity

    ENCAPSULATION
    ↓
    Protect data

    INHERITANCE
    ↓
    Reuse behavior

    POLYMORPHISM
    ↓
    Many forms / different behavior

---

# 26. Interview Questions

### What is Abstraction?

> Abstraction is the process of hiding implementation details and exposing only the essential functionality.

### What is Encapsulation?

> Encapsulation is the process of bundling data and related methods together while controlling access to the internal state.

### What is Inheritance?

> Inheritance is a mechanism through which a class acquires properties and behavior from another class.

### What is Polymorphism?

> Polymorphism allows the same interface or reference to represent different behaviors.

### What are the four pillars of OOP?

1. Abstraction
2. Encapsulation
3. Inheritance
4. Polymorphism

### Difference between Abstraction and Encapsulation?

> Abstraction hides implementation complexity, while encapsulation protects internal data and controls how it is accessed.

---

# 27. Final Summary

    OOP
     |
     +-------------------+
     |                   |
     ↓                   ↓
  Abstraction       Encapsulation
  Hide complexity   Protect data
     |                   |
     +---------+---------+
               |
               ↓
         Inheritance
         Reuse behavior
               |
               ↓
         Polymorphism
         Many forms

The four pillars of OOP help us create software that is:

- Modular
- Reusable
- Maintainable
- Flexible
- Extensible

These concepts form the foundation of Low-Level Design and Design Patterns.

---
