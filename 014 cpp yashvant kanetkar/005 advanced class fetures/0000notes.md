# Advanced Class Features (Yashavant Kanetkar)

> Topics: Global vs member functions · Kinds of member functions · Static data & functions · Operator overloading · Implicit conversion & `explicit` · Friend operator functions · Overloading `<<` · Unary `++` (pre/post) · Overloading tips · Friend class · Class organization (`.h` / `.cpp`) · Object creation (stack vs heap)

---

## Functions in C++

- **Global functions** — not belonging to any class
- **Member functions** — defined in a class

### More mature functions

Compile time execution · 3 types of function calls · Returning address · Inline functions · Overloaded functions · Default arguments · Lambda expressions

→ **These concepts work for global & member functions.**

> We have seen these!! They work for global as well as member functions!!

### C++ member functions

| | | |
|---|---|---|
| Instance function ✓ | Manager functions (Ctor, Dtor, etc.) ✓ | Static function ✓✓ |
| Operator function ✓✓ | Friend function ✓✓ | Virtual function |

> The above functions can only be member functions!!

![Functions in C++](images/05-function-kinds.svg)

---

## Static data and function usage

### Problem

- **Create a class such that:**
  - It can keep track of how many objects have been created from it
  - Print the count when needed
- **Utility** → software licensing — MSSQL Server, Tally, Teams

### Static data & functions

```cpp
class  Sample
{
    private :
        int  i ;                  // instance data
        static  int  count ;      // static data
    public :
        Sample( )                 // instance function
        {
            i = 0 ;
            count ++ ;
        }
        static void ShowCount( )  // static function
        {
            cout << count ;
        }
} ;
int  Sample::count = 0 ;          // inside the class since C++17: inline static int count = 0 ;

int main( )
{
    Sample  s1, s2 ;
    Sample :: ShowCount( ) ;      // 2
    return 0 ;
}
```

`s1.i = 0`, `s2.i = 0`, both point to the one shared `count = 2`.

> We know static functions and data belong to the **class**, not to an object.
> It is because here the compiler does **not** pass the address of the object to this function (no `this`)!!

![Static count — dry run](images/01-static-count-dryrun.svg)

❌ No, you cannot initialize a static data member inside the class definition (except for `const static` integral types).

A static data member:
- Is shared across all instances of a class.
- Has external linkage, so it needs to be defined outside the class.

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
    static int count;  // declaration (not definition)

    MyClass() {
        count++;
    }
};

// ✅ definition outside the class
int MyClass::count = 0;

int main() {
    MyClass a, b, c;
    cout << MyClass::count << endl;  // Output: 3
    return 0;
}
```

✅ Exception: `const static` integral types (like `int`, `char`)

```cpp
class Test {
public:
    static const int size = 100;  // ✅ allowed
    // static const float pi = 3.14; ❌ Not allowed
};
```

🔴 Not allowed:

```cpp
class MyClass {
    static int x = 5;  // ❌ Compilation error
};
```

✅ Instead:

```cpp
class MyClass {
    static int x;  // ✅ Declare only
};
int MyClass::x = 5;  // ✅ Define and initialize outside
```

Yes! In modern C++ (C++17 and later), you can do this:

```cpp
class MyClass {
public:
    inline static int count = 0;  // ✅ C++17 feature
};
```

Ex:

```cpp
#include <iostream>
using namespace std;

class MyClass {
public:
    inline static int count = 0;

    MyClass() {
        count++;
    }
};

int main() {
    MyClass a, b, c;
    cout << MyClass::count << endl;  // Output: 3
    return 0;
}
```

---

### Imp — Tips: static

- Static data doesn't contribute to the size of an object
- Static storage class is different
- Access syntax — `classname::functionname( )`
- No `this` pointer in a static function
- **Static functions can access only static data**
- Instance functions can access static & instance data

> The last point is very important!!
> Even though you **can** call a static function through an object, it is highly discouraged — **always use the class** to access static functions.

---

## Operator overloading

```cpp
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp ( double rr = 0 , double ii  = 0 )
        {
            r = rr ;
            i = ii ;
        }
        void print( )
        {
            cout  <<  r  <<  i ;
        }
        Comp operator +  ( Comp x )       // slide writes "comp x" — must be Comp
        {
            Comp  t ;
            t.r = r + x.r ;  t.i = i + x.i ;
            return  t ;
        }
} ;
int main( )
{
    Comp  a ( 1.0, 1.0 ) ;
    Comp  b ( 2.0, 2.0 ) ;
    Comp  c ;
    c = a + b ;              // → c = a.operator + ( b ) ;
    cout << "c = " ;
    c.print( ) ;             // c = 33
}
```

> See how one constructor does the job of the default constructor as well as the constructor with arguments, using **default arguments**.

### Problem with `operator + ( )`

```cpp
Comp ( double  rr = 0.0, double  ii = 0.0 )    // used for double → Comp conversion
{
    r = rr ;      // slide writes r = a; i = b; — must be rr, ii
    i = ii ;
}

