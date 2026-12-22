# Templates & STL

> Topics: Function templates · Class templates · Template specialization · Function vs class template · STL (containers, iterators, algorithms) · Vector implementation · Sequence containers · Container adaptors · Associative & unordered containers · `std::array` methods

---

# Templates

In C++, templates are a powerful feature that allows you to write generic and reusable code. Templates enable the creation of functions, classes, or structs that can operate with any data type. There are two primary types of templates in C++:

1. **Function Templates**
2. **Class Templates**

## 1. Function Templates

A **function template** allows you to write a generic function that can work with different data types.

**Example:**

```cpp
#include <iostream>
using namespace std;

template <typename T>  // T is a placeholder for any data type
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(3, 4) << endl;      // Uses int
    cout << add(3.5, 4.2) << endl;  // Uses double
    return 0;
}
```

**Output:**

```
7
7.7
```

> `template <typename T>` → we are telling: **T is a template of type name** — wherever T is written, that's where the type will come!!
> **Same logic but different data types, so we can use templates!!**

**Explanation:**
- The `template <typename T>` keyword declares a template. `T` is a placeholder that will be replaced with the actual data type when the function is called.
- The `add` function can now be used with both integers and floating-point numbers without needing to overload the function.

> We can use the **`class`** keyword too, in place of `typename`: `template <class T>`.

![Function template — dry run](images/01-function-template-dryrun.svg)

## 2. Class Templates

A **class template** allows you to define a class that works with any data type.

**Example:**

```cpp
#include <iostream>
using namespace std;

template <typename T>  // T is a placeholder for any data type
class Box {
private:
    T value;
public:
    Box(T val) : value(val) {}

    T getValue() {
        return value;
    }
};

int main() {
    Box<int> intBox(10);
    Box<double> doubleBox(3.14);

    cout << "Value in intBox: " << intBox.getValue() << endl;
    cout << "Value in doubleBox: " << doubleBox.getValue() << endl;

    return 0;
}
```

**Output:**

```
Value in intBox: 10
Value in doubleBox: 3.14
```

**Explanation:**
- The `Box` class is defined using the `template <typename T>` syntax, and `T` represents a placeholder type.
- When an object of `Box` is created, the type of `T` is substituted with the data type you use (e.g., `int`, `double`).

## 3. Template Specialization

Sometimes, you may want to provide a custom implementation for a specific type. This is called **template specialization**.

```cpp
#include <iostream>
using namespace std;

template <typename T>
class Printer {
public:
    void print(T value) {
        cout << value << endl;
    }
};

// Specialization for char type
template <>
class Printer<char> {              // ← for <char> we want this to run
public:
    void print(char value) {
        cout << "Character: " << value << endl;
    }
};

int main() {
    Printer<int> intPrinter;
    Printer<char> charPrinter;

    intPrinter.print(42);
    charPrinter.print('A');

    return 0;
}
```

**Output:**

```
42
Character: A
```

**Explanation:**
- The `Printer` class is a general template, but for the type `char`, we provide a specialized version.
- This specialized version of `Printer` will print a custom message for `char` types.

![Class template & specialization — dry run](images/02-class-template-dryrun.svg)

---

**STL → Standard Template Library** → uses **class templates**.

> **Templates are used when the logic is the same for different data types!!**

## Class template vs Function template

| Feature | Function Template | Class Template |
|---|---|---|
| Definition | A template for a function that can operate on different data types. | A template for a class that can operate on different data types. |
| Syntax | `template <typename T> ReturnType functionName(T arg);` | `template <typename T> class ClassName { ... };` |
| Usage | Used to create functions that can handle multiple data types. | Used to create classes that can work with different data types. |
| Example | `template <typename T> T add(T a, T b) { return a + b; }` | `template <typename T> class Box { T value; public: void set(T val) { value = val; } };` |
| Instantiated Object | Function template is instantiated when called with specific type(s). | Class template is instantiated when an object is created with a specific type. |
| Specialization | Can be specialized for specific types. | Can be specialized for specific types. |
| Template Arguments | Typically takes one or more type parameters. | Takes one or more type parameters (e.g., for data types, size, etc.). |
| Primary Purpose | To provide reusable code for functions. | To provide reusable code for classes and objects. |
| Example of Instantiation | `add<int>(3, 4);` | `Box<int> b;` |
| Flexibility | Highly flexible for generic functions. | Highly flexible for generic classes or containers. |

