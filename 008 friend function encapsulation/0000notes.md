# Friend Function, Encapsulation & Inheritance (start)

> Topics: Friend function · Operator overloading outside the class / with a friend · Matrix × Vector · `scalar * complex` · Friend across many classes · Overloading `<<` & `>>` · Revision (encapsulation, abstraction, overload resolution) · Inheritance intro · Access specifiers (C++ & Java) · IS-A · Visibility modes

> Revise folder **006** before coming here!!

---

# Friend Function

A **guest** can't go into every room of a house — but a **friend** can access the family members, right? **That's why** it's called a friend!!

- A friend function is **not a member function** → but it is **allowed to access members** (even private ones).

```cpp
class ABC {
private:
    int a, b;
public:
    friend void fun(...);      // not a member function
};

void fun(...) {                // defined outside — no ABC:: in front
    cout << a;
    cout << b;
}
```

- ✗ `Object.fun();` — it is **not** a member function, so it can't be called through an object.
- `fun()` is a friend function, so it **can access the private members** of class `ABC`.

> But now **whose data** will it print? A friend function is not called by any object (it's not a member function), so it can't reach an object's private members **by itself**. To access an object, **we must give the object as a parameter** to the friend function!!

```cpp
void fun(ABC obj) {
    cout << obj.a;
    cout << obj.b;
}
```

## Example of a friend function

```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double length;
    double width;
    double height;

public:
    // Constructor to initialize Box dimensions
    Box(double l, double w, double h) : length(l), width(w), height(h) {}

    // Declare friend function
    friend double calculateVolume(Box& b);     // only declaration
};

// Friend function definition
double calculateVolume(Box& b) {
    // Access private members of the Box class
    return b.length * b.width * b.height;
}

int main() {
    Box box(3.5, 4.2, 2.8);  // Create a Box object

    // Call the friend function to calculate the volume
    cout << "Volume of the box: " << calculateVolume(box) << endl;

    return 0;
}
```

**Output:** `Volume of the box: 41.16`

### Q. Does a friend function violate data hiding & encapsulation??

- **Data hiding** → as private members are accessed outside.
- **Encapsulation** → members of a class are accessed from outside the class.

A friend function directly accesses private members, so it seems to violate both. **Think about it!!**
→ Answered below in the revision section.

---

## Operator overloaded **outside** the class

Previously we've seen operator overloading as a member. Now I want the operator to be overloaded **outside the class**:

```cpp
#include <iostream>
using namespace std;

class Complex {
public:
    int real;
    int imag;

    // Constructor to initialize complex number
    Complex(int r = 0, int i = 0) : real(r), imag(i) {}

    // Method to display complex number
    void display() const {
        cout << real;
        if (imag >= 0)
            cout << " + " << imag << "i" << endl;
        else
            cout << " - " << -imag << "i" << endl;
    }
};

// Overloading + operator outside the class
Complex operator+(const Complex& c1, const Complex& c2) {
    return Complex(c1.real + c2.real, c1.imag + c2.imag);
}

int main() {
    Complex c1(3, 4);  // complex number 3 + 4i
    Complex c2(1, 2);  // complex number 1 + 2i

    Complex result = c1 + c2;  // Using overloaded + operator
    result.display();  // Displaying result

    return 0;
}
```

**Output:** `4 + 6i`

> As it is **outside the class ⇒ no caller object**, so we need to **pass 2 arguments**.

## ★★ Overloading by friend function

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int imag;

public:
    // Constructor to initialize complex number
    Complex(int r = 0, int i = 0) : real(r), imag(i) {}

    // Method to display complex number
    void display() const {
        cout << real;
        if (imag >= 0)
            cout << " + " << imag << "i" << endl;
        else
            cout << " - " << -imag << "i" << endl;
    }

    // Friend function to overload + operator
    friend Complex operator+(const Complex& c1, const Complex& c2);
};

// Friend function definition for operator+
Complex operator+(const Complex& c1, const Complex& c2) {
    return Complex(c1.real + c2.real, c1.imag + c2.imag);
}

