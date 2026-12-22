# C++ Revision (E. Balagurusamy)

> Topics: Implicit conversions · Return by reference · Operator precedence & pointer to function · `return 0;` · Operators that can't be overloaded · Inheritance visibility chain · Polymorphism · Exception handling (`try` / `throw` / `catch`, rethrow)

---

## Implicit conversions

For a binary operator, if the operands differ, the **compiler converts the smaller one to the wider one**.

```
short ─┐   ┌─ char
       ↓   ↓
         int
       unsigned
       long int
   unsigned long int
         float
        double
      long double
```

- `short` and `char` always become `int` first.
- Then the lower type climbs the ladder until both operands have the same type.

![Implicit conversions — dry run](images/01-implicit-conversion-dryrun.svg)

## Return by reference

```cpp
int& max(int &x, int &y) {       // return by reference
    return max(x, y);
}
```

> ⚠ As written, this function calls itself forever (infinite recursion). The intended body is `return (x > y) ? x : y;` — it returns a reference to whichever of the caller's variables is bigger.

> **A function should not be made to return by reference to a variable defined in the function scope!!** (That local variable dies when the function ends → dangling reference.)

---

## Operator precedence table

| Operator | Name | Associativity |
|---|---|---|
| `() [] -> .` | Function call, Subscript, Member access | Left |
| `++ --` | Increment/Decrement | Right |
| `! ~ - +` | Logical/Bitwise NOT, Unary plus/minus | Right |
| `* / %` | Multiplication, Division, Modulus | Left |
| `+ -` | Addition, Subtraction | Left |
| `<< >>` | Bitwise shift | Left |
| `< <= > >=` | Relational operators | Left |
| `== !=` | Equality operators | Left |
| `&` | Bitwise AND | Left |
| `^` | Bitwise XOR | Left |
| `\|` | Bitwise OR | Left |
| `&&` | Logical AND | Left |
| `\|\|` | Logical OR | Left |
| `?:` | Ternary conditional | Right |
| `= += -= *= /= %= &= ^= \|= <<= >>=` | Assignment and compound assignment | Right |
| `,` | Comma | Left |

### Pointer to a function

```cpp
int *f();       // () has higher precedence → f is a function returning int*
int (*f)();     // → pointer to a function
```

- In `int *f();` the `()` binds first (**higher precedence**).
- So a pointer to a function is defined as `int (*f)();` — now both brackets have **equal precedence**, so the **left one is evaluated first** (`*f`).

![int *f() vs int (*f)()](images/02-function-pointer.svg)

---

## `return 0;`

At the end of `main`, `return 0;` means the program ran **successfully**. Any other value returned means **there was a problem in the program!!**

## Operators that cannot be overloaded

1. Class member access operators (`.`, `.*`)
2. Scope resolution operator (`::`)
3. `sizeof`
4. Ternary operator (`?:`)

## A friend function cannot be used to overload these operators

1. `=` → assignment operator
2. `()` → function call operator
3. `[]` → subscripting operator
4. `->` → class member access operator

*(These four must be overloaded as **member** functions.)*

---

## Inheritance visibility chain

```
class A        { private: a1;  protected: a2;  public: a3; }
class B  : public A        → a2 stays protected, a3 stays public   (a1 ✗ can't inherit)
class B1 : private A       → a2, a3 become private in B1
class C  : public B, protected B1
         → from B : a2 → protected, a3 → public
         → from B1: B1's own protected/public → protected in C
           (a2, a3 are private inside B1, so they don't reach C)
```

![Inheritance visibility chain](images/03-inheritance-visibility.svg)

---

## Polymorphism

```
                Polymorphism
               /            \
  Compile Time Polymorphism   Runtime Polymorphism
     /              \                 |
fn overloading  operator overloading  Virtual fn
```

![Polymorphism](images/04-polymorphism.svg)

---

# Exception Handling

- **try** → detects & throws the exception
- **catch** → catches & handles the exception
- **throw** → throws to some other function so it will handle it

### 1. `try` Block

This block contains the code that may throw an exception. If an exception occurs inside the `try` block, it is immediately transferred to the corresponding `catch` block.

### 2. `throw` Statement

The `throw` keyword is used to trigger an exception. This can be any object, such as integers, strings, or custom objects. When an exception is thrown, it is caught by a matching `catch` block.

### 3. `catch` Block

The `catch` block handles the exception thrown from the `try` block. You can have multiple `catch` blocks to handle different types of exceptions.

```cpp
#include <iostream>
#include <stdexcept>  // For standard exceptions

void divide(int a, int b) {
    if (b == 0) {
        throw std::invalid_argument("Division by zero is not allowed");
    }
    std::cout << "Result: " << a / b << std::endl;
}

int main() {
    try {
        int x = 10, y = 0;
        divide(x, y);  // This will throw an exception
    }
    catch (const std::invalid_argument& e) {
        std::cout << "Error: " << e.what() << std::endl;  // Catch the specific exception
    }
    catch (...) {
        std::cout << "An unknown error occurred" << std::endl;  // Catch any other exception
    }
    return 0;
}
```

**Output:** `Error: Division by zero is not allowed`

![try / throw / catch — dry run](images/05-try-catch-dryrun.svg)

### Key Points

- `throw`: Used to throw an exception (it can throw any type of object).
- `try`: Contains the code that might throw an exception.
- `catch`: Catches the exception and handles it.
- You can have multiple `catch` blocks to handle different types of exceptions.
- The `catch (...)` block can be used to catch all exceptions, but it's generally not recommended unless you have a good reason, as it can mask issues.

### Common Standard Exceptions

- `std::exception`: The base class for all standard exceptions.
- `std::runtime_error`: Used for errors that can only be detected during runtime.
- `std::out_of_range`: Thrown when trying to access an element out of bounds.
- `std::invalid_argument`: Used when an argument to a function is invalid.

## Rethrowing an exception

In C++, you can **rethrow an exception** using the `throw;` statement. This allows you to catch an exception, handle it partially (such as logging or cleaning up resources), and then pass it up the call stack for further handling.

### Why Use Rethrowing?

Rethrowing is useful in cases where:
- You want to handle the exception in some way (like logging or resource cleanup) but don't want to fully handle the exception in the current scope.
- You want to allow higher levels of your program (or another catch block) to handle the exception appropriately.

### Syntax for Rethrowing

Inside a `catch` block, you can use the `throw;` statement without specifying any exception. This will rethrow the exception that was caught.

### Example of Rethrowing an Exception

```cpp
#include <iostream>
#include <stdexcept>

// Function that throws an exception
void processDivision(int a, int b) {
    if (b == 0) {
        throw std::invalid_argument("Division by zero is not allowed");
    }
    std::cout << "Result: " << a / b << std::endl;
}

// Function that catches and rethrows the exception
void handleDivision(int a, int b) {
    try {
        processDivision(a, b);  // This may throw an exception
    }
    catch (const std::invalid_argument& e) {
        std::cout << "Caught in handleDivision: " << e.what() << std::endl;
        // Rethrowing the exception to be handled in main
        throw;
    }
}

int main() {
    try {
        int x = 10, y = 0;
        handleDivision(x, y);  // Calls handleDivision, which may rethrow
    }
    catch (const std::invalid_argument& e) {
        std::cout << "Caught in main: " << e.what() << std::endl;
        // Handle exception (e.g., exit or log)
    }
    return 0;
}
```

**Output:**

```
Caught in handleDivision: Division by zero is not allowed
Caught in main: Division by zero is not allowed
```

![Rethrow — dry run](images/06-rethrow-dryrun.svg)
