# Copy Constructor, Destructor, Shallow & Deep Copy

> Topics: When constructors are invoked · Compiler-provided constructors · Copy constructor · Shallow vs deep copy (C++ & Java) · Destructor · Memory leak · `this` pointer

---

# Copy Constructor

★★ **Whenever some object is created, some constructor is always invoked.**

```cpp
int x;            // → garbage
complex c1;       // → garbage   →  calls complex() { }
complex c4 = c3;  // → calls the copy constructor
int x = 2;
```

- `complex c4 = c3;` → when `c4` is created using `c3`, then **c4's copy constructor is called**.
- `c3` is of `complex` type → it calls the copy constructor of `c4`, as `c4` needs to be **newly created**, so its constructor will be called!!

## Constructors provided by the compiler ★★

If there is **no constructor** in a class, then **2 types of constructor are provided by the COMPILER**:

- a) **Default constructor** → 0 arg & empty body → `complex() { }`
- b) **Copy constructor**

**Copy constructor:** If there is **at least one ctor** in the class, then the compiler will **not** provide the **default** constructor.

- \* If you write a **copy ctor** in the class ⇒ the compiler will **not provide any** constructor.

> **Important:** *If you provide any constructor, then you'll have to make the copy constructor too; and if the copy constructor is made, then you'll have to make the other constructors too!!*
>
> ⚠ *Precise rule:* writing **any** constructor removes only the free **default** constructor. The compiler **still gives a copy constructor** unless you write your own. (So after writing `complex(int, int)` you can still do `complex c2 = c1;` — but `complex c3;` stops compiling.)

![Which constructors does the compiler provide?](images/07-compiler-provided-ctors.svg)

## Calling the copy constructor

```cpp
complex c1(3, 4);     // → ctor   complex(int x, int y) { real = x; imag = y; }
complex c2 = c1;      // → ctor with 1 arg of type complex  = means: call the copy constructor
```

```cpp
complex() {
    real = 0;
    imag = 0;
}
complex(int x, int y)
{
    real = x;
    imag = y;
}
complex(complex &t)          // ← called (copy constructor)
{
    real = t.real;
    imag = t.imag;
}

main() {
    complex c2 = c1;
}
```

| | real | imag |
|---|---|---|
| `c1` (`t`) | 20 | 30 |
| `c2` | 20 | 30 |

![Copy constructor — dry run](images/01-copy-constructor-dryrun.svg)

## Example — copy constructor that allocates its own memory

```cpp
#include <iostream>
#include <cstring>

class Person {
private:
    char* name;
    int age;

public:
    // Parameterized constructor
    Person(const char* n, int a) {
        age = a;
        // Allocate memory for name and copy the value
        name = new char[strlen(n) + 1];
        strcpy(name, n);
    }

    // Copy constructor
    Person(const Person& other) {
        age = other.age;
        // Allocate new memory for the name to avoid shallow copy
        name = new char[strlen(other.name) + 1];
        strcpy(name, other.name);
        std::cout << "Copy constructor called." << std::endl;
    }

    // Destructor to free memory
    ~Person() {
        delete[] name;
    }

    // Method to display person's details
    void display() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
};

int main() {
    // Creating an object of Person
    Person person1("Alice", 30);
    person1.display();

    // Using the copy constructor to create person2
    Person person2 = person1;
    person2.display();

    return 0;
}
```

**Output:**

```
Name: Alice, Age: 30
Copy constructor called.
Name: Alice, Age: 30
```

> If you put **`Person(Person other)`** (no `&`), the **compiler gives an error**, as the compiler also knows a constructor with the same parameter as its class means a copy constructor — and **in a copy constructor a reference has to be passed!!**
> *(Passing by value would itself need a copy → which calls the copy constructor again → infinite recursion.)*

![Person copy constructor — dry run](images/02-person-copy-dryrun.svg)

## Java

> Java does not have any (automatic) copy constructor — we need to create it **manually**!! See the code below!!

```java
class Person {
    private String name;
    private int age;

    // Regular constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Copy constructor
    public Person(Person other) {
        this.name = other.name;
        this.age = other.age;
    }

    public void display() {
        System.out.println("Name: " + name + ", Age: " + age);
    }

    public static void main(String[] args) {
        // Creating an object
        Person p1 = new Person("Alice", 30);

        // Using the copy constructor to create a new object based on p1
        Person p2 = new Person(p1);

        p1.display();
        p2.display();
    }
}
```

---

# Shallow Copy vs Deep Copy

**Shallow copy** and **deep copy** are two methods of copying objects, particularly in programming languages like C++ or Python. They differ in how they handle the duplication of objects and their associated data, especially if the objects involve pointers or references to other resources.

## 1. Shallow Copy

