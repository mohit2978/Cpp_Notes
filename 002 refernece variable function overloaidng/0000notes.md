# Reference Variables & Function Overloading

> Topics: Call by value / address / reference · Reference variables · `const` & rvalue references · Function overloading · Overload resolution

---

# Reference Variables

In C we have **formal** & **actual** parameters of a function.

## Call by value (C)

```c
#include<stdio.h>
int Add(int, int);
void main() {
    int a = 10, b = 20, ans;
    ans = Add(a, b);          // a, b → actual args (10, 20)
    printf("%d", ans);
}
int Add(int x, int y)         // x, y → formal args (simple variable / value type)
{
    return x + y;
}
```

> The **copy of the actual args** is what the function works with.

![Call by value — dry run](images/01-call-by-value-dryrun.svg)

## Call by address (C)

```c
int Add(int *, int *);
void main() {
    int sum, a = 10, b = 20;   // a @100, b @200
    sum = Add(&a, &b);         // passes 100, 200
    printf("%d", sum);
}
int Add(int *x, int *y)        // x, y → pointer variables (x = 100, y = 200)
{
    return *x + *y;
}
```

![Call by address — dry run](images/02-call-by-address-dryrun.svg)

> This is **call by address**, not call by reference.
> In C we used to call it "call by reference" when we studied C!! In C++, **reference is something else!!**

## Kinds of variables

![Kinds of variables in C vs C++](images/08-variable-kinds.svg)

| C language | C++ (superset of C) |
|---|---|
| ① Simple variable | ① Simple variable |
| ② Pointer variable | ② Pointer variable |
| | ③ **Reference variable** |

> C++ has **another type of variable**: the reference variable.

## Reference Variable

```cpp
int x;
int *p;    // p is a pointer variable
int &y     // y is a reference variable   (not complete — see below)
```

> **Reference variable is a very important concept!!**

```cpp
int x = 20;     // box at address 2000, label x
int &y = x;     // ✓  y is a reference variable (alias)
```

- `y` is a **reference variable (alias)** ⇒ **y is another label (name) of x**.
- One box (`20` @ `2000`) with two labels `x` and `y`.
- Like **Aditya** and **Alok** being the **same person with 2 names** (a nickname).

![Reference variable — dry run](images/03-reference-variable-dryrun.svg)

### Must be initialized

```cpp
int &y;    // ✗ Error
```

- A reference variable **must be initialized** (with some existing variable).
- *A second name (nickname) can only be given when the first name already exists. You can't say "here's a nickname!! I'll tell you whose it is later!!" — so a reference variable needs to be initialized.*

### No extra memory

```cpp
int x = 10;
int &y = x;    // physical storage for y? ✗
```

- `y` does **not** get an extra physical location!! `x` and `y` are **fully the same** (`x, y ⇒ same`).
- **Any change in y will change x & vice versa!!**
- *Once you give a nickname, it's for life — y and x are the same for the whole lifetime.*

### Rules (summary)

1. Can not change (re-bind to another variable).
2. It must be initialized with some existing var/object.
3. Can not be NULL.

---

## Call by value vs Call by address vs Call by reference

In C, we called "call by address" **call by reference** — but for C++, **call by reference** is this:

```cpp
// Call by value              // Call by address              // Call by reference
int f(int, int);              int f(int*, int*);              int f(int&, int&);   // declaration of a reference-based fn
void main() {                 void main() {                   void main() {
    int a = 10, b = 20;           ...                             int a = 10, b = 20;
    f(a, b);                      f(&a, &b);                      f(a, b);
}                             }                               }
int f(int x, int y) {         int f(int *x, int *y) {         int f(int &x, int &y) {   // int &x = a; int &y = b;
    return x + y;                 ...                             ...
}                             }                               }
```

| | Call by value | Call by address | Call by reference |
|---|---|---|---|
| Call looks like | `f(a, b)` | `f(&a, &b)` | `f(a, b)` |
| Parameter | `int x` (copy) | `int *x = &a` | `int &x = a` |
| Can change actual variable? | ✗ can't change | ✓ can change | ✓ can change |

