# Operator Overloading (continued)

> Topics: `operator` keyword · Binary operators (`+`, `*`, `!=`) · Chaining `c1 + c2 + c3` · Rules (precedence, associativity, arity) · Unary `++` · Return by value vs return by reference · Prefix vs postfix `++`

---

## The idea

We can already write `c1.add(c2)` — where `c1` & `c2` are objects of a **user-defined class**, i.e. `complex`.
We know an **operator and a function work in almost the same way**. In C++, **every operator has a function defined** which tells how that operator will behave.

We want the `+` operator to work on our user-defined class `complex`!! **That is called operator overloading!!**

> In short: `c1 + c2` is just a nicer way of writing a function call. We write that function once, and then `+` "knows" how to add two `complex` objects.

## Why `+` alone can't be a function name

```cpp
complex +(complex P)     // ✗ Error!!
{
}
```

- **Error!!** — a function's name can't be `+`, can it??
- An **operator ⇒ function**, but we have to tell C++ that `+` is an operator → the **existing operator** gets a new meaning for a **class (user-defined data type)**.
- So C++ gave the operator a function by **attaching the keyword `operator`** to it!!

```cpp
complex operator+(complex P) {      // operator → keyword     ✓ This will work
    complex temp;
    temp.real = real + P.real;
    temp.imag = imag + P.imag;
    return temp;
}
```

```cpp
c3 = c1 + c2;        // ✓
```

- `c1.add(c2)` ⟷ `c1 + c2` — here `c1` is the **caller object** and `c2` is the **argument**.
- **Can we call it by `c1.operator+(c2)`??** → **Yes, it works.**

![How the compiler reads an overloaded operator](images/06-operator-as-function.svg)

---

## Ex 1 — `+` for complex numbers

```cpp
#include <iostream>
using namespace std;

class Complex {
    private:
        int real;
        int imag;

    public:
        // Constructor to initialize the complex number
        Complex(int r = 0, int i = 0) : real(r), imag(i) {}

        // Operator overloading to add two complex numbers
        Complex operator + (const Complex& obj) {
            Complex temp;
            temp.real = this->real + obj.real;
            temp.imag = this->imag + obj.imag;
            return temp;
        }

        // Function to display the complex number
        void display() const {
            cout << real << " + " << imag << "i" << endl;
        }
};
int main() {
    Complex c1(3, 4), c2(1, 2);

    // Displaying original complex numbers
    cout << "Complex Number 1: ";
    c1.display();
    cout << "Complex Number 2: ";
    c2.display();
    // Adding the two complex numbers using overloaded operator +
    Complex c3 = c1 + c2;
    // Displaying the result
    cout << "Sum of Complex Numbers: ";
    c3.display();

    return 0;
}
```

**Output:**

```
Complex Number 1: 3 + 4i
Complex Number 2: 1 + 2i
Sum of Complex Numbers: 4 + 6i
```

> We know it works?!

![c1 + c2 → c1.operator+(c2) — dry run](images/01-operator-plus-dryrun.svg)

## Ex 2 — calling the operator function directly

Same class, only `main` changes:

```cpp
int main() {
    Complex c1(3, 4), c2(1, 2);

    // Displaying original complex numbers
    cout << "Complex Number 1: ";
    c1.display();
    cout << "Complex Number 2: ";
    c2.display();
    // Adding the two complex numbers using overloaded operator +
    Complex c3 = c1.operator+(c2);      // ← only change
    // Displaying the result
    cout << "Sum of Complex Numbers: ";
    c3.display();

    return 0;
}
```

> **Same output — this is also working.** Every operator has a corresponding function, so we can call that function directly!! So this `+` is a **member operator** of the `Complex` class!!

## Binary operator → only 1 argument. Why?

```cpp
c1.operator+(c2)     // + is binary, but only 1 arg is passed
```

**Why??** → The **left operand calls `operator+`** & the **right operand is the parameter**.

A class can have:
- member variable
- member function
- **member operator** → an operator overloaded for that class

