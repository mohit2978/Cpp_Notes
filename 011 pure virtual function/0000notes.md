# Pure Virtual Functions & Abstract Classes

> Topics: Pure virtual function (`= 0`) · Abstract class · Implemented methods inside an abstract class · `virtual` / `override` in the derived class · Abstract class as a rule (contract) · Destructors can't be overloaded

*(This part is mostly revision.)*

---

## Pure virtual function

```cpp
class RBI {
public:
    virtual void minBalance() = 0;     // no body → pure virtual function
};
```

- `virtual void minBalance() = 0;` → **no body** → **pure virtual function**.
- `f() { }` → **empty body**. **This is very different!!** (An empty body is still a body; `= 0` means there is no body at all.)

If by mistake we created an object of `RBI` & called the pure virtual function — as there is no body of that function — so **the compiler will give an error**.

> **If a class has any pure virtual function, then for such a class we cannot create an object of the class. Such a class is called an Abstract Class.**

## Using an abstract class

For using a class we have 2 ways:
1. **Object** → ✗ can't be done for an abstract class → **no instantiation of an abstract class**.
2. **Inheritance** → the **only way left to use an abstract class is inheritance**.

> A pure virtual function says: **"Every child class has to implement me!!"** If the child class doesn't implement it, then that child class is **also an abstract class** & no object can be made of it!!

![Abstract class — dry run](images/01-abstract-class-dryrun.svg)

### Key Points

- **Abstract class**: A class containing at least one pure virtual function is called an abstract class. It cannot be instantiated directly.
- **Must be overridden**: Derived classes must implement pure virtual functions to become concrete (non-abstract) classes.
- **Interface**: Pure virtual functions often define an interface that must be followed by derived classes.

## Ex

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    // Pure virtual function
    virtual void draw() = 0;
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

class Square : public Shape {
public:
    void draw() override {
        cout << "Drawing Square" << endl;
    }
};

int main() {
    Shape* shape1 = new Circle();
    Shape* shape2 = new Square();

    shape1->draw();  // Drawing Circle
    shape2->draw();  // Drawing Square

    delete shape1;
    delete shape2;

    return 0;
}
```

**Output:**

```
Drawing Circle
Drawing Square
```

> ⚠ `delete shape1;` through a `Shape*` should have a `virtual ~Shape() {}` in `Shape` (see the virtual destructor in folder 010).

**What if the Shape class has some method implemented?? Let's see the example below.**

## Ex — abstract class with an implemented method

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    // Pure virtual function
    virtual void draw() = 0;

    // Regular function with implementation
    void printType() {
        cout << "This is a shape." << endl;
    }
};

class Circle : public Shape {
public:
    // Implementing the pure virtual function
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

class Square : public Shape {
public:
    // Implementing the pure virtual function
    void draw() override {
        cout << "Drawing Square" << endl;
    }
};

int main() {
    Shape* shape1 = new Circle();
    Shape* shape2 = new Square();

    shape1->draw();  // Output: Drawing Circle
    shape2->draw();  // Output: Drawing Square

    // Calling the implemented method from the abstract class
    shape1->printType();  // Output: This is a shape.
    shape2->printType();  // Output: This is a shape.

    delete shape1;
    delete shape2;

    return 0;
}
```

**Output:**

```
Drawing Circle
Drawing Square
This is a shape.
This is a shape.
```

![Shape pointers — dry run](images/02-shape-dispatch-dryrun.svg)

### Key Takeaways

1. **Implemented methods in abstract classes**: If the abstract class has implemented methods (non-pure virtual methods), these can be directly used in derived classes.
2. **Pure virtual functions must be overridden**: Derived classes still need to implement pure virtual functions, but they can leverage the existing methods of the abstract class.
3. **Inheritance**: The derived classes automatically inherit the implemented methods unless explicitly overridden.

---

## Base class has a pure virtual function & the derived class made that pure virtual function `virtual`

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    // Pure virtual function in the base class
    virtual void display() = 0;  // This must be overridden in derived class
};

class Derived : public Base {
public:
    // Overriding the pure virtual function in the derived class
    virtual void display() override {
        cout << "Displaying from Derived class" << endl;
    }
};

int main() {
    // You cannot create an instance of Base class because it contains a pure virtual function
    // Base b; // Error: Cannot instantiate abstract class

    // You can create an instance of Derived class
    Base* obj = new Derived();
    obj->display();  // Calls Derived class's display function

    delete obj;
    return 0;
}
```

**Output:** `Displaying from Derived class`

### Key Points

- **Pure virtual function in base class**: The base class defines a pure virtual function to enforce that derived classes must implement it. This establishes a contract for derived classes.
- **Virtual in derived class**: Even though the base class declares the function as virtual, you can still declare it as `virtual` in the derived class. This is not strictly necessary, since the function is already virtual due to the base class definition, but it is allowed and may be used for clarity.
- **`override` keyword**: The `override` keyword in the derived class ensures that you are correctly overriding a virtual function from the base class. This provides additional safety, as the compiler will generate an error if the base and derived function signatures don't match.

---

## Abstract class = a rule to enforce

```cpp
class RBI {                                  // ← abstract class
    virtual void minBalance() = 0;
};

class ICICI : public RBI {
    void minBalance() {
        return 1000;           // → now each bank decides on its own how much min balance to keep
    }
};
```

- RBI gives the **rule** that a minimum balance must be kept, as RBI only gives the rule — the rest of the banks implement it!!
- **So the requirement of an abstract class is to enforce rules.**

> ⚠ To actually `return 1000;` the function must return a value: write `virtual int minBalance() = 0;` in RBI and `int minBalance() override { return 1000; }` in ICICI (a `void` function can't return a number).

![Abstract class as a contract](images/03-rbi-contract.svg)

---

## Revision

- **Destructors can never be overloaded.** (A class has only one destructor and it takes no arguments.)