- The **call is the same** in call by value and call by reference: `f(a, b)`.
- A reference is **much like a constant pointer**.

### Same program, three ways — how the variables change

`change()` adds 5 to the first variable and doubles the second. Watch what happens to `a` and `b` in `main`:

**Call by value** → only the copies change, output `10 20`

![Call by value — how variables change](images/11-call-by-value-compare.svg)

**Call by address** → pointers reach back into `main`, output `15 40` (2 extra pointer boxes)

![Call by address — how variables change](images/12-call-by-address-compare.svg)

**Call by reference** → `x`, `y` are just other names for `a`, `b`, output `15 40` (no extra memory)

![Call by reference — how variables change](images/13-call-by-reference-compare.svg)

> **Call by reference does the same thing as call by address, but reference does more efficient memory management, as no new memory is allocated to the reference.** ★★

### More rules, with examples

```cpp
int a = 1, b = 2;
int &c = a, d = b;     // a, b, d → int;  c → reference variable
                       // (the `int` applies to all; only c has &)
```

```cpp
① int i = 10, j = 20;     // ✓
② int &x = 20;            // Error
③ int &y = (i + j);       // Error
④ double d = 9.8;
   int &z = d;            // ✗  type should be the same
```

- ② and ③ → in both cases: *cannot bind non-const lvalue reference of type `int&` to an rvalue of type `int`*.
- ④ → the **initializer must be an object of the same type**.

### Reference variable rules ★★

1. It must be initialized with an **already existing var/object**.
2. The **initializer must be an object/var of the same type**.
3. It **can not be changed** (no divorce, no break-up 😄).
4. It **can not be NULL**.

```cpp
int x = 10;
int &y = x;
int z = 20;
int &y = z;    // ✗ will give error, so don't do re-assignment
```

> In **Java**, everything (objects) is call by reference only.

---

## Applications ★★ *(just give it a read)*

### 1. Modify the passed parameters in a function

If a function receives a reference to a variable, it can modify the value of the variable. For example, the following program variables are swapped using references.

```cpp
#include <iostream>
using namespace std;

void swap(int& first, int& second)
{
    int temp = first;
    first = second;
    second = temp;
}

int main()
{
    int a = 2, b = 3;
    swap(a, b);
    cout << a << " " << b;
    return 0;
}
```

**Output:** `3 2`

> This can be achieved by **call by address** too!!

![swap by reference — dry run](images/04-swap-by-reference-dryrun.svg)

> **Pointers vs references:** Pointers are more **powerful** than references, as a pointer can be modified, can do `++` etc., but a reference is more **memory efficient**.
> A reference is like a **knife (chaku)** & a pointer is like a **sword** — where a knife does the job, why use a sword!! 😄

### 2. Avoiding a copy of large structures

Imagine a function that has to receive a large object. If we pass it without reference, a new copy of it is created which causes wastage of CPU time and memory. We can use references to avoid this.

```cpp
struct Student {
    string name;
    string address;
    int rollNo;
}

// If we remove & in below function, a new
// copy of the student object is created.
// We use const to avoid accidental updates
// in the function as the purpose of the function
// is to print s only.
void print(const Student &s)
{
    cout << s.name << " " << s.address << " " << s.rollNo
         << '\n';
}
```

```cpp
double d = 2.14;
int &x = (int) d;    // It's wrong — never do it!!
```

### 4. For Each Loop to avoid the copy of objects