There are **2 ways** to call it:
1. `c1.operator+(c2)` → `c1` is the caller ✓
2. Without that: `c1 + c2` → `c1` = caller, `c2` = arg ✓

## Chaining: `c1 + c2 + c3`

```cpp
(c1 + c2) + c3;      // ✓
3 + 4 + 5;           // int + int → int ✓
```

`c1 + c2` returns a **complex type** & that complex type is added to `c3` → complex type.

> If the return type of the `operator+` function was `void` or something else, then this `c1 + c2 + c3` will **not work!!** So that operator works on multiple operands, we must make sure the **return type is the same as that of the class**.

## Ex 3 — three operands

```cpp
int main() {
    Complex c1(3, 4), c2(1, 2), c3(1, 2);

    // Displaying original complex numbers
    cout << "Complex Number 1: ";
    c1.display();
    cout << "Complex Number 2: ";
    c2.display();
    // Adding the two complex numbers using overloaded operator +
    Complex c4 = c1 + c2 + c3;
    // Displaying the result
    cout << "Sum of Complex Numbers: ";
    c4.display();

    return 0;
}
```

**Output:**

```
Complex Number 1: 3 + 4i
Complex Number 2: 1 + 2i
Sum of Complex Numbers: 5 + 8i
```

**How is this working??** As the `operator+` function's return type is `Complex` only!! So it works!!

```
c1 + c2 + c3  ≡  ( c1.operator+(c2) ).operator+(c3)
                  └──── Complex ────┘
```

So this works too!! If the return type was, suppose, `void`, then `c3` is a complex type, and `void` can't be added to a complex type!!

![c1 + c2 + c3 — dry run](images/02-chaining-plus-dryrun.svg)

## Rules — you can't change an operator's intrinsic properties

While operator overloading you **can't change its intrinsic properties**, like:
- **Can't change precedence**
- **Can't change associativity**
- **Can't change arity** (you can't make a binary operator unary)

```
c1 + c2 + c3  =  (c1 + c2) + c3
```

First `c1 + c2` is done & then `c3`. The operator gets a **new meaning**, but its **internal property is not changed!!**

## More binary operators

Now we want `(5 + 4i) × 4` → `complex × int`:

```cpp
complex operator*(int x) {      // written as "operator x" in class — x = multiply
    complex t;
    t.real = real * x;
    t.imag = imag * x;
    return t;
}
```

> `c1 * 4` → can call this. *(The right operand doesn't have to be the same class — here it is an `int`.)*

`c1 != c2` → **true** if not equal, **false** if equal:

```cpp
bool operator!=(complex t)
{
    if (this->real != t.real)
        return true;
    if (this->imag != t.imag)
        return true;
    return false;
}
```

> *(In class it was written `this.img`; since `this` is a pointer it must be `this->imag`.)*

---

# Unary operator overloading

> Operator **binary ⇒ 1 argument**, so operator **unary ⇒ 0 arguments**.

```cpp
complex c1;
c1.setvalues(2, 3);
++c1;                  // → c1.operator++()  → returns complex only
```

We want `c1 = 10 + 2i` → `++c1` → `11 + 3i`.
We need to **overload the `++` operator**. **Unary operator → 0 argument.**

```cpp
void operator++() {
    real = real + 1;
    imag = imag + 1;
}
```

`c1` (at 1000): real 10, imag 2 → after `++c1`: 11, 3.

### Problem: `c2 = ++c1;`

```cpp
complex c1, c2;
c1.setvalues(2, 3);
complex c2 = ++c1;     // ✗ operator++ returns void — nothing to copy into c2
```

Compare with `int`:

```cpp
int i = 5;
int j = ++i;      // update, then the updated content is given to j
cout << i;        // 6
cout << j;        // 6
```

We want the **whole updated content of `c1`** (3, 4) to be copied into `c2` (3, 4). So return the object:

```cpp
// c2 = ++c1;
complex operator++()
{
    real = real + 1;
    imag = imag + 1;
    return *this;      // return here too  (this = 1000 → *this = c1's content)
}
```

> In C++, `int j = ++(++i)` will **not give any error**. **Cascading of pre-increment is allowed!!** I want cascading to work on `complex` too.

### How return values travel

```cpp
int i = 10;
```

`10` is first stored in the **system buffer** & then a **copy** of that 10 is put into `i`.

```cpp
int fun(int i) {
    ++i;
    return i;     // a copy of i is there in the system buffer & that is returned to main() or the caller fn
}
```

**Now we do `c2 = ++(++c1)` — will it work? Let's see??**

## `++(++c1)` with return by value

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int imag;

public:
    // Constructor to initialize real and imaginary parts
    Complex(int r = 0, int i = 0) : real(r), imag(i) {}

    // Function to display the complex number
    void display() const {
        cout << real << " + " << imag << "i" << endl;
    }

    // Overloading the pre-increment operator
    Complex operator++() {
        // Incrementing both real and imaginary parts
        real++;
        imag++;
        return *this;  // Returning the incremented object
    }

    // Getter functions for real and imag (Optional, for debugging or access)
    int getReal() const { return real; }
    int getImag() const { return imag; }
};

