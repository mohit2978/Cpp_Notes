# Introduction to C++

> Topics: History of C++ · Why C++ / OOPs · Class & Object · Input/Output (`cin`/`cout`) · Namespace · Inline Functions · Default Arguments

---


## History

![History of C++](images/01-history-of-cpp.svg)

### 1. C language

- Year: **1972**
- Developed at **AT&T** (Bell Labs) by **Dennis Ritchie**.
- It was made to **develop the UNIX OS**. *(C came first, and then UNIX was developed in C.)*
- C became **popular** because it is **efficient** and **powerful** — it was the **"King"** of languages.

### 2. Bjarne Stroustrup (AT&T) → Founder of C++

- **SIMULA 1** and **SIMULA 67** → the **1st object oriented programming languages (PL)**.
- **Small / medium projects** → C is good.
- **Large projects** → need **OO (object oriented) concepts** → an **OO PL**.
  - With C in large projects:
    - a) Maintenance ✗
    - b) Reusability ✗
  - *For small/medium projects C is good, but for large projects we need OOPs, because C has no reusability (like inheritance etc.) and C projects are not easy to maintain.*

| Language | Good | Bad |
|---|---|---|
| SIMULA 1, SIMULA 67 | OO concept | Not efficient, not popular, not powerful |
| C | Efficient, powerful | No OOPs concept |

**C + OO features (added) ⇒ C++**

> **C & OOPs concept** together was first known as **"C with Classes"**.

### C with Classes → C++

- **C with Classes** = C containing **object oriented features**.
- **1983: renamed to C++**
  - `++` → the **increment / modify operator** of C.
  - So **C++ = "C with modification"** (C incremented).
- Later versions / standards: **1998, 2003, 2011, 2014, 2017, 2020 …** *(no need to remember these).*

---

## C++

1. C++ is an **Object Oriented PL**.
2. C++ is a **superset of C language** (everything in C is also in C++).

![C++ is a superset of C](images/02-cpp-superset-of-c.svg)

### Applications of C++

- a) Console based apps
- b) GUI apps
- c) Web apps
- d) System applications: OS
- e) Mobile applications
- …and all of these with **object oriented concepts**.

> We are going to learn **console apps only**.
> In **system applications** we have **time considerations** (speed matters), so **C++ is widely used** there.

### Types of software (S/W)

- a) **Procedure oriented**
- b) **Object oriented**

> **OOPs is a concept**, not a language. Languages that use it: C++, Java, Python, … (C does not).

| Language | Type |
|---|---|
| C | Procedure oriented |
| C++ | Object oriented |
| C++ (as it is a superset of C) | **Also** procedure oriented |

> **So C++ is both Object Oriented + Procedure Oriented.**

---

## Class & Object (just some explanation of class)

**Teacher** : a **group** (this is the **class**)

1. Pankaj Sharma is an **example** of Teacher.
2. Rahul Joshi is an example of Teacher.
3. Ankit Doyla is an example / **instance** of Teacher.

→ Each teacher is an **object**; "Teacher" is the **class**.

**Student** (class) → objects: 1) Nilesh 2) Saibal 3) Aditya

### Class = plan / design / blueprint

A company designs a pen tablet, **Wacom xyz** — the design says the width, height, tech, etc. That design is the **plan / design / blueprint** = **class**.
Based on this design many tablets PT1, PT2, PT3 … PTn are made — each one is an **object**.

![Class as blueprint, objects built from it](images/03-class-blueprint-objects.svg)

### What goes inside a class

A class has **attributes** (data) and **actions** (methods / functions). We only keep the ones **we are interested in**.

![Teacher class — attributes and methods](images/04-teacher-class.svg)

| Attributes (we are interested in) ✓ | Not needed ✗ |
|---|---|
| Name, Age, Qualification, Experience, Marital Status, … | Pet's name, GF, Mama ji, Fufa ji, … |

| Methods / functions | Needed? |
|---|---|
| `playing()` | ✗ |
| `crying()` | ✗ |
| `eating()` | ✗ |
| `teaching()` | ✓ |

