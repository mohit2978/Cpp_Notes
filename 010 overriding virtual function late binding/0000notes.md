# Overriding, Virtual Functions & Late Binding

> Topics: Overloading vs overriding · Virtual functions · Early (static) vs late (dynamic) binding · Function hiding · Diamond problem & virtual inheritance · Runtime vs compile-time polymorphism · Virtual destructor · `_vptr` & vtable

---

## Overloading vs overriding

We have seen function overloading: same function name in one class. It helps to use the functionality of a function!!
**In function overloading, functions must be in the same scope!!**

See the difference in overloading & overriding:

```cpp
class A {
public:
    void fun() {
        cout << "Base class" << endl;
    }
};
class B : public A {
public:
    void fun() { cout << "derived" << endl; }          // ① overriding (same fn as in A)
    void fun(int x) { cout << "x = " << x; }            // ② overloading
    void fun(double y) { cout << y; }                   // ② overloading
};
```

> **In overriding, we have the same function in the Derived & Base class!!**

![Overriding vs overloading](images/01-overloading-vs-overriding.svg)

## Virtual function

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {                 // ← virtual fn
        cout << "Base class display function" << endl;
    }
};

class Derived : public Base {
public:
    void display() override {  // Override the base class method
        cout << "Derived class display function" << endl;
    }
};

int main() {
    Base* basePtr;
    Derived derivedObj;

    basePtr = &derivedObj;
    basePtr->display();   // Calls Derived class display() due to polymorphism

    return 0;
}
```

**Output:** `Derived class display function`

> **Overriding will still be there if no virtual function is used, but there will be no late binding!!**

```cpp
#include <iostream>

class Base {
public:
    void show() { std::cout << "Base show()" << std::endl; }
};

class Derived : public Base {
public:
    void show() { std::cout << "Derived show()" << std::endl; }
};

int main() {
    Base* basePtr = new Derived();
    basePtr->show();   // Calls Base's show(), not Derived's, due to no 'virtual'
    return 0;
}
```

**Output:** `Base show()`

**Key Points:**
- Without `virtual`, C++ uses **static binding** or **early binding** at compile time, meaning the function that gets called is determined based on the type of the pointer/reference.
- With `virtual`, C++ uses **dynamic binding** or **late binding**, meaning the function that gets called is determined at runtime based on the actual object type.

To summarize, overriding in C++ can happen without the `virtual` keyword, but without it, the function dispatch is static, not dynamic.

```cpp
Derived class *derivedObj;
Parent class *obj1 = &derivedObj;
```

- If **no virtual function** ⇒ the **parent class's** function will be called (the pointer's type).
- If there **is** `virtual` ⇒ the function of **whichever type the object is** will be called.

![Early vs late binding — dry run](images/02-early-vs-late-binding-dryrun.svg)

### Three cases

```cpp
① ParentClass *obj1 = new ParentClass();
   obj1->fun();       // → calls fun() of the Parent class only

② DerivedClass *obj2 = new DerivedClass();
   obj2->fun();       // → calls fun() of the Derived class

③ ParentClass *obj3 = new DerivedClass();
   obj3->fun();       // → if virtual in Parent class, then of the Derived class
                      //   else of the Parent class
```

> In **Java**, case ③ is **virtual by default** — you don't even have to think about it, it's simply late binding!!

**Binding** = linking a function call to its function definition.
- **1, 2** are **early binding**, which is done by the **compiler at compile time**.
- **3** is **late binding**, which is done at **runtime**.

### Pointer to a derived object

```cpp
A obj;      B bobj;
A *pa;      B *pb;          // A is the parent class, B is derived from A; both have function f()!!

