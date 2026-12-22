# Object Creation & Manager Functions (Yashavant Kanetkar)

> Topics: Problems in dynamic object creation (memory leak, dangling pointer) · `new` / `delete` · 2 ways to create objects · Manager functions & Rule of 5 · Why define a destructor · `new` / `delete` rules · Shallow vs deep copy · Copy ctor & copy `=` · lvalue / rvalue & their references · Move ctor & move `=` · Why move

---

## Problems in dynamic object creation

```cpp
fun( )
{
    int  *p ;   float *q ;
    Emp  *r ;  Complex *s ;
    p = new  int  ;
    q = new  float ;
    r = new  Emp ;
    s = new Complex ;
    delete p ;  delete q ;   p = nullptr  ;  q = nullptr ;     // solution
    delete r ;  delete s ;   r = nullptr ;   s = nullptr ;     // solution
}
```

- **Memory leak** → object alive, pointer dead
- **Dangling pointer** → object dead, pointer alive

Stack: `p = 400`, `q = 500`, `r = 600`, `s = 700` → after `delete`, the heap objects at 400–700 are gone (✗), but `p, q, r, s` still hold those addresses → **dangling pointers**.

`delete p` → does **not** mean `p` is deleted; it means **whatever it is pointing to** is deleted!! That means the address pointed to by `p` is vacated!!

After deleting, the unnamed heap object is gone, but `p, q, r, s` are still pointing to the same location, so we should set them to `nullptr`!! A dangling pointer = object deleted but pointer alive; that happens when we do not put `nullptr` in `p, q, r, s` — then `p, q, r, s` will be **dangling pointers**!!

See: memory leak = object alive, pointer dead!! Memory is allocated but never freed, and there's no pointer left to access it.

```cpp
#include <iostream>

void leakMemory() {
    int* ptr = new int[100];  // Memory allocated
    // forgot to delete ptr
}

int main() {
    for (int i = 0; i < 1000; ++i) {
        leakMemory();  // Called repeatedly, leaking memory each time
    }

    std::cout << "Done\n";
    return 0;
}
```

Dangling pointer → a pointer still exists, but the memory it points to is deleted or freed.

```cpp
int* danglingPointer() {
    int* ptr = new int(10);
    delete ptr;        // Memory freed
    return ptr;        // Returning a dangling pointer!
}

int main() {
    int* p = danglingPointer();
    *p = 5; // ❌ undefined behavior: accessing freed memory
}
```

❌ Problem:
- Pointer refers to invalid memory.
- Accessing it causes undefined behavior, crashes, or corruption.

Sol → set pointers to `nullptr` after deletion.

![Memory leak vs dangling pointer — dry run](images/01-leak-vs-dangling-dryrun.svg)

## Operator `new` and `delete`

- **new**
  - Allocates memory for an object on the heap dynamically
  - Calls the constructor
  - Returns an appropriate pointer → `int *p ; p = new int ;` · `float *q ; q = new float ;`
- **delete**
  - Calls the destructor
  - Deallocates memory for the object on the heap dynamically
  - `delete p` → deletes the object, not `p`
- **Death**
  - Objects on the heap die on using `delete`
  - `p, q, r, s` die when the function ends

> With `malloc()` in C there is no guarantee that a constructor is called, but with `new` the constructor is **always** called!!
> With `malloc()` the return type is `void *`, so we need to typecast it to the appropriate pointer, but with `new` there's no need to typecast!!
> Likewise, `delete` calls the destructor but `free` will not call the destructor!!
> Remember: `delete` frees the object, but the address in the pointer is still the same — after `delete` set that pointer to `nullptr` to avoid a **dangling pointer**!!

## 2 ways to create objects

```cpp
class  Shape
{
    private :
        int  i, j ;
    public :
        Shape( )
        {
            i = 0 ;  j = 0 ;
        }
        void display( )
        {
            cout << i << j ;
        }
} ;
int main( )
{
    Shape  p ;              // p: i = 0, j = 0
    p.display( ) ;

    Shape  *q ;
    q = new Shape ;         // nameless object at 500, q = 500
    q -> display( ) ;
    delete q ;
    q = nullptr ;
}
```