---

## Why do we need C++?

- In **C** we focus on **functions** — e.g. if developing a project, we give a team some **functions to complete**.
- But now we have **interrelated code**, and also we need:
  - some **security of code** → *(access modifier concept)*
  - **reusability of code** → *(inheritance concept)*
  - **maintainability**, and
  - the code should **not look complex**.
- So in such a case, **we need C++!!**

---

## Benefits of OOPs *(just in case someone asks)*

A programming paradigm known as **object-oriented programming (OOP)** employs objects and classes to structure and arrange code. Numerous advantages of OOPs help with code modularity, reuse, and maintainability. Some of the main advantages of OOPs are as follows:

1. **Modularity:** OOPs promote modularity by breaking complicated systems into smaller, independent modules or classes. It is simpler to manage and comprehend the codebase because each class represents a particular object or concept. This modularity encourages code organization and makes maintenance and debugging easier.
2. **Reusability:** OOPs encourage code reuse through the use of the inheritance notion. It is possible to define a base class (***superclass***) with shared characteristics and behaviors from which derivative classes (***subclasses***) can inherit. By doing so, you can reuse code and prevent duplicative implementation.
3. **Encapsulation:** The idea of combining data (***attributes***) and methods (***functions***) that manipulate the data into a single entity called an object is known as ***encapsulation***. Data access is restricted via techniques that can impose restrictions and guidelines. It reduces the possibility of unintentional alterations and helps maintain data integrity.
4. **Abstraction:** Abstraction enables you to reveal a streamlined interface while concealing the intricate implementation details of an object. It makes it easier to utilize objects and enables developers to concentrate on what an object does rather than how it accomplishes that task. Abstraction also supports code maintainability by enabling you to alter the underlying implementation without having an impact on any external code that utilizes the object.
5. **Polymorphism:** The ability to consider objects of many classes as members of a single superclass is known as ***polymorphism***. The suitable method can be determined at runtime based on the actual object type due to the availability of dynamic binding and late binding. Code becomes more flexible and extensible thanks to polymorphism.
6. **Better Code Organization:** OOPs promote a clearer and more structured code structure. It is simpler to relate software components to their real-world equivalents when classes and objects represent real-world entities. It improves the readability and maintainability of the code.
7. **Maintenance:** With OOPs, updating or changing a system is frequently simpler and less error-prone. It is possible to localize changes to particular classes or objects, which lowers the possibility of unexpected side effects in other sections of the code.
8. **Collaborative Development:** It encourages collaborative development because OOP allows team members to work independently on various classes or objects. These parts may eventually be included in the entire system.
9. **Code reuse:** OOPs promote the development of ***frameworks*** and ***libraries*** that may be applied to many projects. By utilizing existing code, it can cut down on development time and effort.
10. **Scalability:** OOP ideas like polymorphism and inheritance can help a system scale more easily by allowing for the addition of new classes or modifications to existing ones without affecting the system's whole codebase.
11. **Real-World Modeling:** OOPs enable you to model real-world things and their connections more properly. It is simpler to comprehend and develop software systems because of this connection with real-world notions.

---

## C (verbs) vs C++ (nouns + verbs)

![C vs C++ — verbs vs nouns](images/05-c-vs-cpp-verbs-nouns.svg)

**C language** — just functions floating around:

```c
playing() { ... }
sleeping() { ... }
running()
walking()
eating()
```

- C only tells **what is done??** It does **not** tell **who is doing it??**
- C has methods, which only tell about **verbs**.

**C++** — an object (noun) performs the action (verb):

```cpp
Pankaj.teaching();
Ram.running();
Shyam.playing();
```

> For **nouns** — i.e. for the question **"who is performing the action?"** — we **need classes**, and that we get in **C++**.

---

## Output

| | Name | What it is |
|---|---|---|
| C | `printf()` | predefined **function** (procedure oriented) |
| C++ | `cout` | predefined **object** |

