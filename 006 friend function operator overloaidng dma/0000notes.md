# Friend Function, Operator Overloading & Dynamic Memory Allocation

> Topics: Revision (`\n` vs `endl`, macros vs inline) · Copy constructor questions · DMA (`new` / `delete`) · `this` pointer · Operator overloading · Friend functions

---

# Revision

## `\n` vs `endl`

- `\n` and `endl` do the same task, but **`endl` flushes the buffer** after taking you to the next line!! (`endl` is called a **manipulator**.)
- So in **competitive programming (CP)** we use `\n`, as it is **faster** — it only takes you to the next line!!

- Insertion operator → `<<`
- Extraction operator → `>>`

## ★★ Macros vs Inline function

> With the `inline` keyword we are giving the compiler a **suggestion** that it can make this function inline.

Using **inline functions** instead of **macros** in C++ is preferred because inline functions offer several advantages over macros. Let's explore the key differences and reasons to use inline functions.

### 1. Type Safety

**Macros:**
- Macros are processed by the preprocessor and do not perform type checking.
- This can lead to unexpected behavior if the macro arguments are of an unexpected type.

```cpp
#define SQUARE(x) x * x

int result = SQUARE(5 + 1); // Expands to 5 + 1 * 5 + 1 = 5 + 5 + 1 = 11 (wrong)
```

**Inline Functions:**
- Inline functions are type-safe because they are part of the compiler's code generation process.
- They behave like normal functions, with proper type checking and scoping.

```cpp
inline int square(int x) {
    return x * x;
}

int result = square(5 + 1); // Correctly evaluates as (5 + 1) * (5 + 1) = 36
```

![Macro vs inline — dry run](images/01-macro-vs-inline-dryrun.svg)

*(Just read it)*

### 2. Debugging and Readability

**Macros:**
- Since macros are replaced directly in the code by the preprocessor, debugging tools cannot trace them. This makes debugging harder.

**Inline Functions:**
- Inline functions are visible to the debugger because they are actual functions in the code.
- The debugger can step into an inline function to check its behavior.

### 3. Scoped Names

**Macros:**
- Macros are global and have no scoping rules, which can lead to name clashes and unexpected behavior.

```cpp
#define MAX 100

void test() {
    int MAX = 50; // Conflicts with the macro definition
    cout << MAX; // Outputs 100 instead of 50
}
```

**Inline Functions:**
- Inline functions obey scoping rules, which prevents naming conflicts.

```cpp
inline int max(int a, int b) {
    return (a > b) ? a : b;
}

void test() {
    int max = 50; // No conflict with the inline function
    cout << max; // Outputs 50
}
```

### 4. Functionality

**Macros:**
- Macros are simple text substitutions and cannot include advanced functionality like type checking, default arguments, or overloading.

```cpp
#define INCREMENT(x) x + 1

cout << INCREMENT(5); // Works
cout << INCREMENT("A"); // Works, but logically incorrect
```

**Inline Functions:**
- Inline functions can have:
  - Type checking
  - Default arguments
  - Function overloading
  - Template support

### 5. Performance

**Macros:**
- Macros are replaced in the code, which can improve performance but often results in increased code size due to repeated substitution.

**Inline Functions:**
- Inline functions offer the same performance benefit as macros by avoiding function call overhead.
- However, the compiler decides whether to inline the function or not based on optimization settings, avoiding unnecessary code bloat.

### 6. Better Error Handling

**Macros:**
- Errors in macros can be cryptic and hard to debug because the preprocessor replaces the macro text before compilation.

**Inline Functions:**
- Errors in inline functions are reported by the compiler with clear messages, making them easier to debug.

### Summary of Differences ★

| Aspect | Macros | Inline Functions |
|---|---|---|
| Type Safety | No | Yes |
| Debugging | Hard to debug | Debugger-friendly |
| Scoping | Global, no scope rules | Scoped, obeys C++ rules |
| Error Handling | Hard to trace | Compiler provides clear messages |
| Advanced Features | Not supported | Supports overloading, templates |
| Performance | Can improve speed but increase size | Compiler optimizes for speed and size |

### When to Use Inline Functions

1. For small, frequently used functions (like getters, setters, or mathematical computations).
2. When you want to avoid the pitfalls of macros while maintaining performance.
3. When you need type checking, scoping, or debugging.

> **Good question:** Macros vs inline function.

## Questions to remember