pa = &bobj;
pa->f();    // → calls f() of the Base class, as f() of pa's type (A) will be called!!
```

Now, if we want `bobj`'s type, i.e. the **Derived** class function, to be called, then we make `f()` **virtual** in A & override that virtual function in B:

```cpp
A *pa = &bobj;
```

`pa` can hold an A-type class, and that is present in the Derived class: **B = (A + something)**, so `pa` can point to an object of B (it points at the A part inside `bobj`).
**But A does not have the B class part, so `pb` cannot point to an A.**

## Key Differences

| Feature | Function Overloading | Function Overriding |
|---|---|---|
| Definition | Multiple functions with the same name but different signatures. | Redefining a base class function in a derived class with the same signature. |
| Parameters | Functions must have different parameters (in number or type). | Functions must have the same signature (name, return type, parameters). |
| Return Type | Return type does not differentiate overloaded functions. | Return type must match the base class function. |
| Scope | Happens within the same class. | Happens across base and derived classes. |
| Polymorphism Type | Compile-time (static) polymorphism. | Runtime (dynamic) polymorphism. |
| Use of Virtual | Not needed. | Virtual keyword is required in the base class function to enable overriding. |

> ⚠ As noted above, overriding (redefining) works **without** `virtual` too — `virtual` is what makes the call **dynamic** (runtime polymorphism).

## ★★ Function hiding — why is this an error?

```cpp
class A {
public:
    void f1() { }
};
class B : public A {
public:
    void f1(int x) { }
};
void main() {
    B obj;
    obj.f1();      // Error!! why??
}
```

`obj.f1()` **first looks in class B** for `f1()`. It **found the same function name in class B**, so it **will not search anywhere else** — we only search in B. Now it gets the parameters, but in `obj.f1()` we haven't passed any parameter, so it gives an **error!! As the function is not found!!**

> **Early binding means the compiler works on the type of the object.**

![Function hiding — dry run](images/07-function-hiding-dryrun.svg)

---

# Diamond problem

```
      A
    ↗   ↖
   B1    B2
    ↖   ↗
      C
```

- C gets properties of A **through B1**.
- C gets properties of A **through B2**.

Now what will C do? **C has multiple copies of A through multiple paths!!** Now there's ambiguity — how will the compiler resolve it??
**This is called the Diamond problem!!** The solution is **Virtual Inheritance** — we will see it later!!

We know early binding is done on the basis of the class of the object.

> ★★ **Why do inheritance??**
> - **Reusability**
> - **Extendability**

---

## Overloading vs overriding vs hiding (revision)

- **Function overloading** always happens in the **same scope**, not derived & base class. It has the same name but differs in the no. of arguments or type of arguments.
- **Function overriding** is based on inheritance: Base → `f()`, derived **overrides** function `f()`.
- **Function hiding:** Base → `f()`, derived → `f(int x)`. The derived class has a same-name function but a different no. of arguments. Now when a derived class object calls `f()`, it **will not go to the base class `f()`**.

```cpp
ParentClass *obj = new DerivedClass();
obj->fun();     // → if virtual in Parent class, then of the Derived class   → Runtime polymorphism
                //   else of the Parent class                               → Compile-time polymorphism
```

> ★★ If there's **no virtual function**, then it won't look at **what type of object** it's being called from (only the pointer's type). **This is called early binding.**

```
ParentClass *obj = new DerivedClass()
└── this is the static type (pointer type)     └── which class's data obj holds
    — we know obj is a ParentClass pointer,        depends on runtime: whether its own
      it will always stay the same                  class's data, its child's or its
                                                    grandchild's → so it is called the
                                                    DYNAMIC data type of obj
```

> ⚠ *Wording fix:* the handwritten note calls `ParentClass*` the "dynamic type". The pointer's declared type (`ParentClass*`) is the **static type**; the type of the object it actually points to (`DerivedClass`) is the **dynamic type**.

**When the parent class has a virtual function `f()` & the derived class also has `f()`, then `obj->f()` will be late binding or runtime binding.**

## Virtual function

In C++, a **virtual function** is a function that is defined in a base class and is meant to be overridden in a derived class. The main purpose of virtual functions is to support **polymorphism**, which allows you to call derived class methods through base class pointers or references.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void show() {  // virtual function
        cout << "Base class show function" << endl;
    }
};

class Derived : public Base {
public:
    void show() override {  // override the virtual function   ← 'override' is not necessary, just optional
        cout << "Derived class show function" << endl;
    }
};

int main() {
    Base* basePtr;
    Derived derivedObj;

    // Base pointer points to Derived object
    basePtr = &derivedObj;

    // Calls Derived class's show function due to virtual mechanism
    basePtr->show();  // Output: Derived class show function

    return 0;
}
```