- `<<` : operator → **insertion operator**

```cpp
printf("welcome");   // C
cout << "welcome";   // C++  (same thing)
```

## Input

| | Name | What it is |
|---|---|---|
| C | `scanf` | predefined **function** |
| C++ | `cin` | predefined **object** |

- `>>` : **extraction operator**

```cpp
scanf("%d", &n);          ⇒   cin >> n;
scanf("%d %d", &a, &b);   ⇒   cin >> a >> b;
```

![cin / cout data flow](images/06-cin-cout-flow.svg)

- `cout <<` : data goes **Program → Monitor**.
- `cin >>` : data goes **Keyboard (KB) → Program**.

> In C++, a **class has methods, variables & operators** (we will see operators in *operator overloading*):
> - `obj.var;` → variable
> - `obj.f();` → method
> - `obj operator operand` → operator (e.g. `cout << "hi"` — `cout` is the object, `<<` the operator)

---

## Example C++ program

```cpp
#include <iostream>
#include <string>
using namespace std;

class MyClass {       // The class
  public:             // Access specifier
    int myNum;        // Attribute (int variable)
    string myString;  // Attribute (string variable)
};

int main() {
  MyClass myObj;  // Create an object of MyClass

  // Access attributes and set values
  myObj.myNum = 15;
  myObj.myString = "Some text";

  // Print values
  cout << myObj.myNum << "\n";
  cout << myObj.myString;
  return 0;
}
```

**Output:**

```
15
Some text
```

---

# Namespace, Inline function, Default Arguments

## Namespace

Different programs (P1, P2, P3) can have **the same names** (`a`, `b`, `f1()`, `f2()` …). If we combine them there is a **name clash**. A **namespace** puts names into a **named space**, so we can say exactly which one we mean.

![Namespace](images/07-namespace.svg)

- `n1::f1()` ✓ → `f1()` from namespace `n1`
- `n2::b` ✓ → `b` from namespace `n2`
- **`::` → Scope resolution operator**

### Example — two namespaces with the same function

```cpp
#include <iostream>
using namespace std;
// first name space
namespace first_space
{
  void func()
  {
     cout << "Inside first_space" << endl;
  }
}
// second name space
namespace second_space
{
  void func()
  {
     cout << "Inside second_space" << endl;
  }
}

int main ()
{
      // Calls function from first name space.
      first_space :: func();
    // Calls function from second name space.
      second_space :: func();
      return 0;
}
```

**Output:**

```
Inside first_space
Inside second_space
```

### The `using` directive

- You can also avoid prepending of namespaces with the `using namespace` directive. This directive tells the compiler that the subsequent code is making use of names in the specified namespace.
- The namespace is thus implied for the following code:

```cpp
#include <iostream>
using namespace std;
// first name space
namespace first_space
{
  void func()
  {
     cout << "Inside first_space" << endl;
  }
}

// second name space
namespace second_space
{
  void func()
  {
     cout << "Inside second_space" << endl;
  }
}
using namespace first_space;
int main ()
{
   // This calls function from first name space.
   func();
   return 0;
}
```

*(Output: `Inside first_space`)*

### Nested namespace

Let's see a nested namespace:

```cpp
#include <iostream>
using namespace std;

// first name space
namespace first_space
{
  void func()
  {
     cout << "Inside first_space" << endl;
  }
  // second name space
  namespace second_space
  {
     void func()
     {
        cout << "Inside second_space" << endl;
     }
  }
}
using namespace first_space::second_space;
int main ()
{
     // This calls function from second name space.
      func();

      return 0;
}
```

**Output:**

```
Inside second_space
```

> **`std` is a predefined namespace; `cin` & `cout` are objects in that namespace.**
> That's why we write `using namespace std;` (otherwise we'd need `std::cout`, `std::cin`).

---

## Functions

| Advantages | Disadvantages |
|---|---|
| 1. Reusability of code | **Time overhead** |
| 2. Easy to read, modify | |
| 3. Memory: **saves memory** | |