- **To access a static function in C++ we can use `object.`** — but that is **not recommended!!** (use `ClassName::f()`).

- **In a copy constructor, why do we use a reference variable?**

  ```cpp
  classname(classname &t) {
  }
  ```

  If we don't put `&`, then when you call the copy constructor, the object you pass is passed into the parameter **by copying**. Suppose you do `classname copy = original;` → `original` is passed to `t`. Now `t = original` — so for this, **again the copy constructor is called**, as `t` is a copy of `original` — and in this case you will be in **∞ recursion!!**

- **For the copy constructor a question can be: is the `=` (equal to) operator implemented automatically in a class?!** → **Yes.** *(The compiler also gives a default copy-assignment operator `=`.)*

- **Remember:** A reference variable **can't be null**. It is just an **alias** of the original variable!! A reference variable does not occupy any (separate) memory in C++, as it is just a **label**.

---

# DMA (Dynamic Memory Allocation)

**In C** → `malloc`, `calloc`, `realloc`

```c
void func() {
    int *p;                          // local var.
    p = malloc(sizeof(int));         // p → [ heap block ]
}                                    // ← scope
```

### Static memory vs dynamic memory allocation

| Static memory | Dynamic memory allocation |
|---|---|
| Memory is **not** allocated at compile time, **but** the scope and how much memory will be given are **all decided at compile time** for local variables. | Memory is assigned **on the heap & at runtime**. |
| At runtime it **can't change!!** | In C, we can `realloc` for variables (pointers) created by `malloc`. |

```c
void main() {
    int p;      // local var. → static memory
}
```

- In C, we do `int *p = (int *) malloc(sizeof(int));` → by this we do **allocation of memory at runtime**. To use this we include the header **`stdlib.h`**.

## In C++

| C++ | C |
|---|---|
| (i) **`new`** keyword / operator | `malloc`, `calloc`, `realloc` |
| (ii) **`delete`** keyword / operator | `free` |

```cpp
// syntax:  new data_type
int *p;
p = new int;     // → to allocate an int dynamically (like = malloc())
```

> **Dynamically ⇒ the decision of how many memory bytes is taken at runtime.**

### For arrays

```cpp
int *p;
p = new int[5];     // new returns the address (1000), so we store it in a pointer
```

`p` (1000) → `[ | | | | ]` at address 1000.

### For a class

```cpp
class Product {
};
void main() {
    Product *ptr = new Product;
}
```

> **`ptr` is a pointer in the stack, but the memory allocated is in the heap.**

```cpp
class Product { int var; int f(); };
int main()
{
    Product *p = new Product;     // no brackets needed here like Java
    p->var;                       // ┐ to access variables & functions
    p->f();                       // ┘ through a pointer
}
```

> *(Both `new Product;` and `new Product();` are valid in C++ — Java always needs `new Product()`.)*

```cpp
main() {
    class_name *ptr = new class_name;     // ptr → [ x | y ]
}
// ptr->x   ptr->y
```

**Memory leak** happens when the **pointer pointing to the heap gets deleted** as it goes out of scope, **but the heap memory is still allocated!!** So new heap memory is reserved for **no one!!** This is **memory leak!!**

### Freeing heap memory with `delete`

```cpp
complex *ptr = new complex;     int *ar;                    int *p;
delete ptr;                     ar = new int[5];            p = new int;
                                delete []ar;                delete p;
```

> **To free up heap space — it is very important, else it leads to memory leak.**

![new / delete — dry run](images/02-dma-new-delete-dryrun.svg)

---

# ★★ `this` Pointer

**`this` pointer** is a **local object pointer** that is available in **every instance member function** (object specific task perform) which **contains the address of the caller object**.

```cpp
int *p;
char *q;
float *r;
```

```cpp
main() {
    complex c1;
    c1.print();       // c1 is calling
    c2.print();
}

class complex {
    void print() {
        ...
    }
}
```

```cpp
main() {
    // when we call p1.print()
    print(&p1);       // ← something like this is happening
}

void print(product *this)     // &p1 is passed to this
{
    cout << this->x;     // ✓
    cout << this->y;     // ✓
}
```

> `this` pointer, `new`, `delete` → are keywords.

```cpp
void main() {
    complex c1, c2;
    c1.print();
    c2.print();
}

class complex {
private:
    int real;
    int imag;
public:
    void print() {       // IMF (instance member function)
        cout << real << " + " << imag << " i" << endl;
    }
};
```