We can use references in each loop to avoid a copy of individual objects when objects are large.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    vector<string> vect{ "geeksforgeeks practice",
                         "geeksforgeeks write",
                         "geeksforgeeks ide" };

    // We avoid copy of the whole string
    // object by using reference.
    for (const auto& x : vect) {
        cout << x << '\n';
    }

    return 0;
}
```

### Pass-by-reference — be careful ★★

Passing parameters by reference can be more efficient than pass-by-value because it avoids the overhead of creating and copying the data. However, it is important to be careful when using pass-by-reference, as it can lead to unintended side effects if the function modifies the original data.

When you pass a parameter by reference to a function, you are essentially giving the function a direct reference to the original data. This means that the function can modify the original data directly, rather than working with a copy of the data.

While passing parameters by reference can be more efficient, it can also lead to unintended side effects if the function modifies the original data.

To avoid unintended side effects when using pass-by-reference, it is important to carefully consider whether the function needs to modify the original data or if it can work with a copy of the data. In general, pass-by-reference should only be used if the function needs to modify the original data, as it can lead to unintended consequences if the function modifies the data in unexpected ways.

> ★★ As a reference variable **can't be changed to some other value** (re-bound), it **can't be used in trees, graphs, linked list** concepts!! 😄 (use pointers there)

---

## `const` references and rvalue references ★★

In C++, you can use the **const** keyword to declare a reference that cannot be modified, and you can use the **&&** operator to declare an rvalue reference, which is a reference to a temporary object that will be destroyed after the reference goes out of scope.

Here is an example of how to use const references in C++:

```cpp
#include <iostream>
using namespace std;

// function that takes a const reference to an integer as input
void printNumber(const int &x) {
  cout << x << endl;
}

int main() {
  int a = 3;
  printNumber(a);
  return 0;
}
```

**Output:** `3`

In this example, the function **printNumber()** takes a **const** reference to an integer as input. This means that the value of the integer cannot be modified through the reference. The function is called from the **main()** function with the variable **a**, and the value of **a** is printed to the screen.

Here is an example of how to use rvalue references:

```cpp
#include <iostream>
using namespace std;

// function that takes an rvalue reference to an integer as input
void printNumber(int &&x) {
  cout << x << endl;
}

int main() {
  printNumber(3);     // passing a value to a reference in a fn
  return 0;
}
```

**Output:** `3`

In this example, the function **printNumber()** takes an rvalue reference to an integer as input. This means that the function receives a reference to a temporary object that will be destroyed after the reference goes out of scope. The function is called from the **main()** function with the value **3**, and the value is printed to the screen.

**const** references and rvalue references can be useful in certain situations, such as when …

```cpp
#include <iostream>
using namespace std;

// function that takes a const reference to an integer as input
void increment(const int &x) {
  x++; // error: x is a const reference and cannot be modified
}

int main() {
  int a = 3;
  increment(a);
  return 0;
}
```

> With `const`, we **cannot change x (or a) now**.

---

## Q. `cin >> x` — is it call by address or call by reference??

```cpp
int x;       // x → garbage
cin >> x;    // x → 10   (user typed 10)
```

![cin >> x — dry run](images/05-cin-reference-dryrun.svg)

> `cin` **can change the value**, so it's **not call by value**. It's **not even call by address**, as we are **not doing** `&x`.
> **So it is call by reference.**

---

# Function Overloading

Need a function for the max of **2 numbers**, and another function for the max of **3 numbers**:

```cpp
int FindMax(int a, int b) {                // ✓
    return a > b ? a : b;
}
int FindMax(int a, int b, int c)           // ✓
{
    int max = a;
    if (b > max)
        max = b;
    if (c > max)
        max = c;
    return max;
}

int main() {
    int x = 10, y = 20, z = 30;
    cout << FindMax(x, y) << " ";       // → 2-arg version
    cout << FindMax(x, y, z) << " ";    // → 3-arg version
    return 0;
}
```

![Function overloading](images/09-function-overloading.svg)

**C lang ⇒ all functions must be unique.**

```c
int f() { }
void f(int a) { }    // Error in C
```

**But in C++ we have a different case!!**

## Function signature

```
return_type  f_name(argument_list)
             └──── signature ────┘