![Function call overhead](images/08-function-call-overhead.svg)

```cpp
f() {
  int a, b;
  ...          // state preserve
  B();   ───────────►  B() {
  ...                    ...
}         ◄───────────   }
```

> When `f()` calls `B()`: `f()` must **preserve its state** (save local variables & the address of the next instruction), then jump to `B()`, and then `B()` comes into memory!! So there is a **time overhead**.

**Memory is saved but execution time increases** → solution? ✗ (not with normal functions)

1. A single **statement** → takes a **less amount of memory** (and time). If you put it in a function `f(){ statement }`, the call costs more than the statement itself.
2. `statement 1 … statement 100` → putting a big group in `g(){ … }` makes sense.

> A statement takes very little time, and if you put it in a function then the **time overhead becomes large** (compared to the work)!!
> But a group of statements we put inside a function for **reusability**, so we don't need to repeat the same statements — and if those statements already take very little time, we get to the **Inline function**.

---

## Inline function

Keyword: **`inline`**

![Inline function](images/09-inline-function.svg)

```cpp
main() {
  ...
  f();  ◄─┐
  ...     │
  f();  ◄─┼──  void f() {
  ...     │      cout << "welcome";
  f();  ◄─┘    }
  ...
}
```

> **Inline = provides reusability & no time overhead.**

### Inline (Expand within a line)

```cpp
#include<iostream>
using namespace std;
inline int square(int);
void main() {          // (as written in class; standard C++ uses int main)
    int n, ans;
    cout << "Enter a no";
    cin >> n;
    ans = square(n);
    cout << "The square is" << ans;
}
int square(int a) {
    return a * a;
}
```

- `inline` → it is a **guideline to the compiler**: if this function is inline, then just **put the body of the function wherever the function call is**!! Do **not call** it!!
- The **compiler has to make the decision** whether the function can be inline or not!!

```
Programmer ──► source code     (writes a function → gets function advantages)
Compiler   ──► object code     (inlines it → function advantages ✓, disadvantage (time overhead) ✗)
```

> **`inline` is a keyword — a *request* to the compiler, not a *command*.**

### The compiler may not perform inlining in such circumstances as:

1. If a function contains a loop. (*for, while and do-while*)
2. If a function contains static variables.
3. If a function is recursive.
4. If a function return type is other than void, and the return statement doesn't exist in a function body.
5. If a function contains a switch or goto statement.

> - If the function is **recursive**, then an **activation record** will be created (for every call), so we **can't make the function inline**.
> - If there is a **loop**, then also **no inline function**.

### Inline functions Advantages

1. Function call overhead doesn't occur.
2. It also saves the overhead of push/pop variables on the stack when a function is called.
3. It also saves the overhead of a return call from a function.
4. When you inline a function, you may enable the compiler to perform context-specific optimization on the body of the function. Such optimizations are not possible for normal function calls. Other optimizations can be obtained by considering the flows of the calling context and the called context.
5. An inline function may be useful (if it is small) for embedded systems because inline can yield less code than the function called preamble and return.

### Example

```cpp
#include <iostream>
using namespace std;
inline int cube(int s) { return s * s * s; }
int main()
{
    cout << "The cube of 3 is: " << cube(3) << "\n";
    return 0;
}
```

**Output:**

```
The cube of 3 is: 27
```

### Summary

1. `inline` is a **keyword used for optimization purpose**.
2. `inline` is a **request to the compiler**. ✓

---

## Default Arguments

### The problem

```cpp
#include<iostream>
int Add(int, int);          // receives exactly 2 args
using namespace std;
void main() {
    int x = 10, y = 20;
    cout << Add(x, y);
    cout << Add(10, 20, 30);   // Error
}
int Add(int a, int b)
{
    return a + b;
}
```

> `Add(10, 20, 30)` → **too many arguments** for `add(int, int)`.
> Now if you declare it for 3 arguments, then the error comes for **too few arguments** (when called with 2).
> So it leads to the concept of **Default Arguments**.

