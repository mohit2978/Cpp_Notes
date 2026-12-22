# Inheritance

> Topics: Using a class (object vs inheritance) · Setters/getters & protected · Visibility modes · Types of inheritance (single, multilevel, multiple, hierarchical, hybrid) · Ambiguity in multiple inheritance · Protected/private inheritance · Constructor calling order · Name lookup through the parent

---

## Two ways to use a class

1. **Object banake** (by making an object) →
   - public ✓
   - private ✗
   - protected ✗

   → **an object cannot access these (private & protected) members of a class!!**

2. **With help of inheritance** → another class:

   ```cpp
   class physique : public student {
       // code here can use student's public & protected members
   };
   ```

   From the base class: public ✓, protected ✓, **private ✗**

> **Private can never be accessed anywhere in inheritance.** (Seen yesterday in the visibility table.)

### Why `protected` was made

- **Setters** are generally **protected** & **getters** are generally **public**, as we don't want setters to be accessed by the public.
- But setters need to be accessed by the derived class, so we keep them in protected. **That's why protected was made!!**

```
Base           visibility mode → public           derived (obj)
public     ───────────────────────────────→      public     ✓
protected  ───────────────────────────────→      protected
```

### Summary

| | public | protected | private |
|---|---|---|---|
| 1) Through an **object** | ✓ | ✗ | ✗ |
| 2) With help of **inheritance** (inside class only) | ✓ | ✓ | ✗ |

## Visibility modes

1. **public** → Base public → derived **public**, Base protected → derived **protected** → **no changes**
2. **private** → Base (public/protected) → derived **private** → **all private**
3. **protected** → Base (public/protected) → derived **protected** → public/protected of the base class **will become protected**

![Visibility modes](images/02-visibility-modes.svg)

---

# Types of Inheritance (with examples)

![Types of inheritance](images/01-types-of-inheritance.svg)

## ① Single level inheritance

```cpp
class A {
    // private / protected / public
};
class B : public A {
    // private / protected / public
};
```

```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void eat() {
        cout << "This animal is eating." << endl;
    }

    void sleep() {
        cout << "This animal is sleeping." << endl;
    }
};

// Derived class (inherits from Animal)
class Dog : public Animal {
public:
    void bark() {
        cout << "The dog is barking." << endl;
    }
};

int main() {
    // Creating an object of Dog (derived class)
    Dog myDog;

    // Calling functions from both base and derived classes
    myDog.eat();     // Inherited from Animal class
    myDog.sleep();   // Inherited from Animal class
    myDog.bark();    // Defined in Dog class

    return 0;
}
```

**Output:**

```
This animal is eating.
This animal is sleeping.
The dog is barking.
```

## ② Multi-level

`A` → `B` → `C`

- **A** → Parent / Base / Super class
- **B** → derived / child / sub class (of A) — and **parent** of C
- **C** → derived of B

```cpp
#include <iostream>
using namespace std;
// Base class
class Animal {
public:
    void eat() {
        cout << "This animal is eating." << endl;
    }

    void sleep() {
        cout << "This animal is sleeping." << endl;
    }
};

// Derived class from Animal
class Mammal : public Animal {
public:
    void walk() {
        cout << "This mammal is walking." << endl;
    }
};

// Further derived class from Mammal
class Dog : public Mammal {
public:
    void bark() {
        cout << "The dog is barking." << endl;
    }
};

int main() {
    // Creating an object of Dog (derived class)
    Dog myDog;
    myDog.eat();     // Inherited from Animal class
    myDog.sleep();   // Inherited from Animal class
    myDog.walk();    // Inherited from Mammal class
    myDog.bark();    // Defined in Dog class

    return 0;
}
```

**Output:**

```
This animal is eating.
This animal is sleeping.
This mammal is walking.
The dog is barking.
```

## ③ Multiple

```cpp
class A { };
class B { };
class C : public A, public B { };
```

```cpp
#include <iostream>
using namespace std;

// Base class 1
class Animal {
public:
    void eat() {
        cout << "This animal is eating." << endl;
    }
};

// Base class 2
class Bird {
public:
    void fly() {
        cout << "This bird is flying." << endl;
    }
};

// Derived class inheriting from both Animal and Bird
class Bat : public Animal, public Bird {
public:
    void sound() {
        cout << "The bat is making sound." << endl;
    }
};

int main() {
    // Creating an object of Bat (derived class)
    Bat myBat;

    // Calling functions from both base classes
    myBat.eat();   // Inherited from Animal class
    myBat.fly();   // Inherited from Bird class
    myBat.sound(); // Defined in Bat class

    return 0;
}
```

**Output:**

```
This animal is eating.
This bird is flying.
The bat is making sound.
```

### When both base classes have the same method!!