A **shallow copy** creates a new object, but it copies only the **values of the object's attributes**. If the attributes are pointers or references to dynamic resources (e.g., memory allocated on the heap), the shallow copy will only copy the pointer itself, not the actual resource. Both the original object and the copied object will share the same resource.

**Characteristics:**
- Copies the values of all attributes **as-is**.
- For primitive data types (e.g., `int`, `float`), this works fine.
- For pointers or references, both objects point to the same underlying memory.

**Issues:**
- Modifying the shared resource through one object affects the other.
- Potential for **double deletion** when both objects try to delete the shared resource in their destructors.

**Example in C++:**

```cpp
class Shallow {
public:
    int* data;
    Shallow(int value) {
        data = new int(value);
    }
    ~Shallow() {
        delete data;  // Deletes the resource
    }
};

int main() {
    Shallow obj1(10);
    Shallow obj2 = obj1;  // Default shallow copy

    // Both obj1.data and obj2.data point to the same memory!
    *obj2.data = 20;

    // obj1.data also changes because obj1 and obj2 share the same memory
    return 0;  // Destructor called twice, leading to double deletion
}
```

**Output:**

```
free(): double free detected in tcache 2
Aborted
=== Code Exited With Errors ===
```

## 2. Deep Copy

A **deep copy** creates a new object and also **allocates new memory for dynamic resources**. The values of the original object's attributes are duplicated, and new copies of any dynamic resources are created. This ensures that the copied object does not share any memory or references with the original object.

**Characteristics:**
- Duplicates not only the object but also its dynamically allocated resources.
- Each object has its own copy of the data, so they are independent of each other.

**Benefits:**
- Changes to one object do not affect the other.
- Avoids issues like double deletion or shared state.

**Example in C++:**

```cpp
class Deep {
public:
    int* data;
    Deep(int value) {
        data = new int(value);
    }

    // Custom copy constructor for deep copy
    Deep(const Deep& other) {
        data = new int(*other.data);  // Allocates new memory and copies value
    }

    ~Deep() {
        delete data;  // Deletes only this object's memory
    }
};

int main() {
    Deep obj1(10);
    Deep obj2 = obj1;  // Calls custom deep copy constructor

    *obj2.data = 20;

    // obj1.data and obj2.data are now independent
    return 0;  // Destructor called for each object, safely deleting their own
}
```

> A **shallow** copy constructor would look like: `this->data = other.data;`

![Shallow vs deep copy — dry run](images/03-shallow-vs-deep-dryrun.svg)

## Key Differences

| Feature | Shallow Copy | Deep Copy |
|---|---|---|
| Memory Allocation | Copies pointers/references, not data. | Allocates new memory for the copied data. |
| Shared Resource | Yes. Both objects share the same resource. | No. Each object has its own resource. |
| Performance | Faster (no duplication of resources). | Slower (needs to duplicate resources) |
| Use Case | Works for simple objects without pointers. | Necessary for objects with dynamic memory. |

## Conclusion

- Use **shallow copy** for simple objects or when shared state is acceptable.
- Use **deep copy** when dealing with dynamic memory or when you need independent objects.
- In modern C++, **smart pointers** (`std::shared_ptr` or `std::unique_ptr`) often eliminate the need for explicit deep or shallow copying by automating resource management.

---

## Java deep & shallow copy concept

### 1. Shallow Copy in Java

In a shallow copy, the fields of the object are copied **as-is**. If the field is a primitive type (e.g., `int`, `double`), its value is copied. If the field is a reference to another object, the reference is copied, not the actual object. As a result, both objects share the same underlying object for that field.

```java
class ShallowCopyExample implements Cloneable {
    int value;
    int[] array;

    // Constructor
    ShallowCopyExample(int value, int[] array) {
        this.value = value;
        this.array = array;
    }

    // Overriding clone() to perform shallow copy
    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone(); // Default shallow copy
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        int[] arr = {1, 2, 3};
        ShallowCopyExample original = new ShallowCopyExample(10, arr);
        ShallowCopyExample shallowCopy = (ShallowCopyExample) original.clone();

        // Modify the array in the copied object
        shallowCopy.array[0] = 99;

        System.out.println("Original array: " + original.array[0]); // Outputs 99
        System.out.println("Copied array: " + shallowCopy.array[0]); // Outputs 99
    }
}
```

**Explanation:**
- Both `original` and `shallowCopy` share the same `array` object. *(But they are different objects!!)*
- Changes in `shallowCopy.array` affect `original.array` because only the reference to the array was copied.

### 2. Deep Copy in Java

In a deep copy, the fields of the object are fully duplicated. If a field is a reference to another object, a **new instance of that object is created** and assigned to the copied object. This ensures complete independence between the original and the copied object.

