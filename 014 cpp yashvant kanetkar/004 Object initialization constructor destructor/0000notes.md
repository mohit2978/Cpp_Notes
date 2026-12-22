# Object Initialization, Constructor & Destructor (Yashavant Kanetkar)

> Topics: Natural alignment · Padding conflict & `#pragma pack` · Shared member functions & `this` · `this` in lambdas · 5 ways to initialize objects · Constructors (default, overloaded, need-based, conflicting, explicit calls) · Initializer lists · Copy constructor (shallow vs deep) · Copy `=` · Destructor

---

## Natural alignment of data types

```cpp
#include <iostream>
using namespace std ;
int main( )
{
    cout << alignof ( char ) << endl ;          // 1
    cout << alignof ( short int ) << endl ;     // 2
    cout << alignof ( int ) << endl ;           // 4
    cout << alignof ( long int ) << endl ;      // 8
    cout << alignof ( long long ) << endl ;     // 8
    cout << alignof ( float ) << endl ;         // 4
    cout << alignof ( double ) << endl ;        // 8
    cout << alignof ( long double ) << endl ;   // 16
    cout << alignof ( char * ) << endl ;        // 8
}
```

| Data type | Preferred address |
|---|---|
| char | Multiple of 1 |
| short | Multiple of 2 |
| int | Multiple of 4 |
| long | Multiple of 8 |
| long long | Multiple of 8 |
| float | Multiple of 4 |
| double | Multiple of 8 |
| long double | Multiple of 16 |
| Pointer | Multiple of 8 |

**Decided by:** architecture, compiler.

> All these alignments are decided by the architecture and compiler!!
> `short` values are stored at addresses that are multiples of 2!! It is natural alignment; it will not always be honoured!!

## Conflict

```cpp
struct key                          struct key
{                                   {
    int t ;                             alignas ( 4 ) int t ;
    char *p ;                           alignas ( 4 ) char * p ;
} ;                                 } ;
key k ;                             key k ;
cout << alignof ( k.t ) << endl ;   // 4
cout << alignof ( k.p ) << endl ;   // 8
cout << sizeof ( k ) << endl ;      // 16   (same output for both)
```

Layout: `k.t` (4) + padding (4) | `k.p` (8) → 16 bytes.

- **Rule:** `max ( alignas ( N ), alignof ( type ) )` → `max ( 4, 8 )`
- **Solution:** `#pragma pack(4)` → output `4 4 12`

In the left program:
- The 1st 4 bytes are for `k.t`, then 4 bytes of padding, as `k.p` needs an address that is a multiple of 8!!
- That is why, instead of 12, the `sizeof` operator gives 16, which includes 4 B of padding!!

In the right program:
- We tell `int` and `char *` to take an alignment of 4. But even then the output is still the same.
- `alignof(k.p) = max( default alignof(char *), alignas value we gave )` — that's why the alignment is still 8 here; see the rule at the bottom left!!

> ⚠ Strictly, asking `alignas` for a **weaker** alignment than the type's natural one is ill-formed (some compilers just ignore it, others error). `alignas` can only make alignment stricter.

We want each alignment to be 4, so we use `#pragma pack`.

`#pragma pack` is a compiler directive used in C and C++ to control the alignment (padding) of members within structs, unions, or classes.

#### ❓ Why it matters

By default, compilers insert padding bytes between members of a struct to ensure proper memory alignment for performance reasons (depending on architecture). `#pragma pack` can override this behavior to reduce memory usage.

```cpp
#pragma pack(n)    // n can be 1, 2, 4, 8, or 16
```

It sets the alignment boundary to `n` bytes, which means structure members will be aligned on n-byte boundaries.

So we can use `#pragma pack(4)` on our program!! Or even `#pragma pack(1)`, as every address is a multiple of 1.