- `p`, `q` are created on the stack
- The nameless object is created in the heap

> `p` is created on the stack and the object `q` points to is in the heap!!

### Imp — Create, use, destroy…

| | Statically | Dynamically |
|---|---|---|
| Create | Define | `new` |
| Use | Using `.` | Using `->` |
| Destroy | Let it die | `delete` |
| Example | `Sample s ;` `s.display( ) ;` | `p = new Sample( ) ;` `p->display( ) ;` `delete p ;` `p = nullptr ;` |

> Static ones are deleted as soon as they go out of scope — no need for explicit deletion. But when we use `new`, we need to delete it explicitly!!

---

## Manager functions

- **Manager functions**
  - Every C++ class contains a ctor, dtor
  - A class may contain 4 more — need based
- **Which 4?**
  - Copy constructor function
  - Copy `=` operator function
  - Move constructor function
  - Move `=` operator function
- **Control**
  - `Sample( ) = default ;`
  - `Sample( ) = delete ;`
  - → can be done for the other 5 manager functions too.

### Compiler's manager functions

- **0-arg constructor** → empty
- **Destructor** → empty
- **Copy constructor, overloaded copy `=`** → code to copy the contents of one object into another
- **Move constructor, overloaded move `=`** → code to move the contents of one object into another
- **Rule of 5 — define 1, define all** → Dtor, Copy Ctor, Copy `=`, Move Ctor, Move `=`

🧠 Tip: Rule of Five

- Destructor → cleans up resources
- Copy Constructor → deep copy of another object
- Copy Assignment Operator → deep copy during assignment
- Move Constructor → take over resources from a temporary object
- Move Assignment Operator → move during assignment

The Rule of 5 says if you provide any one of these, you must provide the other 4 too!!

Copy assignment vs copy constructor → in copy assignment **both objects are already created** and we do `e1 = e2`; in the copy constructor one object is **not yet created** — we are creating it: `Emp e1(e2)`.

![Manager functions & Rule of 5](images/07-manager-functions.svg)

```cpp
#include <iostream>
using namespace std;

class MyArray {
    int* data;
    int size;

public:
    // Constructor
    MyArray(int s) : size(s) {
        data = new int[size];
        cout << "Constructor called\n";
    }

    // Destructor
    ~MyArray() {
        delete[] data;
        cout << "Destructor called\n";
    }

    // Copy Constructor
    MyArray(const MyArray& other) : size(other.size) {
        data = new int[size];
        for (int i = 0; i < size; ++i)
            data[i] = other.data[i];
        cout << "Copy Constructor called\n";
    }

    // Copy Assignment Operator
    MyArray& operator=(const MyArray& other) {
        if (this != &other) {
            delete[] data;  // free old memory
            size = other.size;
            data = new int[size];
            for (int i = 0; i < size; ++i)
                data[i] = other.data[i];
            cout << "Copy Assignment called\n";
        }
        return *this;
    }

    // Move Constructor
    MyArray(MyArray&& other) noexcept : size(other.size), data(other.data) {
        other.data = nullptr;
        other.size = 0;
        cout << "Move Constructor called\n";
    }

    // Move Assignment Operator
    MyArray& operator=(MyArray&& other) noexcept {
        if (this != &other) {
            delete[] data;  // free old memory
            size = other.size;
            data = other.data;
            other.data = nullptr;
            other.size = 0;
            cout << "Move Assignment called\n";
        }
        return *this;
    }
};

int main() {
    MyArray a(5);            // Constructor
    MyArray b = a;           // Copy Constructor
    MyArray c(3);
    c = a;                   // Copy Assignment

    MyArray d = move(a);  // Move Constructor
    MyArray e(10);
    e = std::move(b);          // Move Assignment
}
```

**Output:**

```
Constructor called
Copy Constructor called
Constructor called
Copy Assignment called
Move Constructor called
Constructor called
Move Assignment called
Destructor called
Destructor called
Destructor called
Destructor called
Destructor called
```