- `c1.print()` : **c1 is the calling object**
- `c2.print()` : **c2 is the calling object**

> ★★ **`this` pointer:** A local object pointer that is present in every **IMF** (instance member function) which **points to the calling object** (holds the address of the calling object).

![this as a hidden argument — dry run](images/03-this-hidden-arg-dryrun.svg)

### Ex 1 of `this` pointer

```cpp
#include <iostream>
using namespace std;

class MyClass {
private:
    int value;

public:
    MyClass(int value) { // Parameter name is the same as the member variable
        this->value = value; // Use 'this' to differentiate
    }

    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    MyClass obj(42);
    obj.display(); // Output: Value: 42
    return 0;
}
```

### Ex 2 of `this` pointer

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
    MyClass() {
        someFunction(this); // Passing 'this' to another function
    }

    void display() {
        cout << "Display function called." << endl;
    }

private:
    static void someFunction(MyClass* obj) {
        obj->display(); // Accessing the object via 'this'
    }
};

int main() {
    MyClass obj; // Constructor will call someFunction
    return 0;
}
```

### Best Practices

1. Use `this` to disambiguate member variables and parameters only when necessary.
2. Avoid calling virtual functions inside constructors.
3. Be careful when passing `this` to other functions or methods, as the object may not be fully constructed.

### ★★ Avoid Calling Virtual Functions in a Constructor

- If a virtual function is called within a constructor using `this`, the version of the function in the **base class** will be called, even if it is overridden in a derived class.
- This is because the derived part of the object is not yet initialized during the base class's constructor.

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    Base() {
        this->show(); // Calls Base's show(), not Derived's
    }

    virtual void show() {
        cout << "Base class show()" << endl;
    }
};

class Derived : public Base {
public:
    void show() override {
        cout << "Derived class show()" << endl;
    }
};

int main() {
    Derived d; // Output: Base class show()
    return 0;
}
```

**Why:** At the time the base class's constructor is executed, the derived class's portion of the object is not yet constructed.

![Virtual call inside a constructor — dry run](images/07-virtual-in-ctor-dryrun.svg)

---

# Operator Overloading

### Add 2 complex numbers → with functions

```cpp
// c1 + c2  ⇒  c1.add(c2)
c1.Add();   ┐
c2.Add();   ┘ → Add(complex c) { ... }
```

```cpp
c1.Add(c2);      // c1 → 1st complex no.,  c2 → 2nd complex no.
                 // c1 = c1 + c2
class complex {
    void Add(complex t) {
        real = real + t.real;
        imag = imag + t.imag;
    }
}
```

> `c = a + b` is valid, as `+` knows `a`, `b` are `int` & `+` knows how to work on `int` data types. **But `+` does not know how to work on user defined classes** — so for that we need to **tell `+` that this is how you operate**, by **operator overloading**.

### Operator vs function

```cpp
// ① operator
int main() {
    int x = 10, y = 20, Ans;
    Ans = x * y;          // operator
}

// ② function
int Multiply(int x, int y) {
    int Prod = 0;
    while (y-- > 0)
    {
        Prod = Prod + x;
    }
    return Prod;
}
```

> In ① we are doing it directly; in ② we are doing the same thing by a function!!

| Operator | Function |
|---|---|
| i) `2 * 3` → **infix** | i) `Multiply(2, 3)` → **prefix** |
| ii) 1 or 2 or 3 operands | ii) 0 or any no. of args |
| iii) Always produces 1 result | iii) Up to 1 result (0 or 1) — (`void`) |
| iv) Predefined | iv) Need (to be defined) |

- The **operator works in infix form**.
- The **function works in prefix form** — see, as `2 * 3` is written as `*(2, 3)` ⇒ `Multiply(2, 3)`.

```cpp
c3 = c1.add(c2);      // function
c3 = c1 + c2;         // I want + to work on complex no. (user defined) the same way it works on built-in data types
```

> I do **not** want to add as a function — I want the **addition operator** to work on `c1`, `c2` as it works on integers!!

## Ex 1 — `+` operator overloaded