Comp  a ( 1.5, 2.5 ) ;
double  d = 1.5 ;
Comp  x, y ;
x = a + d ;       // → x = a.operator + ( d ) ;   calls operator + ( Comp z ) of Comp class ✓
y = d + a ;       // → y = d.operator + ( a ) ;   ✗ double is not a class
                  //   Sol: friend function
```

> In the first call, `d` is implicitly converted to a `Comp` object, but when you do `y = d + a`, which is the same as `d.operator+(a)`, `d` is not a class, so here the conversion of `d` to `Comp` doesn't happen!!

We can stop this conversion of `d` to `Comp` in the first call, i.e. `x = a + d`!! We can use the **`explicit`** keyword.

```cpp
#include <iostream>
using namespace std;

class Complex {
    double real, imag;

public:
    // Constructor
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Getter for demonstration
    void print() const {
        cout << real << " + " << imag << "i" << endl;
    }

    // Operator+ to add two Complex numbers
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }
};

int main() {
    Complex c1(3, 4);

    Complex result = c1 + 5.5;  // double implicitly converted to Complex(5.5, 0)
    result.print();             // Output: 8.5 + 4i

    return 0;
}
```

### With `explicit`

```cpp
class Complex {
    double real, imag;

public:
    // 👇 Now marked as explicit
    explicit Complex(double r, double i = 0) : real(r), imag(i) {}

    Complex operator+(const Complex& other) const {
        return Complex(real + other.real, imag + other.imag);
    }

    void print() const {
        cout << real << " + " << imag << "i" << endl;
    }
};
int main() {
    Complex c1(3, 4);
    Complex result = c1 + 5.5;  // ❌ Compilation Error: No implicit conversion allowed
    result.print();
    return 0;
}
```

But this way we stopped adding a double **either** way!!
To make it work **both** ways, we can use a **friend function**!!

---

### Friend function — making it work

```cpp
# include <iostream>
using namespace std ;
class  Comp
{
    private :
        double  r, i ;
    public :
        Comp ( double rr = 0 , double ii  = 0  )
        {
            r = rr ;
            i = ii ;
        }
        void print( )
        {
          cout  <<  r  <<  i ;
        }
        friend Comp operator + ( Comp, Comp ) ;
} ;
Comp operator +  ( Comp  x, Comp  y )
{
    Comp  t ;
    t.r = x.r + y.r ;
    t.i = x.i + y.i ;
    return  t ;
}
int main( )
{
    Comp  a ( 1.0, 1.0 ) ;
    Comp  b ( 2.0, 2.0 ) ;
    Comp  x, y, z ;  double  d = 1.1 ;
    x = a + b ;
    y = a + d ;       // search order: instance, global
    z = d + a ;
}
```

- **Friend function** → global function, can access private data
- **Search order** → instance, then global

> Here the conversion of `d` to `Comp` will work in **both** calls.
> A friend function is a global function, so **no `this` pointer** is present here!!
> The compiler first searches for any overloading among the instance functions and then globally!!
> **Mistake:** the `friend` keyword is not used outside the class — only inside the class do we tell it "this is a friend"!!

![a + d vs d + a — dry run](images/02-friend-operator-dryrun.svg)

### Overloading `<<`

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
        friend ostream& operator << ( ostream&, Comp ) ;
} ;

ostream& operator <<  ( ostream&  x, Comp  c )      // ostream& return → for cascading; ostream& param → prevents copy
{
    x << c.r << " " << c.i ;
    return  x ;
}

# include <iostream>
using namespace std ;
int  main( )
{
    Comp  a ( 1.0, 1.0 ) ;
    Comp  b ( 2.0, 2.0 ) ;
    cout << a << b ;        // operator << ( cout, a ) then operator << ( cout, b )
}
```