![Padding vs #pragma pack — dry run](images/01-pragma-pack-dryrun.svg)

---

- **All objects share the same functions** → how do functions distinguish between objects?
- **How to initialize objects?** → 5 different ways

## How many copies?

```cpp
class Sample
{
    private :
        int  i ;
    public :
        void setData ( int  x )
        {
            i = x ;
        }
} ;
int main( )
{
    Sample  s1, s2 ;
    s1.setData ( 10 ) ;      // s1.i = 10
    s2.setData ( 20 ) ;      // s2.i = 20
}
```

**Member functions:** conceptually — many, practically — **one** (shared).

`setData()` appears to be present in both `s1` and `s2`, but `setData()` is the same for every object, so it is actually stored at **one place only**, shared across multiple objects!!

#### How does `setData()` know which object, s1 or s2, is calling??

Sol → using the **`this` pointer**.

## `this` pointer

```cpp
class  Ex
{
    private :
        int  i ;  float  a ;
    public :
        void setData ( int  x, float  y )      // really: void setData ( Ex* const this, int x, float y )
        {
            i = x ;          // → this -> i = x ;
            a = y ;          // → this -> a = y ;
        }
} ;
int  main( )
{
    Ex  e1, e2 ;
    e1.setData ( 5, 5.5f ) ;       // → Ex::setData ( &e1, 5, 5.5f ) ;   this = 400 (1st call)
    e2.setData ( 10, 10.5f ) ;     // → Ex::setData ( &e2, 10, 10.5f ) ; this = 500 (2nd call)
}
```

`e1` → i @400, a @404 · `e2` → i @500, a @504. `this` is a **keyword with fixed behaviour**.

How does `setData` know this is the `i` of `s1` or `s2`??
Do not say "automatically" — **there is nothing automatic in programming**!!
The method changes shown above are done by the compiler. While calling, the object's address is also passed, so the method knows which address's `i` it needs to change!!

For each function in a class, the compiler adds the address of the object as the **`this` pointer**, so these functions are called **instance functions**!!

![this pointer — dry run](images/02-this-pointer-dryrun.svg)

### `this` pointer tips

- Usage of the `this` pointer is optional in `this -> i = x ;`
- `this` is a constant pointer
- Can't modify it during execution of the method
- It dies once control returns from the method

## `this` pointer and lambda

```cpp
#include <iostream>
using namespace std ;
class ArrayProcessor
{
    private :
        int data[ ] = { 1, 2, 3, 4, 5 } ;
        int multiplier = 10 ;
    public :
        void process( )
        {
            for ( int i = 0 ; i < 5 ; ++i )
            {
                auto processEle = [ this ]( int val ) { cout << val * multiplier << "\n" ; } ;
                processEle ( data[ i ] ) ;     // [this] makes object members available
            }
        }
} ;
int main( )
{
    ArrayProcessor ap ;
    ap.process( ) ;          // 10 20 30 40 50
    return 0 ;
}
```

> To access `multiplier` in the lambda we need to capture the **`this` pointer**!! So to access a member variable in a lambda we always need to capture `this`!!
> ⚠ `int data[ ] = {...}` as a class member is not allowed (members need a size) — write `int data[ 5 ] = { 1, 2, 3, 4, 5 } ;`.

## Initializing objects

- I — From outside the class — public data
- II — Using a member function — `setData( )`
- III — Using a member function — Constructor
- IV — Using a member function — Copy Ctor
- V — Using a member function — Overloaded copy `=` operator

**Ctor → Constructor!!**

![5 ways to initialize](images/06-five-ways.svg)

### Method I and II

```cpp
// Method I — using public data
#include <iostream>
using namespace std ;
class Sample
{
    public :
        int  age ;
} ;
int  main( )
{
    Sample  s1, s2 ;  int  x ;
    cin  >>  x ;
    if ( x > 0 )
        s1.age = x ;
    cin >>  x ;
    if ( x > 0 )
        s2.age = x ;
}
```

```cpp
// Method II — using a member function ✓ (data is protected, better validation)
#include <iostream>
using namespace std ;
class Sample
{
    private :
        int  age ;
    public :
        void setData ( int y )
        {
            if ( y > 0 )
                age = y ;
        }
} ;
int  main( )
{
    Sample  s1, s2 ;  int  x ;
    cin >> x ;   s1.setData ( x ) ;
    cin >> x ;   s2.setData ( x ) ;
}
```

> Method 1 is not recommended, as data should be private and accessed via instance functions only!!

### Method III — using Ctor

```cpp
#include <iostream>
using namespace std ;
class Sample
{
    private :
        int  age ;
    public :
        Sample ( int y )
        {
            if ( y > 0 )
                age = y ;
        }
} ;
int  main( )
{
    int  x ;
    cin >> x ;   Sample  s1 ( x ) ;
    cin >> x ;   Sample  s2 ( x ) ;
}
```

- **Object creation:** allocate space in memory → call the constructor
- **Constructor:** the `this` pointer is used in the ctor; called only once per object

> Using a constructor is the better way!!
> By the time you step into the constructor, the **object is already created**!! Space is already allocated for the object, and then the constructor is called!!
> Only initialization happens here, so it's better to call it an **"Initializer"** rather than a "Constructor"!!

### Advantage of Ctor

```cpp
class  Stack
{
    private :
        int  top ;  int  a[ 10 ] ;
    public :
        Stack( )
        {
            top = -1 ;            // guaranteed initialization
        }
        void  push ( int  n )
        {
            top++ ;   a[ top ] = n ;
        }
} ;
int main( )
{
    Stack  s1, s2 ;
    s1.push ( 10 ) ;  s1.push ( 20 ) ;
    s2.push ( 40 ) ;  s2.push ( 50 ) ;
}
```

| s1 | top | s2 | top |
|---|---|---|---|
| Empty | -1 | Empty | -1 |
| Push 10 | 0 | Push 40 | 0 |
| Push 20 | 1 | Push 50 | 1 |

![Stack constructor — dry run](images/03-stack-ctor-dryrun.svg)

### Overloaded constructors

```cpp
# include <iostream>
using namespace std ;
class  Ex
{
    private :
        int  i ;  float  j ;
    public :
        Ex ( int  x,  float  y )      // parameterized ctor
        {
            i =  x ;  j = y ;
        }
        Ex( )                         // default ctor
        {
            i = 0 ;   j = 0.0f ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 3.14f ) ;     // e1: i = 10, j = 3.14f
    Ex  e2 ;                   // no ( )  → e2: i = 0, j = 0.0f
}
```

**Or** a single constructor with defaults:

```cpp
Ex ( int x = 0, float y = 0.0f )
{
    i = x ;  j = y ;
}
```

> A 0-arg constructor is called the **default constructor**!!
> If you don't want 2 constructors, you can use them as on the right side (default arguments).
> *(Writing `Ex e2();` would declare a function, not an object — so no `( )`.)*

### Need-based constructors

```cpp
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp ( double  x, double  y )
        {
            r = x ;
            i = y ;
        }
        Comp ( double  x )
        {
            r = x ;
            i = 0.0 ;
        }
} ;
int main( )
{
    Comp  a ( 1.0, 1.5 ) ;
    Comp  b ( 2.0 ) ;
}
```

- **0-arg ctor** → not needed here, so not provided
- **Error** → if we do `Comp c ;`

> If we do `Comp c` we get an error, as we provided 2 constructors and not a 0-arg constructor, which is what initializes `Comp c` (no arguments). So either provide all, or if you don't provide even a single constructor, the compiler adds a default constructor!! Here, as you provided 2 constructors, you also need to provide the default constructor yourself!!

### Conflicting constructors

```cpp
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp ( double  x = 0.0,
               double  y = 0.0 )
        {
            r = x ;
            i = y ;
        }
        Comp(  )
        {
            r = 0.0 ;  i = 0.0 ;
        }
} ;
int main( )
{
    Comp  a ( 1.0, 1.5 ) ;     // fine — only the 2-arg version matches
    Comp  b ;                  // ✗ both Comp(0.0, 0.0) and Comp() match
}
```

**Error occurs** → if an object can be built using multiple ctors.

> For `Comp b` we have 2 conflicting constructors!!
> **Note:** If you provide any one constructor you need to provide one for every kind of initialization. Either provide all or do not provide any at all.

### Calling constructors explicitly

```cpp
#include <iostream>
using namespace std ;
class Ex
{
    private :
        int  i ;
    public :
        void Ex( )               // ✗ remove 'void'
        {
            i = 0 ;
        }
        void Ex ( int  x )       // ✗ remove 'void'
        {
            i = x ;
        }
} ;
int main( )
{
    Ex  a[ 5 ] ;                                   // array of objects → calls Ex() 5 times → 0 0 0 0 0
    Ex  e[ ] = { Ex ( 3 ), Ex ( 5 ), Ex ( 6 ) } ;   // explicit calls → 3 objects (copy elision) → 3 5 6
}
```

When we create `Ex a[5]`, the constructor `Ex()` is called 5 times. Here the constructor is called implicitly.

> **Note:** What's wrong here is returning `void` — a constructor does not have a return value.

---

## Initializer list

```cpp
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp ( double  x, double  y )
        {
            r = x ;
            i = y ;
        }
        // OR — with an initializer list:
        // Comp ( double  x, double  y ) : r ( x ), i ( y )
        // {
        // }
} ;
int  main( )
{
    Comp  a ( 1.0, 1.0 ) ;
}
```

### Compact code

```cpp
class Node
{
    private :
        int val ; Node* next ;
    public :
        Node( )
        {
            val = 0 ; next = nullptr ;
        }
        Node ( int x )
        {
            val = x ;  next = nullptr ;
        }
        Node ( int x, Node* y )
        {
            val = x ;  next = y ;
        }
} ;
```

Same thing with initializer lists:

```cpp
Node( ) : val ( 0 ), next ( nullptr ) { }
Node ( int x ) :  val ( x ), next ( nullptr ) { }
Node ( int x, Node* y ) : val ( x ), next( y ) { }
```

### Constructor tips

1. Name of the constructor must be the same as the name of the class
2. A constructor never returns any type
3. The `this` pointer is always passed to the constructor
4. The ctor is called automatically "after" the object is created
5. A constructor can be overloaded, can take default values
6. If we don't provide a ctor, the compiler inserts a 0-arg ctor
7. "Either I do it, or you do it" policy

---

## Copy constructor

### Method IV — Copy Constructor

**When is the copy ctor used?**
- When an object is initialized with another object
- When an object is passed to a function
- When an object is returned from a function

```cpp
class  Ex
{
} ;
int main( )
{
    Ex  e1 ;              // calls ctor
    Ex  e2 ( e1 ) ;       // calls copy ctor
    fun1 ( e1 ) ;
    Ex  e3 = fun2( ) ;    // like Ex e3 ( f ) → calls copy ctor
}
void fun1 ( Ex  e )       // like Ex e ( e1 ) → calls copy ctor
{
}
Ex fun2( )
{
    Ex  f ;
    return f ;
}
```

> *(Modern compilers usually **elide** the copy for `Ex e3 = fun2();` — guaranteed since C++17 for returned temporaries — so you may not see the copy ctor run there.)*

### Method V — Overloaded copy `=`

- **Overloaded copy `=`**
  - `Ex  e1, e2 ;`
  - `e2 = e1 ;` → e1, e2 are already created
- **Different from the copy ctor**
  - `Ex  e1 ;`
  - `Ex  e2 ( e1 ) ;   // or  Ex e2 = e1 ;` → e1 already created, e2 being created
- **What do both do?** → copy the contents of one object into another

### Example

```cpp
#include <iostream>
using namespace std;

class Person {
    string name;
    int age;

public:
    // Constructor
    Person(string n, int a) : name(n), age(a) {}

    // Copy constructor
    Person(const Person& other) {
        name = other.name;
        age = other.age;
        cout << "Copy constructor called!" << endl;
    }

    void display() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    Person p1("Alice", 25);    // normal constructor
    Person p2 = p1;            // copy constructor called here

    p1.display();
    p2.display();
    return 0;
}
```

**Output:**

```text
Copy constructor called!
Name: Alice, Age: 25
Name: Alice, Age: 25
```

## Default vs. user-defined

> **Note:** If you don't define one, C++ provides a default copy constructor that does a **shallow copy**.

You should define a custom one if:
- You have pointers (deep copy needed).
- You manage resources (file handles, sockets, memory, etc.).

## Shallow copy constructor

```cpp
#include <iostream>
using namespace std;

class Sample {
    int* data;

public:
    // Constructor
    Sample(int val) {
        data = new int(val);
    }

    // ❌ Shallow Copy Constructor
    Sample(const Sample& other) {
        data = other.data;  // just copies the pointer
    }

    void setData(int val) {
        *data = val;
    }

    void printData() {
        cout << "Data: " << *data << endl;
    }

    ~Sample() {
        delete data;
    }
};

int main() {
    Sample a(10);
    Sample b = a; // Shallow copy

    b.setData(20);  // Changes a's data too!

    a.printData();  // Prints 20!
    b.printData();  // Also 20

    return 0;
}
```

> ⚠ At the end of `main`, both destructors `delete` the same `int` → **double delete** → undefined behaviour (often a crash).

## Deep copy constructor (correct way)

```cpp
#include <iostream>
using namespace std;

class Sample {
    int* data;

public:
    // Constructor
    Sample(int val) {
        data = new int(val);
    }

    // ✅ Deep Copy Constructor
    Sample(const Sample& other) {
        data = new int(*other.data); // allocate new memory
    }

    void setData(int val) {
        *data = val;
    }

    void printData() {
        cout << "Data: " << *data << endl;
    }

    ~Sample() {
        delete data;
    }
};

int main() {
    Sample a(10);
    Sample b = a; // Deep copy

    b.setData(20);  // Only changes b

    a.printData();  // 10
    b.printData();  // 20

    return 0;
}
```

![Shallow vs deep copy — dry run](images/05-shallow-deep-dryrun.svg)

---

## Destructor (dtor)

### Object destruction

- **Destruction**
  - Done through the destructor function
  - Called when the object goes out of scope
- **Construct — 5 ways · Destroy — 1 way**

```cpp
class  Ex
{
} ;
int main( )
{
    Ex  e1 ;      // calls default ctor
    fun( ) ;
}                 // calls default dtor (e1)
void fun( )
{
    Ex  e2 ;      // calls default ctor
}                 // calls default dtor (e2)
```

### User-defined ctor, dtor

```cpp
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp(  )
        {
            r = 0.0 ;
            i = 0.0 ;
            cout << "Reached ctor" ;
        }
        ~Comp( )
        {
            cout << "Reached dtor" ;
        }
} ;
int main( )
{
    Comp  a ;
    Comp  b ;
}
```

**Output:**

```text
Reached ctor
Reached ctor
Reached dtor
Reached dtor
```

**Order:**
- Construction — a, b
- Destruction — b, a (objects live on a stack: last created, first destroyed)

![Constructor / destructor order — dry run](images/04-ctor-dtor-order-dryrun.svg)