```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    // Constructor
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Overload the + operator
    Point operator+(const Point& other) {
        return Point(x + other.x, y + other.y);
    }

    // Method to display the point
    void display() const {
        cout << "(" << x << ", " << y << ")";
    }
};

int main() {
    Point p1(3, 4);
    Point p2(1, 2);

    Point p3 = p1 + p2; // Calls the overloaded + operator

    cout << "Point 1: ";
    p1.display();
    cout << "\nPoint 2: ";
    p2.display();
    cout << "\nSum: ";
    p3.display();

    return 0;
}
```

**Output:**

```
Point 1: (3, 4)
Point 2: (1, 2)
Sum: (4, 6)
```

## Ex 2 — overloaded `==` operator

```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Overload the == operator
    bool operator==(const Point& other) const {
        return (x == other.x && y == other.y);
    }

    void display() const {
        cout << "(" << x << ", " << y << ")";
    }
};

int main() {
    Point p1(3, 4);
    Point p2(3, 4);
    Point p3(1, 2);

    cout << "p1 == p2: " << (p1 == p2 ? "true" : "false") << endl;
    cout << "p1 == p3: " << (p1 == p3 ? "true" : "false") << endl;

    return 0;
}
```

**Output:**

```
p1 == p2: true
p1 == p3: false
```

![operator+ and operator== — dry run](images/04-operator-plus-dryrun.svg)

### Rules

1. **Cannot Overload Certain Operators:**
   - The following operators cannot be overloaded:
     - `::` (scope resolution)
     - `.` (member access)
     - `.*` (member pointer access)
     - `sizeof` (size operator)
     - `typeid` (runtime type information)
2. **Preserve Operator Behavior:**
   - Overloading should respect the intuitive behavior of the operator to avoid confusion.
3. **Friend Function Overloading:**
   - Sometimes, operators (like `<<` or `>>`) require overloading as friend functions.

## Ex 3 — overloading `<<` with a friend function

```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Friend function to overload <<
    friend ostream& operator<<(ostream& out, const Point& p) {
        out << "(" << p.x << ", " << p.y << ")";
        return out;
    }
};

int main() {
    Point p1(3, 4);
    cout << "Point: " << p1 << endl;
    return 0;
}
```

**Output:** `Point: (3, 4)`

**Friend function overloading** in C++ is used when an operator needs to access **private** or **protected** members of a class but cannot do so as a regular member function. By declaring a non-member function as a `friend` of the class, it gains access to the private/protected members.

This approach is especially useful when the operator:
1. Operates on two different types (e.g., `cout << obj`).
2. Requires access to the internal state of the object but cannot be a member of the class.

### Why Use Friend Functions?

1. **Access to Private and Protected Members:**
   - Friend functions can access private and protected members of the class, which is necessary for many operator overloads.
2. **Non-Member Operators:**
   - Some operators (e.g., `<<`, `>>`, or `+` with non-class types on the left-hand side) cannot be member functions but still need access to the class's data.
3. **Symmetry in Binary Operations:**
   - For binary operations (e.g., `+`, `-`, `*`), friend functions allow symmetry, enabling operations where the left operand is not the class type.

### How Operator Overloading Works

1. Operators in C++ are essentially functions with special syntax.
2. When overloading an operator as a **member function**, the left-hand operand must be an instance of the class to which the member function belongs.
   - This is because the member function implicitly receives the object (on which it is called) as the left-hand operand via `this`.

### Why `<<` and `>>` Cannot Be Member Functions

The `<<` (insertion) and `>>` (extraction) operators are typically used to work with streams like `std::ostream` and `std::istream`. Here's why they cannot be implemented as member functions of your class:

1. **Stream Object (`std::ostream` or `std::istream`) is the Left-Hand Operand:**
   - When you write:
     ```cpp
     std::cout << myObject;
     ```
     The left-hand operand (`std::cout`) is an instance of `std::ostream`, not your custom class.
   - Since `std::ostream` is not your class, you cannot define `operator<<` as a member function of your class because member functions always have the left-hand operand bound to the class instance.
2. **Non-Member Functions Are Needed:**
   - To make `<<` or `>>` work with `std::ostream` or `std::istream` on the left, the operator needs to be a **non-member function**.
   - However, to access private or protected members of your class, this non-member function can be made a **friend function** of the class.

> When we do `cout << object`: `cout` = op1, `<<` = operator, `object` = op2.
> **op1 is not of the same class** to which the member function (the overloaded operator function) would be part of — it is an **`ostream` class object**.

![cout << p1 with a friend operator<< — dry run](images/05-friend-insertion-dryrun.svg)

---

# Friend Functions

