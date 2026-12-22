# Constructor & Destructor

> Topics: Accessing private static members · Constructor (default, parameterized, `this`) · Destructor · Stack vs heap objects · `NULL` vs `nullptr` · Linked list in C++ (`Node*&`)

---

## Accessing a private static variable

```cpp
class Product {
private:
    static int s;
};
int main() {
    Product p1;
    cout << Product::s;    // ✗ s is private → can't be accessed directly outside the class (also private)
}
```

> `s` is private — **how to access it??**

```cpp
class Product {
private:
    static int s;
};
void main() {
    Product p1;
    p1.getstatic();
}
```

> Is it object specific? **No** → so the function will also be **static**!!

### One way is to use static getters & setters

```cpp
#include <iostream>
using namespace std;
class MyClass {
private:
    static int privateStaticVar;

public:
    // Getter method to access the private static variable
    static int getPrivateStaticVar() {
        return privateStaticVar;
    }

    // Setter method to modify the private static variable
    static void setPrivateStaticVar(int value) {
        privateStaticVar = value;
    }
};

// Definition of the static variable
int MyClass::privateStaticVar = 10;

int main() {
    // Access private static variable through getter
    cout << "Private Static Var: " << MyClass::getPrivateStaticVar() << endl;

    // Modify private static variable through setter
    MyClass::setPrivateStaticVar(42);
    cout << "Modified Private Static Var: " << MyClass::getPrivateStaticVar()
        << endl;

    return 0;
}
```

**Output:**

```
Private Static Var: 10
Modified Private Static Var: 42
```

> We put the setter & getter of `privateStaticVar` as **static**, as they use only the static variable and no other (instance) variable — so we can use static.

---

# Constructor

1. A constructor is a **special member** that seems like a member function, but it is not. *(not a member function)*
2. The **name** of the constructor is **the same as the class name**.
3. **No return type.**
4. A constructor is **invoked automatically / implicitly upon instantiation**.
5. A constructor is an **instance member** and it can **never be static**. *(not an instance member function)*
6. Handles the **initialization problem**.
7. ★★ With a constructor, **initialization becomes part of instantiation**.
8. Just like function overloading, **constructors can also be overloaded**.

> Even when we create `Product p1, p2;` → the Product constructor is also called **2 times**, to create (initialize) p1 & p2.

## Why a constructor? (Stack example)

**In C:**

```c
struct stack {
    int Top;
    int data[10];
};
int main() {
    struct stack s;
    s.Top = -1;        // no security — anyone can change Top
    ...
}
```

> This `s.Top = -1` should be initialized in the constructor!

**In C++:**

```cpp
struct stack {
private:
    int Top;
    int data[10];
public:
    int Top() { ... }
    void push(int x) { ... }
    int Pop() { ... }
    void initialize() {     // → initialization
        Top = -1;
    }
};

void main() {
    stack s;               // → instantiation
    s.initialize();        // ✓
}
```

> **With a constructor, initialization becomes part of instantiation!!**
> *The constructor makes initialization a part of instantiation!!*
>
> ⚠ In real code, the variable `Top` and the function `Top()` can't share a name — rename one (e.g. `int top;` and `int peek()`).

![Constructor — initialization becomes part of instantiation](images/01-constructor-init-dryrun.svg)

## Default & parameterized constructor + `this` pointer

```cpp
#include <iostream>
#include <string>
using namespace std;

class Date {
  int day;
  int month;
  int year;

  public:
  // Default constructor
  Date(){
    // We must define the default values for day, month, and year
    day = 0;
    month = 0;
    year = 0;
  }

  // Parameterized constructor
  Date(int day, int month, int year){
    // Using this pointer
    this->day = day;
    this->month = month;
    this->year = year;
  }

  // A simple print function
  void printDate(){
    cout << "Date: " << day << "/" << month << "/" << year << endl;
  }
};

int main(){
  // Call the Date constructor to create its object;

  Date d(1, 8, 2018); // Object created with specified values!
  d.printDate();
}
```