In essence, both function and class templates provide the ability to define generic code that works with many data types.

---

# STL

## A templated stack

```cpp
template <class X>
class STACK {
private:
    int top;
    X st[20];              // was: int st[20] → now X
public:
    void push(X x) {       // was: push(int x)
        st[++top] = x;
    }
    STACK() {
        top = -1;
    }
};

int main() {
    // STACK s;          ✗ — must say the type
    STACK<int> s;
    STACK<float> s1;
}
```

## STL vs the standard library

- **Standard library** → used by `using namespace std;`
- **STL** (library made by templates) sits **inside** it → **STL is a subset of the std library!!**

## Parts of STL

```
STL ─┬─ Algorithms
     ├─ Iterators
     └─ Containers
```

- **Containers** contain the data!!
- **Iterators** are kind of loops!! (Iterators tell a way to access container elements one by one.)
- **Algorithms** contain standard algorithms!!

### Containers

- **Standard sequence containers:** `vector`, `deque`, `list`
- **Standard associative containers:** `set`, `multiset`, `map`, `multimap`
- **Container adaptors:** `stack`, `queue`, `priority_queue`

> **Container ⟷ data structure based.** Containers are classes whose objects use a data structure!!

![STL containers overview](images/05-stl-containers.svg)

### Iterators

Types:
- a) **input iterator** → **read** only (you can not change) — only read through this.
- b) **output iterator** → read/write
- c) **forward iterator** → can only go to the **next** element.
- d) **bidirectional iterator** → can go **forward & backward**, both ways (prev / next), like a **DLL**.
- e) **random access iterator** → access **randomly** like an **array**.

> ⚠ Small correction: an *output* iterator is for **writing**; *forward* and later iterators can both read and write.

> **Iterators depend on containers** — like in an LL container you **can't do random access!!**

![Iterator types](images/04-iterator-types.svg)

### Algorithms

A large no. of standard algorithms are available — **searching, sorting ⇒ STL**.

---

## Vector implementation

```cpp
#include <iostream>
#include <stdexcept>

template <typename T>
class Vector {
private:
    T* data;
    size_t size;
    size_t capacity;

    // Resize the internal array when capacity is exceeded
    void resize() {
        capacity *= 2;
        T* newData = new T[capacity];
        for (size_t i = 0; i < size; ++i) {
            newData[i] = data[i];
        }
        delete[] data;
        data = newData;
    }

public:
    // Constructor
    Vector() : size(0), capacity(10) {
        data = new T[capacity];
    }

    // Destructor
    ~Vector() {
        delete[] data;
    }

    // Push a new element to the back
    void push_back(const T& value) {
        if (size == capacity) {
            resize(); // Resize if the vector is full
        }
        data[size++] = value;
    }

    // Pop the last element
    void pop_back() {
        if (size == 0) {
            throw std::out_of_range("Vector is empty");
        }
        --size;
    }

    // Access element by index
    T& operator[](size_t index) {
        if (index >= size) {
            throw std::out_of_range("Index out of range");
        }
        return data[index];
    }

    // Const version for read-only access
    const T& operator[](size_t index) const {
        if (index >= size) {
            throw std::out_of_range("Index out of range");
        }
        return data[index];
    }

    // Get the size of the vector
    size_t get_size() const {
        return size;
    }

    // Get the capacity of the vector
    size_t get_capacity() const {
        return capacity;
    }

    // Check if the vector is empty
    bool is_empty() const {
        return size == 0;
    }

    // Clear the vector
    void clear() {
        size = 0;
    }
};

int main() {
    // Test with integers
    Vector<int> intVector;
    intVector.push_back(10);
    intVector.push_back(20);
    intVector.push_back(30);

    std::cout << "Integer vector size: " << intVector.get_size() << std::endl;
    for (size_t i = 0; i < intVector.get_size(); ++i) {
        std::cout << intVector[i] << " ";
    }
    std::cout << std::endl;

    // Test with strings
    Vector<std::string> strVector;
    strVector.push_back("Hello");
    strVector.push_back("World");

    std::cout << "String vector size: " << strVector.get_size() << std::endl;
    for (size_t i = 0; i < strVector.get_size(); ++i) {
        std::cout << strVector[i] << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

**Output:**

```
Integer vector size: 3
10 20 30
String vector size: 2
Hello World
```

> **Vector `push_back` average case TC → O(1)** (amortized — the occasional doubling copy is spread over many pushes).
> *(Add `#include <string>` for `std::string` on stricter compilers.)*