Let's see some details about friend functions.

In C++, a **friend function** is a non-member function that is given special permission to access the private and protected members of a class. While it is not a member of the class, it is declared inside the class with the keyword `friend`.

### Why Use Friend Functions?

1. **Access to Private Members:**
   - Normally, private and protected members of a class cannot be accessed directly from outside the class. A friend function bypasses this restriction and can access them directly.
2. **Non-Member Utility:**
   - Friend functions allow functions that logically belong to a class to operate on its data without becoming part of the class interface.
3. **Operator Overloading:**
   - They are often used in cases where operator overloading requires access to private data but cannot logically be a member function (e.g., `<<` and `>>`).

### Syntax of Friend Function

**Declaration:** A friend function is declared inside the class with the keyword `friend`.

```cpp
class ClassName {
    private:
        int data;

    public:
        friend void friendFunction(ClassName obj); // Declaration
};
```

**Definition:** The friend function is defined outside the class as a regular function.

```cpp
void friendFunction(ClassName obj) {
    cout << "Accessing private data: " << obj.data;
}
```

> As it doesn't belong to the class, it has **no `ClassName::fn()`**.
> Also, a **static function** is used to access static members, if you think "static data don't belong to the class".

### Example

```cpp
#include <iostream>
using namespace std;

class Box {
private:
    int length;

public:
    Box(int l) : length(l) {}

    // Declare the friend function
    friend void printLength(Box b);
};

// Define the friend function
void printLength(Box b) {
    cout << "Length of the box: " << b.length << endl; // Accessing private member
}

int main() {
    Box b1(10);
    printLength(b1); // Calls the friend function
    return 0;
}
```

### ★★ Key Characteristics of Friend Functions

1. **Not a Member Function:** ✓
   - It is defined outside the class but has access to private and protected members of the class.
2. **Declared with `friend` Keyword:** ✓
   - The keyword `friend` is used in the class to declare the function.
3. **Defined Like a Normal Function:** ✓
   - A friend function is not scoped to the class, so it is defined as a regular function.
4. **Does Not Use `this` Pointer:** ✓
   - Since it is not a member of the class, a friend function does not have access to the `this` pointer of the class.

### Friend function across multiple classes

When a function needs to access private members of multiple classes:

```cpp
#include <iostream>
using namespace std;

class ClassA; // Forward declaration

class ClassB {
private:
    int dataB;

public:
    ClassB(int b) : dataB(b) {}
    friend void sum(ClassA a, ClassB b); // Friend function declaration
};

class ClassA {
private:
    int dataA;

public:
    ClassA(int a) : dataA(a) {}
    friend void sum(ClassA a, ClassB b); // Friend function declaration
};

// Friend function definition
void sum(ClassA a, ClassB b) {
    cout << "Sum: " << (a.dataA + b.dataB) << endl;
}

int main() {
    ClassA objA(5);
    ClassB objB(10);
    sum(objA, objB); // Calls the friend function
    return 0;
}
```

**Output:** `Sum: 15`

![Friend across two classes — dry run](images/06-friend-two-classes-dryrun.svg)

### Disadvantages of Friend Functions

1. **Breaks Encapsulation:**
   - They violate the principle of encapsulation by giving access to private data to external functions.
2. **Maintenance Overhead:**
   - Overusing friend functions can make the code harder to maintain and understand.
3. **Coupling:**
   - They increase coupling between the class and the friend function.

### When to Use Friend Functions?

- When a non-member function needs access to private/protected data.
- When overloading operators that require the left operand to be something other than the class type (e.g., `<<`, `>>`).
- For utility functions that operate on multiple classes and need access to their private members.

## Ex 4 of operator overloading — `>>`

```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    Point() : x(0), y(0) {}

    // Friend function declaration to overload >>
    friend istream& operator>>(istream& in, Point& p);
};

// Non-member friend function definition
istream& operator>>(istream& in, Point& p) {
    cout << "Enter x: ";
    in >> p.x;
    cout << "Enter y: ";
    in >> p.y;
    return in;
}

int main() {
    Point p1;
    cin >> p1; // Uses the overloaded >> operator
    cout << "You entered: " << p1 << endl; // Uses the overloaded << operator
    return 0;
}
```

> ⚠ This class only overloads `>>`. For the `cout << p1` line to compile, also add the `friend ostream& operator<<(ostream& out, const Point& p)` from Ex 3.