int main() {
    Complex c1(3, 4);  // complex number 3 + 4i
    Complex c2(1, 2);  // complex number 1 + 2i

    Complex result = c1 + c2;  // Using overloaded + operator
    result.display();  // Displaying result

    return 0;
}
```

**Output:** `4 + 6i`

> If we had called it as `operator+(c1, c2)`, that also works.
> A friend function is **not a member** of the class, so it **can be put in any part — public or private**.

### Why Use Friend Functions?

- Friend functions allow operator overloading while still maintaining encapsulation (i.e., the internal structure of the class remains hidden).
- The function is not a member of the class, but it still has direct access to its private and protected members.

> As seen in the previous example, the members were made **public** where we overloaded without a friend function. With a friend, they can stay **private**.

**To access data of multiple classes, we need to make the function a friend of all those classes!!**

---

## Overload `*` to multiply a Matrix with a Vector

- Vector → a 1D array
- Matrix → a 2D matrix (array)

**Matrix class:**

```cpp
#include <iostream>
#include <vector>
using namespace std;
class Vector;  // Forward declaration of Vector class

class Matrix {
private:
    vector<vector<int>> mat;
    int rows, cols;

public:
    // Constructor to initialize the matrix with rows and columns
    Matrix(int r, int c) : rows(r), cols(c) {
        mat.resize(rows, vector<int>(cols, 0));
    }

    // Method to set matrix values
    void setValue(int r, int c, int value) {
        if (r < rows && c < cols) {
            mat[r][c] = value;
        }
    }

    // Method to display the matrix
    void display() const {
        for (int i = 0; i < rows; ++i) {
            for (int j = 0; j < cols; ++j) {
                cout << mat[i][j] << " ";
            }
            cout << endl;
        }
    }

    // Friend function to multiply Matrix by Vector
    friend Vector operator*(const Matrix& m, const Vector& v);
};
```

**Vector class:**

```cpp
class Vector {
private:
    std::vector<int> vec;
    int size;

public:
    // Constructor to initialize the vector
    Vector(int s) : size(s) {
        vec.resize(s, 0);
    }

    // Method to set vector values
    void setValue(int index, int value) {
        if (index < size) {
            vec[index] = value;
        }
    }

    // Method to display the vector
    void display() const {
        for (int i = 0; i < size; ++i) {
            std::cout << vec[i] << " ";
        }
        std::cout << std::endl;
    }

    // Friend function to multiply Matrix by Vector
    friend Vector operator*(const Matrix& m, const Vector& v);
};
```

**Friend function + `main`:**

```cpp
// Friend function definition to multiply Matrix by Vector
Vector operator*(const Matrix& m, const Vector& v) {
    // Check if matrix columns match vector size
    if (m.cols != v.size) {
        throw std::invalid_argument("Matrix columns must match vector size for multiplication.");
    }

    Vector result(m.rows);  // Resulting vector will have as many rows as the matrix

    // Perform matrix-vector multiplication
    for (int i = 0; i < m.rows; ++i) {
        int sum = 0;
        for (int j = 0; j < m.cols; ++j) {
            sum += m.mat[i][j] * v.vec[j];  // Multiply and sum elements
        }
        result.vec[i] = sum;  // Set the result vector's corresponding element
    }

    return result;  // Return the result vector
}

int main() {
    // Create a 3x3 matrix
    Matrix m(3, 3);
    m.setValue(0, 0, 1);
    m.setValue(0, 1, 2);
    m.setValue(0, 2, 3);
    m.setValue(1, 0, 4);
    m.setValue(1, 1, 5);
    m.setValue(1, 2, 6);
    m.setValue(2, 0, 7);
    m.setValue(2, 1, 8);
    m.setValue(2, 2, 9);

    std::cout << "Matrix:\n";
    m.display();

    // Create a vector of size 3
    Vector v(3);
    v.setValue(0, 1);
    v.setValue(1, 2);
    v.setValue(2, 3);

    std::cout << "Vector:\n";
    v.display();

    // Multiply the matrix by the vector
    try {
        Vector result = m * v;  // Using the overloaded operator* for matrix-vector multiplication

        std::cout << "Result of Matrix-Vector multiplication:\n";
        result.display();
    } catch (const std::exception& e) {
        std::cerr << e.what() << std::endl;
    }

    return 0;
}
```

> To multiply both we need a friend function: we need to overload `*` to multiply both, and to access the members of both, the function needs to be a **friend of both**.
> *(Add `#include <stdexcept>` for `std::invalid_argument` on stricter compilers.)*