### ★ Important point — virtual destructor

**Destructor:** It's recommended to declare destructors as virtual in base classes if they are intended to be inherited. This ensures that the destructor of the derived class is called when an object is deleted through a base class pointer.

**Virtual Destructor Example:**

```cpp
class Base {
public:
    virtual ~Base() {
        cout << "Base class destructor" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() override {
        cout << "Derived class destructor" << endl;
    }
};

int main() {
    Base* basePtr = new Derived();
    delete basePtr;  // Correctly calls Derived's destructor and then Base's destructor
    return 0;
}
```

Without a virtual destructor, only the base class destructor would be called, potentially causing resource leaks or undefined behavior.

![Virtual destructor — dry run](images/06-virtual-destructor-dryrun.svg)

- **Early binding** is called **static binding**.
- **Late binding** is called **dynamic binding**.

By default there's early binding, so the compiler goes to the class of the object's type, sees function `f()` & sees it is **virtual**. Now the compiler gets to know we need to **decide at runtime** which function to run.

### Ex

```cpp
#include <iostream>
using namespace std;
class Animal {
public:
    // Virtual function
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }
};
class Dog : public Animal {
public:
    // Overriding the virtual function
    void sound() override {
        cout << "Dog barks" << endl;
    }
};
class Cat : public Animal {
public:
    // Overriding the virtual function
    void sound() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    // Creating objects of derived classes
    Animal* animal1 = new Dog();
    Animal* animal2 = new Cat();

    // Calling the virtual function
    animal1->sound();  // Outputs: Dog barks
    animal2->sound();  // Outputs: Cat meows

    // Clean up memory
    delete animal1;
    delete animal2;

    return 0;
}
```

**Output:**

```
Dog barks
Cat meows
```

**Let's see what if we change line 27** to `Animal* animal1 = new Animal ();`:

**Output:**

```
Animal makes a sound
Cat meows
```

> At **runtime**, based on the **type of object we attach to the pointer**, this `sound()` is called — whether `Animal()`, `Cat()` or `Dog()`'s `sound()` will be called.

![animal->sound() — dry run](images/03-animal-sound-dryrun.svg)

---

# Virtual Inheritance

In C++, **virtual inheritance** is a mechanism used to solve the **diamond problem** in multiple inheritance. When a class inherits from more than one class that shares a common ancestor, virtual inheritance ensures that the common ancestor is only instantiated once, preventing ambiguity and redundancy.

**The diamond problem:**

```cpp
class A {
public:
    A() {
        std::cout << "A constructor\n";
    }
};

class B : public A {
public:
    B() {
        std::cout << "B constructor\n";
    }
};

class C : public A {
public:
    C() {
        std::cout << "C constructor\n";
    }
};

class D : public B, public C {
public:
    D() {
        std::cout << "D constructor\n";
    }
};
```

In the above case, `D` inherits from both `B` and `C`, which in turn both inherit from `A`. If `D` were to instantiate an object, the constructor of `A` would be called twice—once by `B` and once by `C`. This leads to redundancy and ambiguity.

**Solution:**

```cpp
class A {
public:
    A() {
        std::cout << "A constructor\n";
    }
};

class B : virtual public A {
public:
    B() {
        std::cout << "B constructor\n";
    }
};

class C : virtual public A {
public:
    C() {
        std::cout << "C constructor\n";
    }
};

class D : public B, public C {
public:
    D() {
        std::cout << "D constructor\n";
    }
};

int main() {
    D d;
    return 0;
}
```

**Output:**

```
A constructor
B constructor
C constructor
D constructor
```

### Key Points about Virtual Inheritance

1. **Virtual inheritance** ensures that the base class (`A` in this case) is shared and instantiated only once, even if it is inherited by multiple derived classes.
2. When a derived class inherits virtually from a base class, the **most derived class** (in this case, `D`) is responsible for calling the constructor of the virtual base class.
3. The **constructor of the virtual base class** (A) is called first, followed by the constructors of the other classes in the inheritance chain.