**Example:**

```java
class DeepCopyExample implements Cloneable {
    int value;
    int[] array;

    // Constructor
    DeepCopyExample(int value, int[] array) {
        this.value = value;
        this.array = array;
    }

    // Overriding clone() to perform deep copy
    @Override
    protected Object clone() throws CloneNotSupportedException {
        DeepCopyExample copied = (DeepCopyExample) super.clone();
        // Create a new copy of the array
        copied.array = this.array.clone();
        return copied;
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        int[] arr = {1, 2, 3};
        DeepCopyExample original = new DeepCopyExample(10, arr);
        DeepCopyExample deepCopy = (DeepCopyExample) original.clone();

        // Modify the array in the copied object
        deepCopy.array[0] = 99;

        System.out.println("Original array: " + original.array[0]); // Outputs 1
        System.out.println("Copied array: " + deepCopy.array[0]); // Outputs 99
    }
}
```

> `super.clone()` → the copied object is new, but its attributes are a shallow copy. `this.array.clone()` → then that (array) is also copied.

**Explanation:**
- `deepCopy.array` is a new instance of the array, so modifying it does not affect `original.array`.
- This ensures that the two objects are independent.

![Java clone — shallow vs deep — dry run](images/04-java-clone-dryrun.svg)

### Key Differences in Java

| Feature | Shallow Copy | Deep Copy |
|---|---|---|
| Primitive Fields | Copied directly. | Copied directly. |
| Reference Fields | Only the reference is copied. | A new object is created and copied. |
| Independence | Objects share some internal references. | Completely independent objects. |
| Performance | Faster (no duplication of nested objects). | Slower (nested objects are duplicated). |

---

# Destructor ★★

1. Just like a ctor, a **dtor** is also a **special member** of a class.
2. The name is the **same as the class name, preceded by a tilde** (`~`) → `~complex() { ... }`
3. **No return type.**
4. It **does not take any arg.**
5. **Overloading is not possible** → so there is **only 1 destructor in a class**.
6. **Instance member** & can **never be static**.
7. **Automatically invoked** → **just before the object is going to be destroyed!!**
8. The destructor is used to **free the resources!!**

## Why we need it — heap memory

```c
int *p = malloc(...);
```

1. The heap block ⇒ has **no name**.
2. To de-allocate ⇒ use `free`.

```c
void dealloc() {
    free(p);
}
```

When object `x` (with `int n` and `int *p`) is destroyed, `p` is gone — but the heap block it pointed to is not freed automatically.

> → In C++ we use **`delete`** to delete any heap value (i.e. created using the `new` keyword).

- The destructor needs to be called **explicitly** (i.e. you must `delete` the object) when we create the object **dynamically using the `new` keyword**!!
- If we don't delete, then the memory stays allocated in the heap, but the **pointer that pointed to it is gone as soon as its scope ends**!! So we need to delete & free that heap location!!
- If not deleted: the problem in which **heap memory is allocated but no pointer is pointing to it** is called **Memory Leakage**!!

![Memory leak — dry run](images/05-memory-leak-dryrun.svg)

---

# `this` pointer example

```cpp
#include <iostream>
using namespace std;

class MyClass {
private:
    int value;

public:
    // Constructor to initialize the value
    MyClass(int value) {
        this->value = value;  // Using 'this' pointer to refer to the instance variable
    }

    // Member function to display the value
    void display() {
        cout << "Value: " << this->value << endl;  // 'this' refers to the current object
    }

    // Member function to return the address of the current object
    void showAddress() {
        cout << "Address of the current object: " << this << endl;
    }

    // Function to compare two objects using the 'this' pointer
    bool isEqual(MyClass& other) {
        return this->value == other.value;  // Compare the value of the current object and the other object
    }
};

int main() {
    MyClass obj1(10);
    MyClass obj2(20);

    obj1.display();  // Output: Value: 10
    obj2.display();  // Output: Value: 20

    obj1.showAddress();  // Display the address of obj1
    obj2.showAddress();  // Display the address of obj2

    // Check if two objects are equal
    if (obj1.isEqual(obj2)) {
        cout << "Objects are equal!" << endl;
    } else {
        cout << "Objects are not equal!" << endl;
    }

    return 0;
}
```

> In `isEqual`, `this` points to the **caller object**, and `obj1` is the caller, so **`this` points to obj1**.

**Output:** ★ very important

```
Value: 10
Value: 20
Address of the current object: 0x7ffca716d6fc
Address of the current object: 0x7ffca716d6f8
Objects are not equal!
```

![this pointer — dry run](images/06-this-pointer-dryrun.svg)

> **If you provide any constructor (whether copy or not), the default constructor will not be provided by the compiler!!**