**Output:**

```
Matrix:
1 2 3
4 5 6
7 8 9
Vector:
1 2 3
Result of Matrix-Vector multiplication:
14 32 50
```

The matrix multiplication is calculated as follows:
- For the first element of the result vector: 1 × 1 + 2 × 2 + 3 × 3 = 1 + 4 + 9 = **14**
- For the second element of the result vector: 4 × 1 + 5 × 2 + 6 × 3 = 4 + 10 + 18 = **32**
- For the third element of the result vector: 7 × 1 + 8 × 2 + 9 × 3 = 7 + 16 + 27 = **50**

This shows how the matrix-vector multiplication works using a friend function: `operator*` is able to access the internal data of both the `Matrix` and `Vector` classes to perform the operation.

![Matrix × Vector — dry run](images/01-matrix-vector-dryrun.svg)

---

## Multiply a complex number by an `int` / `double`

But if we need to multiply an `int` x to a complex no. → overload operator `*`.
Here we **need not make the `operator*` function a friend**, as `x` is an `int` & can be passed as an argument; only 1 complex no. class is user-defined, so **no need to make the function a friend**.

```cpp
#include <iostream>
using namespace std;

// Complex class definition
class Complex {
public:
    double real;
    double imag;

    // Constructor
    Complex(double r = 0.0, double i = 0.0) : real(r), imag(i) {}

    // Operator overload for scalar multiplication
    Complex operator*(double scalar) {
        return Complex(real * scalar, imag * scalar);
    }

    // Method to display the complex number
    void display() const {
        cout << real;
        if (imag >= 0) cout << " + " << imag << "i";
        else cout << " - " << -imag << "i";
        cout << endl;
    }
};

// Main function
int main() {
    Complex c1(3.0, 4.0); // Create a complex number 3 + 4i
    double scalar = 2.0;   // Scalar value

    cout << "Original complex number: ";
    c1.display();

    Complex result = c1 * scalar; // Multiply complex number by scalar
    cout << "After multiplying by scalar " << scalar << ": ";
    result.display();

    return 0;
}
```

**Output:**

```
Original complex number: 3 + 4i
After multiplying by scalar 2: 6 + 8i
```

> We only need a friend when operator overloading involves **2 different user-defined classes**!!

### If you do `scalar * c1`

```cpp
Complex result = scalar * c1;
```

**Output:**

```
ERROR!
main.cpp: In function 'int main()':
main.cpp:35:29: error: no match for 'operator*' (operand types are 'double' and 'Complex')
   35 |     Complex result = scalar * c1; // Multiply complex number by scalar
      |                      ~~~~~~^ ~~
      |                      |       |
      |                      double  Complex
=== Code Exited With Errors ===
```

> Then you are calling **`scalar.operator*(c1)`** — and a `double` has no member functions.

In C++, the operator overloading is specific to the class, so the `scalar * complex` operation can be achieved by overloading the multiplication operator for the `Complex` class. To handle this, we need to define an additional version of the `operator*` that accepts a scalar as the left-hand operand.

Here's how you can modify the code to support `scalar * complex`:

```cpp
#include <iostream>
using namespace std;
class Complex {
public:
    double real;
    double imag;
    Complex(double r = 0.0, double i = 0.0) : real(r), imag(i) {}

    // Operator overload for complex * scalar
    Complex operator*(double scalar) {               // ← c1 * scalar calls this, as c1 is 1st (caller object)
        return Complex(real * scalar, imag * scalar);
    }

    friend Complex operator*(double scalar, const Complex& c) {   // ← scalar * c1 calls the friend fn
        return Complex(c.real * scalar, c.imag * scalar);
    }
    void display() const {
        cout << real;
        if (imag >= 0) cout << " + " << imag << "i";
        else cout << " - " << -imag << "i";
        cout << endl;
    }
};

// Main function
int main() {
    Complex c1(3.0, 4.0); // Create a complex number 3 + 4i
    double scalar = 2.0;   // Scalar value

    cout << "Original complex number: ";
    c1.display();

    Complex result1 = c1 * scalar; // Complex * scalar
    cout << "After multiplying by scalar " << scalar << " (complex * scalar): ";
    result1.display();

    Complex result2 = scalar * c1; // Scalar * complex
    cout << "After multiplying by scalar " << scalar << " (scalar * complex): ";
    result2.display();

    return 0;
}
```

**Output:**

```
Original complex number: 3 + 4i
After multiplying by scalar 2 (complex * scalar): 6 + 8i
After multiplying by scalar 2 (scalar * complex): 6 + 8i
```

> A **member function needs a caller object** (on the left). `int * Complex` → **can't call** a member `operator*`, so we overload it in a **friend function**.

In C++, the expression `scalar * complex` calls the **friend function**, and `complex * scalar` calls the **member function**. Let's break down why this happens:

### 1. Member Function (`complex * scalar`)

When you write `complex * scalar`, C++ looks for an overload of the `*` operator where the **left-hand operand** is a `Complex` object and the **right-hand operand** is a scalar. Since you defined the `operator*` as a member function in the `Complex` class (`Complex operator*(double scalar)`), this overload is invoked when the complex number is on the left side.

```cpp
Complex c1(2, 3);
double scalar = 4;
Complex result = c1 * scalar;  // This calls the member function
```

### 2. Friend Function (`scalar * complex`)

When you write `scalar * complex`, C++ first looks for an overload of the `*` operator where the **left-hand operand** is a scalar and the **right-hand operand** is a `Complex` object. Since the `operator*` for this case is defined as a **friend function**, it gets called.

```cpp
Complex c1(2, 3);
double scalar = 4;
Complex result = scalar * c1;  // This calls the friend function
```

### ★★ Important

In the case of a **friend function** for operator overloading, the **left-hand operand** of the operator becomes the **first parameter** of the function, and the **right-hand operand** becomes the **second parameter**. This is how it works for the `scalar * complex` operation.

**Example Breakdown** — here's the relevant part of the code again:

```cpp
// Friend function to handle scalar * complex
friend Complex operator*(double scalar, const Complex& c) {
    return Complex(c.real * scalar, c.imag * scalar);
}
```

- In this case, `scalar` (which is a `double`) is the **left-hand operand** and becomes the **first parameter** of the friend function (`double scalar`).
- `c` (which is an instance of the `Complex` class) is the **right-hand operand** and becomes the **second parameter** (`const Complex& c`).

When you write:

```cpp
Complex result = scalar * c1;  // Calls the friend function
```

- `scalar` becomes the **first parameter** of the function (`double scalar`).
- `c1` becomes the **second parameter** (`const Complex& c`).

![c1 * scalar vs scalar * c1 — dry run](images/02-scalar-member-vs-friend-dryrun.svg)

### So if we remove the member function & call `c1 * scalar`, it will not work — although we have the friend function. Let's see:

```cpp
#include <iostream>

class Complex {
private:
    double real;
    double imag;

public:
    // Constructor
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Static method to overload * for scalar * complex (non-member function)
    friend Complex operator*(double scalar, const Complex& c) {
        return Complex(c.real * scalar, c.imag * scalar);
    }

    // To print the complex number (for testing purposes)
    void print() const {
        std::cout << real << " + " << imag << "i" << std::endl;
    }
};

int main() {
    Complex c1(2, 3);
    double scalar = 4;

    Complex result1 = c1 * scalar;  // Calls member function
    result1.print();  // Output: 8 + 12i

    Complex result2 = scalar * c1;  // Calls friend function
    result2.print();  // Output: 8 + 12i

    return 0;
}
```

**Output:** ✓ error in `c1 * scalar`