### Why Use Virtual Inheritance?

- **Prevents ambiguity**: In multiple inheritance, if a base class is inherited by more than one class, virtual inheritance ensures only a single instance of that base class.
- **Reduces redundancy**: It ensures that only one copy of the virtual base class exists in the final object.

![Diamond problem vs virtual inheritance — dry run](images/04-diamond-virtual-inheritance-dryrun.svg)

---

# Why do we need virtual functions??

**To access an overridden function using a base class (pointer to a derived) object!!**

We know the output of the program below:

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    // Virtual function to be overridden
    virtual void display() {
        cout << "Base class display function." << endl;
    }
};

class Derived : public Base {
public:
    // Overriding the display function
    void display() override {
        cout << "Derived class display function." << endl;
    }
};

int main() {
    Base* basePtr;            // Base class pointer
    Derived derivedObj;       // Derived class object
    basePtr = &derivedObj;    // Pointing to derived class object

    // Dynamic dispatch: Calls the overridden method in Derived class
    basePtr->display();       // Output: "Derived class display function."

    return 0;
}
```

**Output:** `Derived class display function.`

### ★★ Can you tell the output of this??

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    // Virtual function to be overridden
    virtual void display() {
        cout << "Base class display function." << endl;
    }
};

class Derived : public Base {
public:

};

int main() {
    Base* basePtr;            // Base class pointer
    Derived derivedObj;       // Derived class object
    basePtr = &derivedObj;    // Pointing to derived class object

    // Dynamic dispatch: Calls the overridden method in Derived class
    basePtr->display();       // Output: "Derived class display function."

    return 0;
}
```

**Output:** `Base class display function.`

> It displays the Base class `display()` function because of the inheritance of Base in Derived: as Derived doesn't have `display()`, it calls `display()` of Base. **But remember, this is not overriding!!**

### See

```cpp
class A { };
class B { int f() { return 0; } };
int main() {
    A *aptr = new B();
    aptr->f();
}
```

**Now the output??**

**Sol →** The output will be an **error**, as first it searches in class A, because by default early binding happens!! And then, if the function in class A is virtual, then runtime polymorphism happens — but here `f()` isn't even in A, so **error!!**

> *(As written, `class B` doesn't inherit from `A`, so `A *aptr = new B();` is already an error. Even with `class B : public A`, `aptr->f()` fails because A has no `f()`.)*

---

# `_vptr` & vtable

For a class having **(at least 1 virtual function)**, the compiler maintains **one more pointer** along with the `this` pointer (`*this`), i.e. **`_vptr`** (with an underscore).

In C++, the `_vptr` (virtual pointer) is an internal mechanism used to implement **runtime polymorphism**. It is an implicit pointer that the C++ compiler generates for classes with virtual functions. This pointer allows the program to determine which function to call when a virtual function is invoked on an object, especially when the object is referred to by a base class pointer or reference.

### How `_vptr` works

1. **Virtual Table (`vtable`)**: When a class contains virtual functions, the compiler creates a **virtual table** (vtable) for that class. This vtable is an array of function pointers, where each entry corresponds to a virtual function defined in the class. If the function is overridden in a derived class, the vtable of that class will have the overridden function pointer instead.
2. **_vptr**: Each object of a class with virtual functions contains a hidden pointer, `_vptr`, which points to the vtable of the class. This pointer is set during object construction and is used during function calls on objects via base class pointers or references.
3. **Dynamic Dispatch**: When a virtual function is called on an object, the program uses the `_vptr` to look up the appropriate function in the vtable and calls the correct function, even if the call is made through a base class pointer or reference. This mechanism allows C++ to support **dynamic polymorphism**.

### Key Concepts

- **vtable**: A structure that stores the addresses of virtual functions for a class.
- **_vptr**: A pointer inside an object that points to the vtable of its class.

### How Virtual Table Works

1. Each class with virtual functions has its own vtable.
2. Each object of that class has a hidden pointer (`_vptr`) to the corresponding vtable.
3. When a virtual function is called on an object (via a pointer or reference to the base class), the program uses the `_vptr` to look up the correct function in the vtable and call it.

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void show() {                     // → this will have a _vptr
        cout << "Base class show function" << endl;
    }
};