int main() {
    Complex c1(3, 4);  // Creating a Complex number with real=3 and imag=4

    cout << "Before incrementing: ";
    c1.display();

    // Using pre-increment operator
    ++(++c1);  // This calls the overloaded operator++

    cout << "After incrementing: ";
    c1.display();

    return 0;
}
```

**Output:**

```
Before incrementing: 3 + 4i
After incrementing: 4 + 5i
```

> We did **2 pre-increments**, but it **increased only once**, so it's not working. Let's see why.

**Also see:**

```cpp
int main() {
    Complex c1(3, 4);  // Creating a Complex number with real=3 and imag=4

    cout << "Before incrementing: ";
    c1.display();

    // Using pre-increment operator
    Complex c2 = ++(++c1);  // This calls the overloaded operator++

    cout << "After incrementing: ";
    c1.display();
    c2.display();
    return 0;
}
```

**Output:**

```
Before incrementing: 3 + 4i
After incrementing: 4 + 5i
5 + 6i
```

> **`c2` is updated two times, but `c1` only 1 time??**

### Why? — step by step

`c1 → (3, 4)`

1. Inner `++c1` → `c1.operator++()` → `c1` becomes **(4, 5)**.
2. At the `return` statement, a **copy** of the updated `c1` is sent back → `copy c1 = (4, 5)` sits in the **system buffer**. `c1` itself is also (4, 5).
3. `c2 = ++( ++c1 )` — the inner part is now that **value stored in the system buffer**. So the **outer `++` is called by `copy c1`**, not by `c1` → `copy c1` becomes **(5, 6)**; `c1` stays **(4, 5)**.
4. While returning, a **copy of `copy c1`** is created (5, 6) & that copy is assigned to `c2`.

So **`c1` is incremented only once. That's why!!**

> **To avoid the copy, we return by reference!!** Where the copy is the problem, we use a **reference!!**

```cpp
complex& operator++() {       // reference (return by reference)
    ...
    return *this;             // *this → the content (c1 itself), no copy x is made
}
```

![++(++c1): return by value vs by reference — dry run](images/03-preincrement-value-vs-ref-dryrun.svg)

## ✓ The correct one — return by reference

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int imag;

public:
    // Constructor to initialize real and imaginary parts
    Complex(int r = 0, int i = 0) : real(r), imag(i) {}

    // Function to display the complex number
    void display() const {
        cout << real << " + " << imag << "i" << endl;
    }

    // Overloading the pre-increment operator
    Complex& operator++() {
        // Incrementing both real and imaginary parts
        real++;
        imag++;
        return *this;  // Returning the incremented object
    }

    // Getter functions for real and imag (Optional, for debugging or access)
    int getReal() const { return real; }
    int getImag() const { return imag; }
};

int main() {
    Complex c1(3, 4);  // Creating a Complex number with real=3 and imag=4

    cout << "Before incrementing: ";
    c1.display();

    // Using pre-increment operator
    ++(++c1);  // This calls the overloaded operator++

    cout << "After incrementing: ";
    c1.display();

    return 0;
}
```