```
ERROR!
main.cpp: In function 'int main()':
main.cpp:27:26: error: no match for 'operator*' (operand types are 'Complex' and 'double')
   27 |     Complex result1 = c1 * scalar;  // Calls member function
      |                       ~~ ^ ~~~~~~
      |                       |    |
      |                       |    double
      |                       Complex
main.cpp:13:20: note: candidate: 'Complex operator*(double, const Complex&)'
main.cpp:13:37: note:   no known conversion for argument 1 from 'Complex' to 'double'
=== Code Exited With Errors ===
```

> `scalar * c1` → `friend fun(int x, Complex c1)` — the **order of parameters must match the order of operands**.

---

## Ex: friend function to access private data of more than 1 class

```cpp
#include <iostream>
using namespace std;
class B; // Forward declaration
class C; // Forward declaration
class A {
private:
    int data;
public:
    A(int d = 0) : data(d) {}
    friend int addData(const A& a, const B& b, const C& c);
};

class B {
private:
    int data;
public:
    B(int d = 0) : data(d) {}
    friend int addData(const A& a, const B& b, const C& c);
};

class C {
private:
    int data;
public:
    C(int d = 0) : data(d) {}
    friend int addData(const A& a, const B& b, const C& c);
};

int addData(const A& a, const B& b, const C& c) {
    return a.data + b.data + c.data;
}

int main() {
    A a(10);
    B b(20);
    C c(30);
    int result = addData(a, b, c);
    cout << result << endl;

    return 0;
}
```

> **Declare friend in all 3 classes.**

**Output:** `60`

![Friend across three classes — dry run](images/04-friend-three-classes-dryrun.svg)

---

## Now overload `<<` & `>>` for the Complex class

- How to take input is put in **`istream`** & how to give output & all other code is in **`ostream`**.
- Also **we cannot create objects of these classes** (copy them), as the **copy constructors of these classes are hidden**!!
- `cin` is an object, but we won't (can't) make our own copy, as its copy constructor is hidden — **but we can use a reference**, right!

```
cin  >>  x
 │    │   └→ right operand
 │    └→ operator
 └→ istream class object = left operand
```

> We want it to take **complex input directly**.

- `cin` → its class's constructor isn't known & the copy constructor is hidden, so **we pass it as a reference**; we can't make an object of class `istream`.
- To access the `istream` object as the left operand: if we made it a member function we'd need to put it inside `istream`, as `op1.op(op2)` — but here `op1` is an object of `istream`, whose constructor we don't know & whose copy constructor is hidden, so we can't create a new object from it. **So we use a friend function & pass the `istream` object, i.e. `cin`, as a reference to the friend function!!**
- **Same for `cout` & `ostream`.**

```cpp
#include <iostream>

using namespace std;

class Complex {
private:
    double real;
    double imag;

public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Overload the << operator (output stream)
    friend ostream& operator<<(ostream& os, const Complex& c) {
        os << c.real << " + " << c.imag << "i";
        return os;
    }

    // Overload the >> operator (input stream)
    friend istream& operator>>(istream& is, Complex& c) {
        is >> c.real >> c.imag;
        return is;
    }
};

int main() {
    Complex c1(3, 4);
    Complex c2(0, 0);

    // Using overloaded << operator to print Complex number
    cout << "Complex number c1: " << c1 << endl;

    // Using overloaded >> operator to take input for Complex number
    cout << "Enter a complex number (real imag): ";
    cin >> c2;
    cout << "You entered: " << c2 << endl;

    return 0;
}
```

**Output:**

```
Complex number c1: 3 + 4i
Enter a complex number (real imag): 3
5
You entered: 3 + 5i
```

![cout << c1 and cin >> c2 — dry run](images/03-stream-friend-dryrun.svg)

---

# Revision

## 1) ★★ Encapsulation

**The process of grouping together the properties and methods in a single unit is called Encapsulation.** (Use the word **methods**, not functions, in OOPs.)

Achieved by:
- a) **structure** → by default **public**
- b) **class** → by default **private** → data members inside

**Encapsulation = data hiding + abstraction**

### Data hiding

```cpp
class A {
private:
    int a;      // outside class ✗
};
```