class Derived : public Base {
public:
    void show() override {                    // → it has a virtual fn due to inheritance of Base,
        cout << "Derived class show function" << endl;   //   so a _vptr will be associated with it too
    }
};

int main() {
    Base* basePtr;
    Derived derivedObj;

    basePtr = &derivedObj;
    basePtr->show();  // Calls Derived class version of show

    return 0;
}
```

- For every class there is an **array maintained by the compiler**; that table is called the **vtable**. The `_vptr` is part of the object — no object, no `_vptr`.
- So **A & B have their own vtables**.

### Pointer to a function

```cpp
int Add(int, int);
int (*ptr)(int, int);      // → pointer to the Add fn
```

`(*ptr)` → pointer to a function. Here `ptr` is a pointer to the `Add` function.

**The vtable is an array of pointers to functions** — specifically to **virtual** functions. So the vtable has entries of pointers to virtual functions. **`_vptr` is a pointer to that table.**

```
vtable: [ | | | | ]
         ↑
       _vptr
```

```cpp
A {
    f();
    g();     ┐ virtual
    h();     ┘
    i();
}

B : public A {
    f()
    g()
    j()
}
```

Both classes will have a vtable attached to them, as B is inherited from A — so B also inherited the virtual functions.

### Example — `A a;`

| function | address |
|---|---|
| f() | 1000 |
| g() | 2000 |
| h() | 3000 |
| i() | 4000 |

**A vtable** = `[ 2000 | 3000 ]` → pointers to `g()` and `h()` (the virtual ones).

As A's virtual functions are inherited by B, **B's vtable will be created too**:

| B's function | address |
|---|---|
| f() | 5000 |
| g() | 6000 |
| j() | 7000 |

**B vtable** = `[ 6000 | 3000 ]`
- Pointer to `g()`: as `g` is present in B, it's pointed to **B's `g()`** (6000).
- `h()` is also virtual in B, but B has no definition of it, so in B's vtable the pointer to `h()` will point to **`h()` of the A class** (3000).

> If B has its own, point to that; else point to the base class's one, if it doesn't have its own!!

### `A *p = new A();`

`p` → object with `_vptr = 100` → **A vtable** (at address 100).
`p` has a `_vptr` (as `_vptr` is associated with the object) & that `_vptr` points to the vtable of A.

```cpp
p->g();    ┐ A's versions will run
p->h();    ┘
```

### `A *p = new B();`

Now `_vptr` (= 300) **will point to the B vtable** — **that's how runtime polymorphism or late binding works**.

![_vptr and vtable — dry run](images/05-vtable-vptr-dryrun.svg)

---

## Doubt: `A* a = new A()` or `A* a = new A`?

Yes, you're right! Both of the following are correct and valid C++ syntax:
1. `A* a = new A();`
2. `A* a = new A;`

Both expressions dynamically allocate memory for an object of type `A` on the heap and store the pointer to that object in the variable `a`. Here's a breakdown of the differences:

1. `A* a = new A();`
   - This explicitly calls the constructor of class `A` with parentheses, which is equivalent to `new A()` in most cases.
   - This is useful when you want to ensure the default constructor (or any specific constructor) is invoked explicitly.
2. `A* a = new A;`
   - This syntax relies on the default constructor of `A` being invoked. The parentheses are optional in C++ when no arguments are passed to the constructor.
   - This is a shorthand and typically used when no specific constructor arguments are needed.

**Summary:** Both of these declarations allocate a new object of type `A` on the heap and store the address of the object in the pointer `a`. The difference lies in the syntax — the first explicitly uses parentheses, while the second omits them. The result, however, is the same in terms of functionality.

> *(One small difference: for a class with **no** user-written constructor, `new A()` zero-initializes the members while `new A` leaves them uninitialized.)*