```

**Function signature must be unique** in C++.

```cpp
① void f(int x) { ... }
② int  f(int a) { ... }    // ✗ same signature
```

> Same → the function signature is not unique! **Function overloading does not happen on the basis of return type** — keep that in mind too!!

### Either the number of args is different, OR the type of args is different ★★

A function with the same name:
1. No. of arguments must be different, **OR**
2. Type of arguments must be different.

## Example 1 — different type of parameters (same no. of arguments)

```cpp
#include <iostream>
using namespace std;
int Add(int a, int b) { return a + b; }                 // ✓
double Add(double x, double y) { return x + y; }        // ✓

int main() {
    int p = 10, q = 20;
    double r = 3.2, s = 4.6;
    cout << "on integers" << " " << Add(p, q) << " ";   // → int version
    cout << "on double"   << " " << Add(r, s) << " ";   // → double version
    return 0;
}
```

## Example 2 — no. of args different

```cpp
#include <iostream>
using namespace std;
int Area(int l, int b) { return l * b; }
int Area(int s) { return s * s; }
int main() {
    cout << "Area of rect " << Area(10, 20) << endl;   // → Area(int, int)
    cout << "Area of sq. "  << Area(10) << endl;       // → Area(int)
}
```

## Rules ★★

1. Same function name can be used in multiple definitions. ✓
2. Functions with the same name must differ in argument list. ✓
3. We can not overload functions with the same signature but different return value.
   ```cpp
   int    Add(int, int);
   double Add(int, int);    // ✗
   ```
4. Function selection (**overload resolution**) is performed by the **compiler at compile time**.
5. Function selection is based on the **type of arguments** and **no. of arguments**.

> Just keep these points in mind!!
> **The function signature should be UNIQUE!!** Return type doesn't change anything!!

---

## How the compiler checks (overload resolution)

Let's see how the compiler checks!!

```cpp
1. int f();                          // ✓ (name f)
2. int f(int);                       // ✓
3. int g(int);
4. int g(double);
5. int g(char, int);
6. void h(int, char);
7. int h(int, char*);
8. int f(char, char*);               // ✓
9. void f(double, double = 6.2);     // ✓

int main() {
    f(13.2);     // 1 arg, double
}
```

1. **Candidate functions** (by **name**): 1, 2, 8, 9
2. **Viable functions** (by **no. of args**; the call has 1 arg): 2, 9 — function 9 can take 1 or 2 arguments here. These **can be possible calls**.
3. **Best**:
   - (i) Exact match
   - (ii) Type promotion
   - (iii) Type conversion

→ On the basis of **exact match**, **9** `void f(double, double = 6.2)` is called.

![Overload resolution — dry run](images/06-overload-resolution-dryrun.svg)

### What if these were the functions??

```cpp
① int f(double);
② void f(double, double = 7.8);
```

> Now **both are double**, so by exact match **both are correct!!** So **no resolution can be made here** → error (ambiguous).

![Ambiguous overload](images/10-overload-ambiguity.svg)

## Exact match → type promotion → type conversion

**Ex 1 — ① Exact match**

```cpp
void fun(int);      // ← called
int fun(float);
int main() {
    int x = 5;
    fun(x);
}
```

**Ex 2 — ① Exact match ✗ ⇒ ② Type promotion**

```cpp
void fun(int);      // ← called (char → int, type promotion)
int fun(float);
int main() {
    char a = 'A';
    fun(a);
}
```

Type promotions:
- `char` to `int`
- `float` to `double`
- `bool` to `int`

**Ex 3 — ① Exact match ✗, ② Type promotion ✗ ⇒ ③ Type conversion**

```cpp
void fun(struct student);
int fun(float);     // ← called, because of type conversion
int main() {
    char a = 'A';
    fun(a);
}
```

Actual `char` can be converted → `int`, `float`, `double`.

**Ex 4 — Error**

```cpp
void fun(float);    // ✓ possible by conversion
int fun(double);    // ✓ possible by conversion
int main() {
    char a = 'A';
    fun(a);         // Error
}
```

✗ Exact match → ✗ Type promotion → Type conversion: `char` → `int` / `float` / `double` — **both** `float` and `double` work, so it is **ambiguous → Error**.

![Exact match → promotion → conversion — dry run](images/07-resolution-ladder-dryrun.svg)