- `cout.operator << ( a ) ;` ✗ → `cout` is an object of the `ostream` class (we can't add members to it) → so a global friend is used.

> *(The slide puts `#include`/`using` after the class; in a real file they must come first.)*

---

## Overloading unary operators

```cpp
Comp  a ( 1.1, 2.2 ) ;
Comp  b ( 1.5, 2.5 ) ;
Comp  c ;
c = a + b ;      // → c = a.operator + ( b ) ;  calls operator + ( ) of Comp class

Index  x, y ;
x++ ;            // → x.operator ++ ( ) ;   calls operator ++ ( ) of Index class
++y ;            // → y.operator ++ ( ) ;

Index  x, y, z ;
z = x++ ;        // ┐ different
z = ++y ;        // ┘
```

> *(Precisely, `x++` becomes `x.operator++(0)` — see below.)*

### Implementation

```cpp
class  Index
{
    private : int  count ;
    public :
        Index( )
        {
            count = 0 ;
        }
        void display( )
        {
            cout << count ;
        }
        Index operator ++ ( )          // prefix: 1. incr  2. assign
        {
            Index  t ;
            count++ ;
            t.count = count ;
            return  t ;
        }
        Index operator ++ ( int  n )   // postfix: 1. assign  2. incr
        {
            Index  t ;
            t.count = count ;
            count++ ;
            return  t ;
        }
} ;
int main( )
{
    Index  i, j, k ;
    j = ++i ;          // i.operator ++( )
    k = i++ ;          // i.operator ++ ( 0 )
    i.display( ) ;
    j.display( ) ;
    k.display( ) ;     // 2 1 1
}
```

> When I do `k = i++`, the compiler changes it to `k = i.operator++(0)`, so this 0 is collected in `n`!!

![Pre vs post increment — dry run](images/03-increment-dryrun.svg)

### Tips about overloading

- **The operators `.`, `::`, `?` and `:` cannot be overloaded**
  - `a.b` — can't be resolved: `a.operator . ( b )`
  - `::` — resolves scope
  - `? :` — doesn't manipulate
- Precedence cannot be changed through overloading
- Overloading is allowed only for user-defined types

---

## Friend class

A **friend class** means → one class grants another class full access to its private and protected members.

```cpp
class StopWatch
{
    private :
        int start, stop ;
    public :
        StopWatch( )
        {
            start = 0 ;
            stop = 60 ;
        }
        friend class Clock ;
} ;

class Watch
{
    public :
        void show( )
        {
            StopWatch  s ;
            cout << s.start ;      // ✗
            cout << s.stop ;       // ✗
        }
} ;

class Clock
{
    public :
        void display( )
        {
            StopWatch  s ;
            cout << s.start ;      // ✓
            cout << s.stop ;       // ✓
        }
} ;
int main( )
{
    Watch  w ;  w.show( ) ;
    Clock  c ;   c.display( ) ;
}
```

→ Member functions of `Clock` can access `StopWatch` private members.

---

## Class organization

### Method I

```cpp
class Sample
{
    private :
        int  i, j ;
    public :
        void getData(  )          // setter / manipulator
        {
            cin >> i >> j ;
        }
        void showData(  )         // getter / accessor
        {
            cout << i << j << endl ;
        }
} ;

#include <iostream>
using namespace std ;
int main( )
{
    Sample s ;
    s.getData( ) ;
    s.showData( ) ;
}
```

### Method II ✓

```cpp
// sample.h / sample.hpp
class Sample
{
    private :
        int  i, j ;
    public :
        void getData( ) ;
        void showData( ) ;
} ;
```

```cpp
// sample.cpp
#include "sample.h"
#include <iostream>
using namespace std ;
void Sample :: getData( )
{
    cin >> i >> j ;
}
void Sample :: showData( )
{
    cout << i << j << endl ;
}
```

```cpp
// main.cpp
#include "sample.h"
int main( )
{
    Sample s ;
    s.getData( ) ;
    s.showData( ) ;
}
```

```bash
$ g++ main.cpp sample.cpp
```

> In the old days `sample.cpp` was given in compiled form and `sample.h` was given so that the client knows how to call it!!

---

## Object creation

**2 ways:** statically — on the stack · dynamically — in the heap

### Static object creation

```cpp
struct  Emp
{
    char  name[ 20 ] ;
    int  age ;
    float  sal ;
} ;
class  Complex
{
    float  real, imag ;
} ;
int main( )
{
    int  i ;
    float  a ;
    Emp  e ;
    Complex  c ;
}
```

- All named objects are created on the stack (`i`, `a`, `e`, `c`)
- All objects die when `func( )` terminates

### Dynamic object creation

```cpp
int main( )
{
    int  *p ;  float *q ;
    Emp  *r ;  Complex *s ;
    p = new  int  ;
    q = new  float ;
    r = new  Emp ;
    s = new Complex ;
}
```

| Stack | value | Heap object at |
|---|---|---|
| p | 400 | int @400 |
| q | 500 | float @500 |
| r | 600 | Emp (name, age, sal) @600 |
| s | 700 | Complex (real, imag) @700 |

- Objects on the heap, pointers on the stack
- All (heap) objects are nameless

> **Anything that has a name is created on the stack!!**
> **In the heap, everything is nameless!!**
> *(These objects are never `delete`d here, so this little program leaks them — in real code, pair every `new` with a `delete`.)*

![Stack vs heap objects — dry run](images/04-stack-heap-objects-dryrun.svg)