### The fix

```cpp
int add(int, int, int = 0);
//      └─2 args must be there─┘   int = 0 → optional
```

- `int = 0` is **optional** — if we don't provide it → the **default value is taken**.

```cpp
add(10, 20);       // ✓  ⇒ 3rd arg → 0
add(10, 20, 30);   // ✓
add(10);           // ✗  Error
```

So:

```cpp
int add(int, int = 0, int = 0);
//      ↑    └── default args ──┘
//   at least 1 arg

add(10);           // ✓
add(10, 20);       // ✓
add(10, 20, 30);   // ✓   → All will work
```

### ** Default arguments ⇒ right aligned

![Default arguments are right aligned](images/10-default-args-right-aligned.svg)

```cpp
int add(int = 0, int, int);       // ✗
int add(int, int = 0, int);       // ✗
int add(int, int, int = 0);       // ✓
int add(int, int = 0, int = 0);   // ✓
```

> **Always provide defaults from right to left.** (Right se left hamesha default provide karna.)
>
> If you put them left to right, e.g. `int f(int = 0, int, int)`, and now we call `f(10, 20)` — is this the **1st argument or the 2nd??** How will the compiler know!! So default arguments are **always right aligned!!**

### * Default arguments can be provided either in the **declaration** or in the **definition**, but **not in both**

```cpp
int add(int, int, int = 0);   // in declaration
```

#### Trap: default only in the definition, but definition comes after the call

```cpp
#include <iostream>
int f(int, int, int);
using namespace std;
int main() {
    cout << f(10, 20) << "\n";   // Error: too few arguments
    return 0;
}
int f(int a, int b, int c = 0) {
    return a + b + c;
}
```

> **Error: too few arguments**, as the compiler compiles **top to bottom** — it first sees `f(int, int, int)` and then you call `f(10, 20)`, so it thinks there are 3 parameters.
> If you put the **function definition before the function call**, then it will definitely work.

---

### Rules for Using Default Arguments

There are some important rules and best practices to keep in mind when using default arguments in C++:

#### 1. Default Values Must Be Specified in Function Declarations

The default values for parameters must be specified in the function declaration (or prototype). If a function is declared and defined separately, the default values must be in the declaration, not in definition.

```cpp
// Declaration with default argument
void func(int x = 10);

// Definition without default argument
void func(int x) {
    cout << "Value: " << x << endl;
}
```

#### 2. Default Arguments Cannot Be Modified

Once default arguments are defined, they cannot be modified in the function definition. If you try to change the default value in the definition, it will result in a compilation error.

```cpp
// Declaration
void f(int a = 10);

// This definintion will throw and error
void f(int a = 222) {
     // statements
}
```

#### 3. Default Arguments Must Be Provided from Right to Left

In a function with multiple parameters, default values must be provided from the rightmost parameter to the left. If a parameter has a default argument, all parameters to its right must also have default values.

```cpp
// Valid
void func(int x, int y = 20);

// Invalid, as `y` does not have a default value
void func(int x = 10, int y);
```

#### 4. Ambiguity in Function Overloading

If a function containing default arguments is overloaded, then we need to make sure it is not ambiguous to the compiler, otherwise it will throw an error. For example,

```cpp
// Valid
void f(int a = 10, int b = 20);

// Will throw error as the signature is same
void f(int a = 22, int b = 2);

// Will also throw error
void f(int a);

// Will also throw an error
void f(int a, b)
```

### Advantages of Default Arguments

- Default arguments are useful when we want to increase the capabilities of an existing function as we can do it just by adding another default argument to the function.
- It helps in reducing the size of a program.
- It provides a simple and effective programming approach.
- Default arguments improve the consistency of a program.

### Disadvantages of Default Arguments

- If the default values are not well-documented or understood, it can lead to confusion about what arguments are being used.
- Overloading functions with default arguments can sometimes lead to ambiguities.
- It increases the execution time as the compiler needs to replace the omitted arguments by their default values in the function call.