```cpp
#include <iostream>
using namespace std;
// Base class 1
class Animal {
public:
    void makeSound() {
        cout << "Animal sound" << endl;
    }
};
// Base class 2
class Bird {
public:
    void makeSound() {
        cout << "Bird sound" << endl;
    }
};

// Derived class inheriting from both Animal and Bird
class Bat : public Animal, public Bird {
public:
    void sound() {
        cout << "The bat makes a unique sound." << endl;
    }
    // Function to resolve ambiguity
    void makeSoundFromAnimal() {
        Animal::makeSound();  // Calling makeSound from Animal class
    }

    void makeSoundFromBird() {
        Bird::makeSound();  // Calling makeSound from Bird class
    }
};
int main() {
    Bat myBat;
    // Resolving ambiguity using scope resolution operator
    myBat.makeSoundFromAnimal(); // Calls Animal's makeSound()
    myBat.makeSoundFromBird();   // Calls Bird's makeSound()

    return 0;
}
```

**Output:**

```
Animal sound
Bird sound
```

**Explanation:**
- **Both Base Classes** (`Animal` and `Bird`) have a method named `makeSound()`.
- The `Bat` class inherits from both `Animal` and `Bird`. If you try to call `makeSound()` directly on a `Bat` object, the compiler won't know which one to choose because both `Animal` and `Bird` define a `makeSound()` method.
- To resolve the ambiguity, we define two functions `makeSoundFromAnimal()` and `makeSoundFromBird()` in the `Bat` class, each explicitly calling the `makeSound()` method from the respective base class using the **scope resolution operator** (`::`).

![Ambiguity in multiple inheritance — dry run](images/07-multiple-ambiguity-dryrun.svg)

## ④ Hierarchical

One parent, many children:

```cpp
class RBI { };
class ICICI : public RBI { };
class SBI : public RBI { };
```

```cpp
#include <iostream>
using namespace std;
// Base class
class Animal {
public:
    void eat() {
        cout << "This animal is eating." << endl;
    }

    void sleep() {
        cout << "This animal is sleeping." << endl;
    }
};
// Derived class 1
class Dog : public Animal {
public:
    void bark() {
        cout << "The dog is barking." << endl;
    }
};
// Derived class 2
class Cat : public Animal {
public:
    void meow() {
        cout << "The cat is meowing." << endl;
    }
};
int main() {
    // Creating objects of the derived classes
    Dog myDog;
    Cat myCat;

    // Calling functions from the base class Animal
    myDog.eat();      // Inherited from Animal
    myDog.sleep();    // Inherited from Animal
    myDog.bark();     // Defined in Dog
    cout << endl;
    myCat.eat();      // Inherited from Animal
    myCat.sleep();    // Inherited from Animal
    myCat.meow();     // Defined in Cat
    return 0;
}
```

**Output:**

```
This animal is eating.
This animal is sleeping.
The dog is barking.

This animal is eating.
This animal is sleeping.
The cat is meowing.
```

## ⑤ Hybrid

*(H/W: try hybrid with public, private and protected modes.)*

**Hybrid inheritance** is a combination of more than one type of inheritance. It can include combinations of **single inheritance**, **multilevel inheritance**, **multiple inheritance**, or **hierarchical inheritance**. Since C++ allows multiple inheritance, hybrid inheritance occurs when a class is derived from more than one base class, and one or more of those base classes could also be derived from another class.

```cpp
#include <iostream>
using namespace std;
// Base class 1
class Animal {
public:
    void eat() {
        cout << "This animal is eating." << endl;
    }
};
// Base class 2
class Bird {
public:
    void fly() {
        cout << "This bird is flying." << endl;
    }
};
// Derived class 1 (multilevel inheritance)
class Mammal : public Animal {
public:
    void walk() {
        cout << "This mammal is walking." << endl;
    }
};
// Derived class 2 (multiple inheritance)
class Bat : public Mammal, public Bird {
public:
    void sound() {
        cout << "The bat is making sound." << endl;
    }
};

int main() {
    // Creating an object of Bat (derived class)
    Bat myBat;
    // Calling functions from all the base classes
    myBat.eat();    // Inherited from Animal class
    myBat.walk();   // Inherited from Mammal class
    myBat.fly();    // Inherited from Bird class
    myBat.sound();  // Defined in Bat class
    return 0;
}
```

**Output:**

```
This animal is eating.
This mammal is walking.
This bird is flying.
The bat is making sound.
```

> **Note:** private members — **which even a friend function can access** — **protected members can be accessed by that too**!! (A friend gets access to both private and protected members.)

---

## Q. When do we inherit a class in private visibility mode??

### Protected Inheritance (`protected`)

- **When to use:** Use protected inheritance when you want the derived class to inherit the base class's **interface and behavior** but you do not want the base class's **public methods to be directly accessible to outside users**. This kind of inheritance is rarely used and usually employed in cases where the derived class should have access to the base class's protected members, but you don't want the base class's public interface to be exposed as part of the derived class's interface.
- **Effect:** All **public members** of the base class become **protected** in the derived class. **Protected members** stay **protected**. **Private members** are still inaccessible.

### Private Inheritance (`private`)

- **When to use:** Use private inheritance when the derived class **is not meant to be used as a specialized version of the base class**. This is typically used to implement "has-a" or "is-implemented-in-terms-of" relationships, where the base class is used as an internal detail or implementation, but is not part of the public interface of the derived class.
- **Effect:** All **public members** of the base class become **private** in the derived class. **Protected members** remain protected, and **private members** are still inaccessible.