![Vector push_back / resize — dry run](images/03-vector-resize-dryrun.svg)

---

## Sequential containers (linear data structures)

| Data structure | STL container |
|---|---|
| Array | `array` |
| Dynamic Array | `vector` |
| Doubly L.L. | `list` |
| Singly Linked List | `forward_list` |
| Double Ended Queue | `deque` |

### Array
- Fixed size
- Collection of **homogeneous** data elements.
- Random access.

> **Only Array is a fixed-size container, but all (other) containers are variable size.**

### Vector
- Dynamic Array
- Variable size
- Homogeneous elements.
- Random access.

> **We need not worry about size — it is internally managed.**

### list
- Doubly linked list d.s.
- Variable size
- Homo.
- Insert anywhere
- **Bidirectional access**

### forward_list
- Singly l.l. d.s.
- Variable size
- Homo.
- Insert anywhere
- **Forward seq. access** → **no bidirectional access**

### Double Ended Queue
- deque d.s.
- Variable size
- Insertion is possible at both ends.
- Random access

> **These are all sequential containers!!**

## Container adaptors

> **Iterators don't work on adaptors** — we can't use iterators with them!! In these, all elements can't be accessed at once — like in a stack, you can't access from top to bottom like that!!

### ① stack
- Var. size
- Homo.
- Insert at one end
- Can access only the last inserted element

### queue
- Var. size
- Homo.
- Insert at one end
- Access the first inserted element

### priority_queue
- Var. size
- Homo.
- Key access — data itself is key.

> **These are implemented using sequential containers → container adaptors.**

## Associative containers → implemented using trees

### set
- **BST**
- Var. size
- Homo.
- Keyed access — data
- Can access in sorted way
- **Duplicate data is not allowed**

### Multiset
- BST
- ★★ **Duplicates are allowed**
- Var. size
- Homo.
- Key is data itself.
- Sorted way.

> **All these have search, insert, delete in O(log n) time.**

### Map
- **Bal. search tree (RBT → Red Black Tree)** — a balanced BST
- Var. size
- Homo.
- Key → separate
- Can access in sorted order
- **Duplicate keys not allowed**

### Multimap
- Same as map (✓ all points) → but **duplicate keys allowed**.

## Unordered associative containers

1. `unordered_set`
2. `unordered_multiset`
3. `unordered_map`
4. `unordered_multimap`

- A **hash table** is used to implement these!!
- **Search, insert, delete in O(1) time** *(on average)*.

> Use **`#include <bits/stdc++.h>`** — it includes all STL, algos etc. needed for **CP**.

---

## `std::array` methods

| Array methods | Iterators |
|---|---|
| `at(index)` | `begin()`, `end()` |
| `back()` : last element ref. | `rbegin()`, `rend()` |
| `empty()` : true if array is empty. | `cbegin()`, `cend()` |
| `front()` : first element ref. | `crbegin()`, `crend()` |
| `max_size()` | |

Let's see code:

```cpp
#include <iostream>
#include <array>

using namespace std;

int main() {
    // Declare an array of size 5
    array<int, 5> arr = {1, 2, 3, 4, 5};

    // Access elements
    cout << "Element at index 0: " << arr[0] << endl;
    cout << "Element at index 3: " << arr.at(3) << endl;

    // Size of array
    cout << "Size of array: " << arr.size() << endl;

    // Looping through array using range-based for loop
    cout << "Array elements: ";
    for (const auto& elem : arr) {
        cout << elem << " ";
    }
    cout << endl;

    // Using iterator
    cout << "First element using iterator: " << *arr.begin() << endl;

    return 0;
}
```

**Output:**

```
Element at index 0: 1
Element at index 3: 4
Size of array: 5
Array elements: 1 2 3 4 5
First element using iterator: 1
```

> The rest of the functions we will see in the **code files!!** The rest of the lectures (33 to 37) only have those.