> *(Members are initialized in declaration order — `data` before `size` — so g++ warns about the init-list order in the move ctor; harmless here.)*

🚦 **Compiler decision rules**

🟩 The move constructor or move assignment is called when:
- The source is an rvalue (temporary object or explicitly `std::move()`-ed)
- The destination supports move semantics (i.e., a move constructor or assignment is defined)

🟥 The copy constructor or copy assignment is called when:
- The source is an lvalue

```cpp
MyArray a(5);         // normal constructor
MyArray b = a;        // copy constructor (a is an lvalue)
MyArray c = std::move(a);  // move constructor (a becomes rvalue)
```

- **lvalue:** something you can take the address of, i.e., it has a persistent location in memory.
- **rvalue:** a temporary value, used and then discarded. You can't take its address (unless casted).

🧠 `std::move(a)` doesn't make `a` an rvalue — it **casts** it to an rvalue reference.

🔧 So, what really happens in:

```cpp
MyArray c = std::move(a);
```

- `a` is originally an lvalue
- `std::move(a)` does not move anything by itself
- It converts (casts) `a` into an rvalue reference (`MyArray&&`), allowing the move constructor to be used

### ✅ Why it works

Even though `a` is still a named object (an lvalue), you're telling the compiler:

> "I know this variable `a` is safe to be moved from — treat it like an rvalue!"

That's why the move constructor is called here.

## Raw pointer vs move constructor

```cpp
#include <iostream>
#include <utility>
using namespace std;

class Complex {
public:
    int real, imag;

    Complex(int r, int i) : real(r), imag(i) {
        cout << "Constructed: " << real << " + " << imag << "i\n";
    }

    // Copy constructor
    Complex(const Complex& other) : real(other.real), imag(other.imag) {
        cout << "Copied: " << real << " + " << imag << "i\n";
    }

    // Move constructor
    Complex(Complex&& other) noexcept {
        real = other.real;
        imag = other.imag;
        cout << "Moved: " << real << " + " << imag << "i\n";
        other.real = 0;
        other.imag = 0;
    }

    ~Complex() {
        cout << "Destroyed: " << real << " + " << imag << "i\n";
    }

    void display() const {
        cout << real << " + " << imag << "i\n";
    }
};

int main() {
    cout << "=== Creating a ===\n";
    Complex* a = new Complex(3, 4);  // constructed

    cout << "\n=== Moving *a to *b ===\n";
    Complex* b = new Complex(std::move(*a));  // move constructor called

    cout << "\n=== Displaying both ===\n";
    cout << "*a: "; a->display();  // moved-from state
    cout << "*b: "; b->display();  // 3 + 4i

    cout << "\n=== Cleaning up ===\n";
    delete a;  // safe to delete, object is in moved-from state
    delete b;

    return 0;
}
```

**Output:**

```
=== Creating a ===
Constructed: 3 + 4i

=== Moving *a to *b ===
Moved: 3 + 4i

=== Displaying both ===
*a: 0 + 0i
*b: 3 + 4i

=== Cleaning up ===
Destroyed: 0 + 0i
Destroyed: 3 + 4i


=== Code Execution Successful ===
```

```cpp
#include <iostream>
#include <utility>
using namespace std;

class Complex {
public:
    int real, imag;

    Complex(int r, int i) : real(r), imag(i) {
        cout << "Constructed: " << real << " + " << imag << "i\n";
    }

    // Copy constructor
    Complex(const Complex& other) : real(other.real), imag(other.imag) {
        cout << "Copied: " << real << " + " << imag << "i\n";
    }

    // Move constructor
    Complex(Complex&& other) noexcept {
        real = other.real;
        imag = other.imag;
        cout << "Moved: " << real << " + " << imag << "i\n";
        other.real = 0;
        other.imag = 0;
    }

    ~Complex() {
        cout << "Destroyed: " << real << " + " << imag << "i\n";
    }

    void display() const {
        cout << real << " + " << imag << "i\n";
    }
};

int main() {
    cout << "=== Creating a ===\n";
    Complex* a = new Complex(3, 4);  // constructed


    Complex* b = a;

    cout << "\n=== Displaying both ===\n";
    cout << "*a: "; a->display();
    cout << "*b: "; b->display();  // 3 + 4i

    cout << "\n=== Cleaning up ===\n";
    delete a;
    delete b;

    return 0;
}
```