> ⚠ *Correction:* with **private** inheritance, the base's **protected** members also become **private** in the derived class (not "remain protected") — see the visibility table above.

> **Private inheritance is used when we want to hide the base class implementation!!**

---

# Revision & constructors in inheritance

If **private visibility**, then all the members of the base class are private in the derived class.

```cpp
class A { a; b; };
class B : public A { c; d; };

void main() { A obj1; B obj2; }
```

- `obj1` → `a, b`
- `obj2` → `a, b` (of A) + `c, d`

When we do `B obj2;` it's the **responsibility of B to initialize a, b along with c, d**. So it's B's responsibility to call A's constructor: **before executing anything in B's constructor, B's constructor calls A's constructor!!**

```cpp
class B : public A {
    B() : A() {      // in B, first the A constructor is called
    }
};
```

![B obj2 contains the A part — dry run](images/03-object-layout-dryrun.svg)

### Constructors are never inherited

- **First the derived class constructor is called**, and then the parent class constructor is called.
- **First the parent class constructor is executed**, and then the derived class constructor is executed.

Let's see by example:

```cpp
#include <iostream>
using namespace std;

// Base class
class Base {
public:
    Base() {
        cout << "Base class constructor called." << endl;
    }

    Base(int x) {
        cout << "Base class constructor with parameter: " << x << endl;
    }
};

// Derived class
class Derived : public Base {
public:
    // Default constructor for Derived class
    Derived() : Base(10) { // Calling Base class constructor with a parameter
        cout << "Derived class constructor called." << endl;
    }

    // Constructor with a parameter for Derived class
    Derived(int y) : Base(y) { // Calling Base class constructor with a parameter
        cout << "Derived class constructor with parameter: " << y << endl;
    }
};

int main() {
    cout << "Creating object of Derived using default constructor:" << endl;
    Derived d1;  // Calls Base(10), then Derived()
    cout << "\nCreating object of Derived using parameterized constructor:" << endl;
    Derived d2(20);   // Calls Base(20), then Derived(20)

    return 0;
}
```

**Output:**

```
Creating object of Derived using default constructor:
Base class constructor with parameter: 10
Derived class constructor called.

Creating object of Derived using parameterized constructor:
Base class constructor with parameter: 20
Derived class constructor with parameter: 20
```

![Constructor order — dry run](images/04-constructor-order-dryrun.svg)

---

Yesterday we saw: **first the base class constructor is executed & then the derived class constructor is called.**

**Suppose:**

```cpp
class A {
    A(int x) { }
};
class B : public A {
    B() { }          // ← this will call A()
};
int main() {
    B obj;
}
```

> This will call the `A()` constructor — but in `A` we have **not given a 0-argument constructor**. *(So this is a compile error: no default constructor for `A`. Fix: `B() : A(5) { }` or add `A()`.)*

> ★★ **We keep the visibility mode private when we do not want inheritance to go further to the next level!!**

### Example — private multiple inheritance

```cpp
class A {
private:
    int a;
public:
    int setA() { return a; }
    A(int a = 1) { this->a = a; }
};

class B {
private:
    int b;
public:
    int setB() { return b; }
    B(int b = 2) { this->b = b; }
};

class C : private A, private B {
public:
    int setC() {
        return setA() + setB();     // from these public methods we are able to get A.a & B.b
    }
};
```

> *(`setA()`/`setB()` here actually **return** the value — i.e. they behave like getters.)*

### Order of constructor call

`C : private A, private B`
`C()` is called first, then `A()` is called — as A is written first, it is executed first — and then `B()` is called & executed, & after that `C()` is executed.

In C++ multiple inheritance, the order in which constructors are executed follows a specific sequence. The general rule is that the base classes are constructed first, in the order they appear in the inheritance list, and then the derived class constructor is executed.

Here's a breakdown of the constructor execution order:
1. **Base classes**: Constructors of base classes are executed before the constructor of the derived class.
2. **Left to right order**: The base class constructors are called in the order in which they are listed in the derived class's declaration, from left to right.
3. **Derived class**: After the base class constructors have finished executing, the constructor of the derived class is called.

![Multiple inheritance constructor order — dry run](images/05-multiple-ctor-order-dryrun.svg)

---

## Ex: Which `f()` is called?

```cpp
class A {
public:
    int f() { cout << "In A"; }
};
class B {
public:
    int f() { cout << "In B"; }
};
int main() {
    A a;
    B b;
    a.f();      // → In A
    b.f();      // → In B
}
```

**Now we change class B** (and make it `class B : public A`):

```cpp
class B : public A {
    // no method here
};
int main() {
    A a;
    B b;
    a.f();      // → In A
    b.f();      // → In A
}
```

> `b.f()` does **not find `f()` in B**, so it **goes to the parent & checks `f()` in A!!**
> *(For this to work B must inherit from A — `class B : public A`. And since `f()` returns `int` but prints, it should really be `void f()`.)*

![Name lookup goes up to the parent — dry run](images/06-name-lookup-dryrun.svg)