**Output:**

```
Before incrementing: 3 + 4i
After incrementing: 5 + 6i
```

---

# Example — prefix & postfix `++` (unary operator overloading)

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int img;

public:
    // Constructor to initialize real and imaginary parts
    Complex(int r, int i) : real(r), img(i) {}

    // Prefix increment operator (++x)
    Complex& operator++() {
        ++real;  // Increment the real part
        ++img;   // Increment the imaginary part
        return *this;  // Return the updated object
    }

    // Postfix increment operator (x++)
    Complex operator++(int) {
        Complex temp = *this;  // Save the current state (before increment)
        ++real;  // Increment the real part
        ++img;   // Increment the imaginary part
        return temp;  // Return the original state (before increment)
    }

    // Function to display the complex number
    void display() const {
        cout << "Complex number: " << real << " + " << img << "i" << endl;
    }
};

int main() {
    Complex c1(2, 3);
    cout << "Initial complex number: ";
    c1.display();

    // Using prefix increment
    ++c1;
    cout << "After prefix increment (++c1): ";
    c1.display();

    // Using postfix increment
    Complex c2 = c1++;
    cout << "After postfix increment (c1++): ";
    c1.display();
    cout << "Returned value from postfix increment: ";
    c2.display();

    return 0;
}
```

> `++` prefix (and postfix) here is a **member operator** of the `Complex` class.
> The `(int)` in `operator++(int)` is a **dummy parameter** — it is only there so the compiler can tell postfix `c1++` apart from prefix `++c1`.

**Output:**

```
Initial complex number: Complex number: 2 + 3i
After prefix increment (++c1): Complex number: 3 + 4i
After postfix increment (c1++): Complex number: 4 + 5i
Returned value from postfix increment: Complex number: 3 + 4i
```

![Prefix vs postfix — dry run](images/04-prefix-vs-postfix-dryrun.svg)

## Why `Complex` and not `Complex&` in post-increment!!

### Key Reasons for Returning by Value:

1. **Semantics of Post-Increment:**
   - The post-increment operator `++` should return the *original* value of the object before it is incremented. This means that the object should remain in its pre-incremented state when returned.
   - Returning by value ensures that the original object is returned (i.e., a copy of it), leaving the current object in its incremented state.
2. **Temporary Object:**
   - In the post-increment operation, the return value is expected to be a copy of the original object, not a reference to the original object. This is because, in C++, returning a reference to a temporary object is generally not allowed and would be unsafe.
   - Returning by reference could lead to undefined behavior because the object being returned is expected to be a temporary (the original value before increment), and returning a reference to a temporary object is invalid once the function ends.
3. **Avoiding Reference to a Local Object:**
   - The object you're incrementing (`*this`) will be modified (its `real` and `img` members are incremented), so if you were to return a reference to `*this` (the incremented object), you would be returning the incremented version.
   - However, the post-increment operator is supposed to return the value *before* the increment. If you return a reference to the incremented object, it wouldn't reflect the original value before the increment.

### ★★ What Happens If You Return by Reference:

If you attempt to return a reference instead of by value, like so:

```cpp
Complex& operator++(int) {
    Complex temp = *this;
    real++;
    img++;
    return temp;  // Returning reference to temp (local variable) - BAD!
}
```

This would lead to **undefined behavior** because `temp` is a local variable, and after the function call finishes, the lifetime of `temp` ends, leaving a dangling reference. Dereferencing such a reference will cause unpredictable results.

![Dangling reference from postfix — dry run](images/05-dangling-reference-dryrun.svg)

## Summary

| | Prefix `++c1` | Postfix `c1++` |
|---|---|---|
| Signature | `Complex& operator++()` | `Complex operator++(int)` |
| Returns | the object itself (`*this`) by **reference** | a saved copy (`temp`) by **value** |
| Value you get | the **new** value | the **old** value |
| Why | no copy → cascading `++(++c1)` works | `temp` is local → a reference to it would dangle |

> **The main concept was return by reference!! It is a very important topic!! ★★**