**Output:**

```
=== Creating a ===
Constructed: 3 + 4i

=== Displaying both ===
*a: 3 + 4i
*b: 3 + 4i

=== Cleaning up ===
Destroyed: 3 + 4i
Destroyed: 167083 + 0i
free(): double free detected in tcache 2
Aborted


=== Code Exited With Errors ===
```

You're demonstrating a very common and dangerous mistake in C++: **double deletion of a raw pointer**.

```cpp
delete a;  // Frees the memory (calls destructor)
delete b;  // ❌ Undefined Behavior: double delete!
```

❗ What went wrong — you freed the same memory twice:
- First `delete a;` calls the destructor and releases the memory.
- Then `delete b;` attempts to destroy memory that was already freed, leading to undefined behavior — possibly a crash, memory corruption, or nothing (but it's still wrong).

---

## Why define a destructor → proper cleanup

```cpp
class  Ex
{
    private :
        int  *p ;  float  *q ;
    public :
        Ex ( int  i, float  a )          // dynamic ctor
        {
            p = new  int ;               // or: p = new int ( i ) ;
            q = new  float ;             //     q = new float ( a ) ;
            *p = i ;
            *q = a ;
        }
        ~Ex( )
        {
            delete  p ;  p = nullptr ;
            delete  q ;  q = nullptr ;
        }
} ;
void fun( )
{
    Ex  e ( 10, 5.5 ) ;
}
```

- **Without `~Ex()`**: `e` (p = 300, q = 400) dies → 10 @300 and 5.5 @400 remain → **leaked memory**.
- **With `~Ex()`**: values freed, `p`, `q` = `nullptr` → **no leak, no DP**.

> A constructor having `new` in it is called a **dynamic constructor**!! If we don't define a destructor, then `p` and `q` will be gone but the memory will still be allocated, so to deallocate memory we must write our own destructor!!
> DP here is **dangling pointer**; we need to set `p` and `q` to `nullptr` to avoid it!!

![Why define a destructor — dry run](images/02-why-destructor-dryrun.svg)

### `new` / `delete` rules

- **`new` must have a matching `delete`** → if not done, memory leak
- **`new` in ctor**
  - Define a dtor, do `delete` in it, set `nullptr`
  - If delete is not done → memory leak
  - If `nullptr` is not done → dangling pointer
- **`new [ ]` must have a matching `delete [ ]`**

```cpp
int *p = new int[ 100 ] ;          // create
p[ 0 ] = 45 ; p[ 1 ] = 35 ; ....   // use
delete [ ] p ;                     // destroy   (delete p : undefined behavior)
```

---

## Shallow copy and deep copy

### Shallow copy

```cpp
class  Ex
{
    private :
        int  *p ;   float  *q ;
    public :
        Ex ( int  i = 0, float  a = 0.0 )
        {
            p = new  int ( i ) ;
            q = new float ( a ) ;
        }
} ;

Ex  e1 ( 10, 5.5 ) ;
Ex  e2 ( e1 ) ;      // default copy ctor
Ex  e3 ;
e3 = e1 ;            // default copy =
```

- **When e1 dies** → `p` and `q` of `e2`, `e3` will dangle
- **When e2, e3 die** → double delete — undefined behaviour

> The default copy constructor does a **shallow copy**!! It just copies the addresses in `p` and `q`, not creating new objects for them!!
> Same with assignment!! *(and `e3`'s own `0` / `0.0` are lost → leak)*
> We have a dangling pointer problem if `e1` is deleted!!

![Shallow copy — dry run](images/03-shallow-copy-dryrun.svg)

### Deep copy

Same class & `main` — but each of `e1`, `e2`, `e3` has its **own** `10` and `5.5`.

- **When e1, e2, e3 die** → proper cleanup through the dtor
- **How to perform a deep copy**
  - Through a user-defined copy ctor
  - Through a user-defined copy `=` function

### Deep copy impl. — copy ctor

```cpp
class  Ex
{
    private :
        int  *p ;  float  *q ;
    public :
        Ex ( int i = 0, float a = 0.0 )
        {
            p = new int ( i ) ;
            q = new float ( a ) ;
        }
        ~ Ex( )                          // called twice
        {
            delete  p ;  p = nullptr ;
            delete  q ;  q = nullptr ;
        }
        Ex ( const Ex& z )               // XofConstXRef
        {
            p = new int ( *z.p ) ;       // * of z.p — e2's p, q get copies of e1's p, q
            q = new float ( *z.q ) ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ( e1 ) ;
}
```

### Deep copy impl. — copy `=`

```cpp
class  Ex
{
    private :
        int  *p ;  float  *q ;
    public :
        Ex ( int i = 0, float a = 0.0 )
        {
            p = new int ( i ) ;
            q = new float ( a ) ;
        }
        ~ Ex( )
        {
            delete  p ;  p = nullptr ;
            delete  q ;   q = nullptr ;
        }
        Ex&  operator = ( const Ex& z )      // &s to avoid copies; XRefofConstXRef
        {
            if ( this != &z )                // what if e2 = e2 ;
            {
                delete p ; delete q ;
                p = new int ( *z.p ) ;
                q = new float ( *z.q ) ;
            }
            return *this ;                   // for cascading — returns e2 by ref
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ;  e2 = e1 ;                  // → e2.operator = ( e1 ) ;   like c = a + b → c = a.operator + ( b ) ;
}
```

> We make `z` `const` in copy `=` (and the copy ctor) as `Ex` should not modify `z`!!
> Copy constructor syntax → **X of const X Ref**, where X is some class!!
> We first delete `p` and `q` in the copy `=` operator, as the old memory locations allocated to `p` and `q` must be freed!!
> We return by reference to avoid a copy!!

![Deep copy — dry run](images/04-deep-copy-dryrun.svg)

### Moral…

- **If an object does not contain a pointer** → use the default Dtor, Copy Ctor, Overloaded `=`
- **If an object contains a pointer** → provide Ctor, Dtor, Copy Ctor, Overloaded `=`
- **How to define manager functions**
  - Ctor: should use `new`
  - Destructor: should use `delete`, set `nullptr`
  - Copy Ctor: should perform a deep copy
  - Copy `=`: should perform a deep copy

---

## lvalue and rvalue

- **lvalue**
  - Something that has a name and persists — a variable
  - Can find its address
  - Can assign a value to it
- **rvalue**
  - A temporary value — a constant or the result of an expression
  - Cannot find its address
  - Cannot assign a value to it

```cpp
int i = 10 ;              // i → lvalue,  10 → rvalue
int j = i + 2 ;           // j → lvalue,  i + 2 → rvalue
int k = fun( ) ;          // k → lvalue,  fun( ) → rvalue
Sample s = Sample ( 10, 20 ) ;   // s → lvalue,  Sample ( 10, 20 ) → rvalue
```

> "What occurs on the left is an lvalue and on the right is an rvalue" is **wrong**!!
> The expression `(i + 2)` is an rvalue, but `i` is an lvalue, as it has an address!!

### lvalue reference and rvalue reference

```cpp
// lvalue reference
int x = 10 ;
int &a = x ;               // a is an lvalue reference — can bind only to an lvalue
int &b = 5 ;               // ┐
int &c = fun( ) ;          // ├ Error — can't bind lvalue ref to an rvalue
Sample &s = Sample( ) ;    // ┘
const int &d = 5 ;         // ┐
const int &e = fun( ) ;    // ├ Works — const lvalue ref can bind to an rvalue
const Sample &s = Sample( ) ; // ┘

// rvalue reference
int x = 10 ;
int &&a = x ;              // Error — can't bind rvalue ref to an lvalue
int &&b = 5 ;              // ┐
int &&c = fun( ) ;         // ├ Works — rvalue ref can bind to an rvalue
Sample &&s = Sample( ) ;   // ┘
```

> Single `&` → lvalue reference, double `&&` → rvalue reference!!

![lvalue / rvalue references](images/06-lvalue-rvalue.svg)

### Simple check

```cpp
#include <iostream>
using namespace std ;
void check ( int& b )
{
   cout << "lvalue" << endl ;
}
void check ( int&& b )
{
   cout << "rvalue"  << endl ;
}
int fun( )
{
   return 100 ;
}
int main( )
{
    int x = 10 ;
    check ( x ) ;          // lvalue
    check ( 10 ) ;         // rvalue
    check ( 10 + 20 ) ;    // rvalue
    check ( fun( ) ) ;     // rvalue
    return 0 ;
}
```

---

## Move constructor

```cpp
class  Ex
{
    private :
        int  *p ;  float  *q ;
    public :
        Ex ( int i = 0, float a = 0.0 )
        {
            p = new int ( i ) ;
            q = new float ( a ) ;
        }
        ~ Ex( )
        {
            delete  p ;  p = nullptr ;
            delete  q ;   q = nullptr ;
        }
        Ex ( Ex&& z )                    // XofRRef
        {
            p = z.p  ;   q = z.q ;       // copy addresses
            z.p = nullptr ; z.q = nullptr ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 = move ( e1 ) ;      // → Ex e2 = static_cast <Ex &&> e1 ;  (lv to rv ref) → Ex e2 ( e1&& )  — don't use e1
}
```

- **Copy ctor** → makes a copy
- **Move ctor** → changes ownership

> Here we need to write `move(e1)`; if we don't, it will call the copy constructor!!
> `e1` is an lvalue, but internally `e1` is cast to an rvalue reference.
> Here we don't do `new()` — we want the existing resources owned by `e1` to be owned by `e2`, so we just copy the addresses!!
> And then in `e1` we just put `nullptr`!!

![Move constructor — dry run](images/05-move-ctor-dryrun.svg)

### Overloaded move `=`

```cpp
class  Ex
{
    // ... same ctor / dtor ...
        Ex&  operator = ( Ex&& x )         // XRefOfRRef
        {
            if ( this != &x )              // what if e2 = e2 ;
            {
                p = x.p ;   q = x.q ;
                x.p = nullptr ;  x.q = nullptr ;
            }
            return *this ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ;
    e2 = move ( e1 ) ;      // → e2.operator = ( move ( e1 ) ) ;
                            // → e2.operator = ( static_cast <Ex &&> e1 ) ;  → e2.operator = ( Ex && ) ;   don't use e1
}
```

> In move assignment too we need to write `move()` to call move assignment, else it will call copy assignment!!
> Again, internally casting to an **rvalue reference** happens!! See: here the parameter receives an **rvalue ref**; in copy it's just a **reference**.
>
> ⚠ This slide version leaks: `e2`'s **own** old `p` and `q` (the `0` / `0.0` from its ctor) are overwritten without being deleted. Add `delete p ; delete q ;` before taking `x.p`, `x.q` — exactly as the `MyArray` move assignment above does with `delete[] data;`.

### Syntax summary

| Function | Syntax | Mnemonic |
|---|---|---|
| Copy Ctor | `Ex ( const Ex& z ) ;` | XofConstXRef |
| Copy `=` | `Ex& operator = ( const Ex& z ) ;` | XRefofConstXRef |
| Move Ctor | `Ex ( Ex&& z ) ;` | XofRRef |
| Move `=` | `Ex& operator = ( Ex&& x ) ;` | XRefOfRRef |

---

## Why do we need move constructor and assignment?? — need to shift ownership

```cpp
class  Document
{
    private :
        string str ;
    public :
        // Ctor
        // Copy Ctor
        // Move Ctor
} ;
loadDocFromDisk( )
{
    // simulate
    string hugeText ( 1'000'000, 'A' ) ;
    return Document ( move ( hugeText ) ) ;     // → Document ( string && )
}
int main( )
{
    Document  d1 ;
    d1 = loadDocFromDisk( ) ;                   // → d1.operator = ( Document&& )
}
```

**Move preferred over copy:**
- Space: avoid unnecessary deep copies
- Time: better performance