**Output:** `Date: 1/8/2018`

### `this` Pointer

The `this` pointer points to the calling object itself. We can use `this` pointer to access a data member of the calling object. The expression `this->memberName` specifies that we are accessing the `memberName`.

> **Note:** Since `this` is a pointer, we use the `->` operator to access members instead of `.`.

![Parameterized constructor and this — dry run](images/02-date-constructor-dryrun.svg)

---

# Destructor

## What is a Destructor?

A **destructor** is the opposite of a constructor. It is called when the object of a class is **no longer in use**. The object is destroyed and the memory it occupied is now free for future use.

C++ does not have transparent garbage collection like Java. Hence, in order to efficiently free memory, we must specify our own destructor for a class.

In this destructor, we can specify the additional operations which need to be performed when a class object is deleted.

A class destructor can be created in a similar way to the constructor, except that the destructor is preceded by the `~` keyword.

## Explicit Garbage Collection

A small degree of garbage collection can be easily achieved through smart pointers. A smart pointer, the `shared_ptr` in particular, keeps a reference count for the object it points. When the counter comes down to `0`, the object is deleted.

It's time to make a destructor and see how it behaves.

> **A constructor does not create the object — it is used to initialize an object!!** So the object is **created even before the constructor is called!!**

## Collector class

```cpp
#include <iostream>
using namespace std;

class Collector {
  int * list;
  int size;
  int capacity;
  public:
  Collector(){
    list = nullptr;
    size = 0;
    capacity = 0;
  }

  Collector(int cap){
    capacity = cap;
    size = 0;
    list = new int[capacity];
  }

  bool append(int v){
    if (size < capacity) {
      list [ size++ ] = v;
      return true;
    }
    return false;
  }

  // A simple print function
  void dump(){
    for(int i = 0 ; i < size ; i++) {
      cout << list[i] << " ";
    }
    cout << endl;
  }

  ~Collector(){                 // ← Destructor
    cout << "Deleting the object " << endl;
    if (capacity > 0)
      delete[] list;
  }
};

int main(){
  Collector c(10);
  for (int i = 0 ; i < 15 ; i++){
    cout << c.append(i) << endl;
  }
}
```

**Output:**

```
1
1
1
1
1
1
1
1
1
1
0
0
0
0
0
Deleting the object
```