Using access specifiers we are restricting the data: outside the class it can't be used directly.
1. Security of data

> **Encapsulation is just Data Hiding & Abstraction!!**
> **Data hiding** is hiding the data behind methods. Data is hidden behind methods!! This is data hiding!!

### Abstraction

```cpp
class Bank {
private:
    int balance;
public:
    void getbalance() {
        // validation
    }
    void withdrawal(int amount) {
        // validation
        balance = balance - amount;
    }
};
```

**Hiding unnecessary details from the user is called Abstraction.**
When we call the `getbalance()` function, first it will validate the PIN & all — all that is **abstracted from the user** (end-user just sees the result). This is called **Abstraction**.

## Why do we need function overloading??

To get functions with the **same name** — else we will have to remember a lot of things!!

**Overload Resolution** → used to resolve the function call for an overloaded function. That process is called **Overload Resolution**!! It **happens at compile time!!**
Or: **binding of a call to its definition at compile time** is called overload resolution.

How overload resolution happens:
1. **Exact match**
2. **Type promotion** — `char → int`, `float → double`
3. **Type conversion**

## Quick questions

- **Can a static member be accessed by an object??** → Yes, but **not recommended**.
- **Why are class members private by default??** → For **data security**.
- If only **static members** are present in a function, make that function **static**!!
- Then operator overloading — revise that — & then friend function recently!! Let's see inheritance now!!

### ★ Does a friend function violate data hiding??

**No.** A friend function is **declared in the class**, so the same person who wrote the class writes the friend function definition too — the data is **still hidden from the outside world**. The class itself decides who its friends are.

---

# Inheritance — intro

**Access specifiers:** `public`, `private`, `protected`

1. **Class** → how do we use a class till now? → **Object create** ✓

| Through an object | |
|---|---|
| private | ✗ |
| public | ✓ |
| protected | ✗ |

> **Through an object we cannot access private & protected members of a class.**

## Access specifiers in C++

Here's a summary of the access specifiers in C++ in table format:

| Access Specifier | Description | Default Access Level | Members Accessible From |
|---|---|---|---|
| public | Members are accessible from any part of the program. | N/A | Accessible by any function, class, or object. |
| private | Members are only accessible within the class itself. | Yes, default for class members | Accessible only by members and friends of the class. |
| protected | Members are accessible within the class and by derived classes. | No | Accessible by class itself, derived classes, and friends. |
| friend | Not an access specifier but used to give a specific function or class access to private and protected members. | N/A | Functions or classes declared as friends. |

**Key Points:**
- **public** members can be accessed from anywhere.
- **private** members can only be accessed by methods within the same class.
- **protected** members can be accessed by the class and its derived classes.
- **friend** allows specific external functions/classes to access private and protected members.

**Short version:**
- public → accessed **everywhere**
- private → accessed **nowhere** *(outside the class — except friends)*
- protected → **friend & derived**

## Access specifiers in Java

Here's a summary of the access specifiers in Java in table format:

| Access Specifier | Description | Default Access Level | Members Accessible From |
|---|---|---|---|
| public | Members are accessible from any class. | N/A | Accessible by any other class, both inside and outside the package. |
| private | Members are only accessible within the same class. | N/A | Accessible only within the same class. |
| protected | Members are accessible within the same package and by subclasses. | N/A | Accessible by the class, subclasses, and classes within the same package. |
| ★ default (package-private) | If no access specifier is provided, the member is accessible only within the same package. | Yes (package-private) | Accessible only within classes in the same package. |

**Key Points:**
- **public** members can be accessed by any other class, regardless of package.
- **private** members are only accessible within the same class.
- **protected** members are accessible within the same package and by subclasses (even if they are in different packages).
- **default** (no specifier) gives package-level access, so the member can only be accessed by other classes in the same package.

**In Java:**
- public → accessed everywhere
- private → accessed nowhere
- protected → ~~friend~~ & derived → "friend" is **replaced by classes within the same package**
- default → only classes within the same package

---

## IS-A relationship

![IS-A hierarchy](images/07-is-a-hierarchy.svg)