- The first **10 are 1s** (there is space), the last **5 are 0s** (full).
- **Here the destructor is called automatically!!** See — as no `new` keyword is used (it's a stack object).

![Collector — constructor, append, destructor — dry run](images/03-collector-destructor-dryrun.svg)

## Stack objects vs heap objects

- **For stack objects**, C++ automatically cleans them up when they go out of scope, and you don't need `delete`.
- **For heap objects**, C++ does not know when they are no longer needed. Since they persist beyond the scope in which they were created, **you must manually delete them using `delete`** to prevent memory leaks.

The `delete` keyword is required for **heap-allocated objects** because **C++ does not have garbage collection** like Java. It relies on the programmer to manage memory effectively.

```cpp
int main(){
  Collector *c;
  c = new Collector(10);
  for (int i = 0 ; i < 15 ; i++){
    cout << c->append(i) << endl;
  }
  delete c;
  cout << "Exiting program" << endl;
}
```

**Output:** (1 × 10, 0 × 5, then)

```
Deleting the object
Exiting program
```

If we delete line 56 (`delete c;`) then:

```cpp
int main(){
  Collector *c;
  c = new Collector(10);
  for (int i = 0 ; i < 15 ; i++){
    cout << c->append(i) << endl;
  }
  //delete c;
  cout << "Exiting program" << endl;
}
```

**Output:** (1 × 10, 0 × 5, then)

```
Exiting program
```

> See — **no destructor is called**, as we don't delete.

### Explicitly

- **Manual (Heap) Memory:** When you create objects on the **heap** using `new`, they are **not automatically cleaned up** when they go out of scope. This is because the object is allocated on the heap (dynamic memory), which is not tied to the function or scope where the object was created.
  - In this case, **you must manually delete** the object to free up that memory.

```cpp
Collector* c = new Collector(10);  // Heap object, no automatic cleanup
delete c;  // You must explicitly delete it to free memory
```

If you don't call `delete`, you will have a **memory leak**, because the object remains in memory even though you're no longer using it.

![Stack vs heap objects — dry run](images/04-stack-vs-heap-dryrun.svg)

---

# `NULL` vs `nullptr`

### 1. Type

- `NULL`:
  - `NULL` is typically defined as `0` (or `((void*)0)` in some older compilers).
  - Since it is defined as `0`, it is an integer constant, and it can be used to initialize pointers but can lead to ambiguities in certain cases due to its integer nature.
- `nullptr`:
  - `nullptr` is a keyword introduced in **C++11**.
  - It is a literal that represents a null pointer of a specific type. It has its own type, `std::nullptr_t`, which makes it type-safe and resolves the ambiguity that `NULL` can cause.

### 2. Ambiguity

- `NULL`:
  - Since `NULL` is just an integer constant (`0`), it can sometimes cause issues in overloaded functions or function templates, where `0` could be interpreted as an integer or as a null pointer, leading to ambiguity.
- `nullptr`:
  - `nullptr` eliminates this ambiguity because it can only be used as a pointer type, so it cannot be interpreted as an integer.

### 3. Type Safety

- `NULL`:
  - `NULL` is just an integer (`0`), which means it doesn't have strict type checking when used in some situations, leading to potential mistakes.
- `nullptr`:
  - `nullptr` is type-safe and can only be assigned to pointers, ensuring no type mismatch.

### 4. Use Cases

- `NULL`:
  - Historically used in C and pre-C++11 code to represent null pointers.
- `nullptr`:
  - Preferred in modern C++ (C++11 and beyond) for null pointer representation due to its type-safety and clearer intent.

### With `NULL`

```cpp
// Online C++ compiler to run C++ program online
#include <iostream>

using namespace std;

void foo(int x) { cout << "Called foo with int: " << x << endl; }
void foo(char* x) { cout << "Called foo with pointer: " << x << endl; }

int main() {
    foo(NULL);  // Ambiguity: Can be interpreted as integer or pointer
    return 0;
}
```

**Output:**

```
ERROR!
main.cpp: In function 'int main()':
main.cpp:10:8: error: call of overloaded 'foo(NULL)' is ambiguous
   10 |     foo(NULL);  // Ambiguity: Can be interpreted as integer or pointer
note: candidate: 'void foo(int)'
note: candidate: 'void foo(char*)'
=== Code Exited With Errors ===
```

### With `nullptr`

```cpp
int main() {
    foo(nullptr);  // Ambiguity: Can be interpreted as integer or pointer
    return 0;
}
```

**Output:**

```
Called foo with pointer:
=== Code Execution Successful ===
```

> With `nullptr`, **only the pointer-version function is called** here.

![NULL vs nullptr](images/08-null-vs-nullptr.svg)

### Summary of Differences

| Feature | `NULL` | `nullptr` |
|---|---|---|
| Type | Integer constant (`0`) | Type-safe pointer literal (`std::nullptr_t`) |
| Introduced in | C/C++ (pre-C++11) | C++11 |
| Ambiguity | Can cause ambiguity in function overloading | No ambiguity, resolves correctly in overloaded functions |
| Type Safety | Not type-safe | Type-safe, specifically for pointers |
| Use Case | Historically used for null pointers | Preferred for modern C++ code |

---

# A simple linked list program in C++

```cpp
#include <iostream>
using namespace std;

// Define the structure for the linked list node
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}  // Constructor for easy node creation
};

// Function to find the middle element of the linked list
Node* findMiddle(Node* head) {
    if (head == nullptr) return nullptr;  // Empty list has no middle

    Node* slow = head;  // Slow pointer will move one step at a time
    Node* fast = head;  // Fast pointer will move two steps at a time

    // Traverse the list with slow and fast pointers
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;        // Move slow pointer one step
        fast = fast->next->next;  // Move fast pointer two steps
    }

    return slow;  // Slow pointer will be at the middle when fast reaches the end
}

// Function to append a new node at the end of the linked list
void append(Node*& head, int data) {      // ← see this line
    Node* newNode = new Node(data);
    if (head == nullptr) {
        head = newNode;
        return;
    }
    Node* temp = head;
    while (temp->next != nullptr) {
        temp = temp->next;
    }
    temp->next = newNode;
}

// Function to print the linked list
void printList(Node* head) {
    Node* temp = head;
    while (temp != nullptr) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL" << endl;
}

int main() {
    Node* head = nullptr;

    // Append some nodes to the linked list
    append(head, 1);
    append(head, 2);
    append(head, 3);
    append(head, 4);
    append(head, 5);

    cout << "Linked List: ";
    printList(head);

    Node* middle = findMiddle(head);
    if (middle != nullptr) {
        cout << "Middle Element: " << middle->data << endl;
    } else {
        cout << "The list is empty." << endl;
    }

    return 0;
}
```

With `Node*& head`, the output is:

```
Linked List: 1 -> 2 -> 3 -> 4 -> 5 -> NULL
Middle Element: 3
```

![findMiddle — dry run](images/06-find-middle-dryrun.svg)

## Why is `Node*& head` the parameter??

**Why is it necessary?** The reason for using a reference to the pointer (`Node*& head`) is that when we append a new node to an empty linked list, the `head` pointer itself may need to be modified. If you just pass `Node* head` (by value, as a normal pointer), any modification to `head` inside the function will not affect the original `head` in the calling code.

If we pass only `Node* head`, the output is:

```
Linked List: NULL
The list is empty.
```

> If we pass only `Node* head`, then **a copy is sent**, so **no modification is made to the LL**.

### Case 1: Without Passing by Reference (`Node* head`)

```cpp
void append(Node* head, int data) {
    Node* newNode = new Node(data);
    if (head == nullptr) {
        head = newNode; // Modifies the local 'head' pointer, not the original
        return;
    }
    // More code...
}

int main() {
    Node* head = nullptr;
    append(head, 10); // 'head' remains nullptr because it's passed by value
    // The linked list is not modified in main
}
```

### Case 2: With Passing by Reference (`Node*& head`)

```cpp
void append(Node*& head, int data) {
    Node* newNode = new Node(data);
    if (head == nullptr) {
        head = newNode; // Modifies the original 'head' pointer passed from main
        return;
    }
    // More code...
}

int main() {
    Node* head = nullptr;
    append(head, 10); // 'head' is modified by append
    cout << head->data << endl; // Prints 10, because 'head' was updated
}
```

![append with Node* vs Node*& — dry run](images/05-append-reference-dryrun.svg)

## Ex: Reverse a linked list

**Returning the new head:**

```cpp
// Function to reverse the linked list
Node* reverseList(Node* head) {
    Node* prev = nullptr;
    Node* current = head;
    Node* next = nullptr;

    // Traverse the list and reverse the links
    while (current != nullptr) {
        next = current->next;  // Store the next node
        current->next = prev;  // Reverse the current node's pointer
        prev = current;        // Move prev and current one step forward
        current = next;
    }

    return prev;  // prev will be the new head of the reversed list
}
```

**Modifying the head directly (`Node*&`):**

```cpp
// Function to reverse the linked list (modifies the head directly)
void reverseList(Node*& head) {
    Node* prev = nullptr;
    Node* current = head;
    Node* next = nullptr;

    // Traverse the list and reverse the links
    while (current != nullptr) {
        next = current->next;  // Store the next node
        current->next = prev;  // Reverse the current node's pointer
        prev = current;        // Move prev and current one step forward
        current = next;
    }

    head = prev;  // Now, prev is the new head of the reversed list
}
```

![reverseList — dry run](images/07-reverse-list-dryrun.svg)