**Flower** (petal, fragrance) → Rose, Tulip, Lotus

1. Rose has properties of flower.
2. Rose has additional properties — rosy fragrance.
3. Rose is a **specialization** of Flower.
4. Flower is a **generalization** of Rose.

> **Rose IS-A flower.**

**Pink-Rose IS-A Rose.**
1. Pink-Rose has prop. of Rose.
2. Pink-Rose has additional prop.
3. Pink Rose **IS-A** specialization of Rose.
4. Rose is a generalization of Pink-Rose.

`Pink-Rose → Rose → Flower`

### Manager IS-A Employee

`Manager ──IS-A──→ Employee` → to **encode** this we use **inheritance**.

> Manager has additional properties apart from Employee, like a Manager can recruit but an Employee cannot.

```cpp
class Employee {
    ...
};
class Manager : public Employee {     // use of Employee class
    ...
};
```

## Inheritance = Reusability + Extensibility

A house: owner X builds **floor 1** → the child of X builds on top (floor 1 made by parent ✓ + their own floor) → the **grandchild** of X: floor made by himself + floor made by parent + floor made by grandparent. *(The grandparent made a floor, then died — but the floor is still used.)*

```
class A {        class B {         class C {
   ...      →       + new     →       + new
}                }                 }
```

> **Inheritance concept** ✓ — **Reusability** (reuse what's built) and **Extensibility** (add more on top).

![Inheritance = reusability + extensibility](images/08-inheritance-floors-dryrun.svg)

## Syntax

```cpp
class derived : public base {     // ':' → inheritance operator
    // derived → create,   base → using
};
```

> **derived is-a base**

**Ways to use a class:**
1. **Object** → (composition)
2. **Inheritance**

## Access through object vs derived class

```cpp
class A {
private:   int a;
protected: int b;
public:    int c;
           void print() {
               cout << a << " " << b << " " << c;
           }
};

int main() {
    A obj;
    obj.a;        // ① ✗
    obj.b;        // ② ✗
    obj.c;        // ③ ✓  public
    obj.print();  // ④ ✓  public
}
```

```cpp
class B : public A {
    // of A:
    // private   ✗
    // public    ✓
    // protected ✓
};
```

> A **subclass can access public & protected**. Protected is meant to be used **only for inheritance**. **Private can't be used even there!!**

![Who can access a, b, c — dry run](images/05-access-in-inheritance-dryrun.svg)

## Visibility mode

`class B : public A` → this **`public`** is called the **visibility mode**.

Here's a summary of the different inheritance visibility modes in C++ in a table format:

| Visibility Mode | Public Members in Base Class | Protected Members in Base Class | Private Members in Base Class | Typical Use Case |
|---|---|---|---|---|
| Public Inheritance | Remain `public` in Derived Class | Become `protected` in Derived Class | Not inherited | "is-a" relationship (e.g., `Dog` is a `Animal`) |
| Protected Inheritance | Become `protected` in Derived Class | Become `protected` in Derived Class | Not inherited | Used when you want to restrict base class access |
| Private Inheritance | Become `private` in Derived Class | Become `private` in Derived Class | Not inherited | "has-a" or "implemented-in-terms-of" relationship |

This table summarizes the key behaviors for each type of inheritance:
- **Public inheritance** is the most common and keeps the interface of the base class accessible to the outside world.
- **Protected inheritance** is used when you want to restrict access to the base class's members while still allowing the derived class to use them internally.
- **Private inheritance** is typically used when you want to hide the base class interface entirely, often in cases where you want to delegate functionality but not expose the base class publicly.

> ⚠ "Not inherited" for private members really means **not accessible**: the private members still exist inside every derived object (they take memory and base-class methods use them), the derived class just can't touch them by name.

- `class B : public A` → A's members keep the **same visibility** in B.
- `class B : protected A` → A's (public & protected) members **become protected** in B.
- `class B : private A` → A's (public & protected) members **become private** in B.

> **The private members of A will never come here — they always stay private. Never talk about private!**

![Visibility modes](images/06-visibility-modes.svg)
