
## Better myswap( )

```cpp
template <class T>
void myswap ( T& a, T& b )
{
    T c ;
    c = move ( a ) ;      // c = ( T&& a ) ;  → Calls default move = of string class twice
    a = move ( b ) ;
    b = move ( c ) ;
}

# include <iostream>
using namespace std ;
int main( )
{
    Emp e1 ( "Ajay", "44A, Hill Road, Ngp" ) ;
    Emp e2 ( "Vani", "36 Pali Hills, Mumbai" ) ;
    myswap ( e1, e2 ) ;  e1.show( ) ;
    return 0 ;
}
```

Class `Emp`: name, address, 0-arg ctor, 2-arg ctor, `show( )`.

- Move version → **6 move = of string class, 0 copy opns**
- Plain version (`c = a ; a = b ; b = c ;`) → **6 copy operations**
- `#include <utility>` → `std::swap( )` - It uses `move( )` when possible
- Will work for primitives. Trivial copy.

(Dry run of this swap is in the previous folder's notes — *011 … /images/08-move-swap-dryrun.svg*.)

> Note: `move(a)` is only a cast to `T&&`; the actual moving is done by `Emp`'s (compiler-generated) move assignment, which moves `name` and `address` — 2 string moves per line × 3 lines = 6.

## Variadic Function Templates

```cpp
#include <iostream>
using namespace std ;
void print( )                                  // Base case
{
    cout << "(end)" << endl ;
}
template<typename T, typename... Args>         // Args → Template Parameter pack: List of >= 0 types
void print ( T first, Args... rest )           // rest → Func. Parm. pack
{
    cout << first << "  " ;
    print ( rest ... ) ;                       // Recursive unpacking (Pack expansion) — Loop won't work
}
int main( )
{
    print ( "Hi", 2, 2.1, true ) ;             // Hi  2  2.1  1  (end)
}
```

For the first call: `T = const char *`, `Args = { int, double, bool }`, so `const char *first` and `( int, double, bool ) rest`. `print ( rest ... )` expands to `print ( 2, 2.1, true )`.

**Overloaded print( ) definitions & calls created by compiler:**

- → prints "Hi" → `print ( 2, 2.1, true )`
- → prints "2" → `print ( 2.1, true )`
- → prints "2.1" → `print ( true )`
- → prints "1" → `print( )`
- → prints "(end)"

![Variadic dry run](images/01-variadic-dryrun.svg)

> Why "loop won't work": a pack is not an array — you can't write `rest[i]`; each element can have a different type, so the compiler peels one off per recursive call. (C++17 also allows a *fold expression*: `( cout << ... << args ) ;`.) The base-case `print( )` must be declared **before** the template.

## Imperfect Forwarding

```cpp
#include <iostream>
using namespace std ;
void process ( int& x )
{
    cout << "Lvalue: " << x << endl ;
}
void process ( int&& x )
{
    cout << "Rvalue: " << x << endl ;
}
template<typename T>
void wrapper ( T arg )
{
    process ( arg ) ;          // → Lvalue (arg has a name)
}
int main( )
{
    int a = 10 ;
    wrapper ( a )  ;           // Lvalue
    wrapper ( 20 )  ;          // Rvalue — but…
}
```

Output:

```
Lvalue: 10
Lvalue: 20
```

`20` is an rvalue, but inside `wrapper` it is stored in `arg`, and anything with a name is an lvalue → the rvalue-ness is lost.

## Perfect Forwarding

```cpp
#include <utility>
#include <iostream>
using namespace std ;
void process ( int& x )
{
    cout << "LV: " << x << endl ;
}
void process ( int&& x )
{
    cout << "RV: " << x << endl ;
}
template <typename T>
void wrapper ( T&& arg )                       // Universal/Forwarding Ref — Can bind to lvalue/rvalue
{                                              // (Different than rvalue ref)
    process ( forward<T> ( arg  ) ) ;          // forward → Function template in std, Preserves value category
}
int main( )
{
    int a = 10 ;
    wrapper ( a )  ;           // T = int&  → int& &&  → int&   → forward<int &> arg
    wrapper ( 20 )  ;          // T = int   → int &&   → int&&  → forward<int &&> arg → Cast
}
```

Output (slide's box):

```
Lvalue: 10
Rvalue: 20
```

| Deduction Rules | Collapsing Rules |
|---|---|
| LV - Deduce T as U& | T& & → T& |
| RV - Deduce T as U | T& && → T& |
| | T&& & → T& |
| | T&& && → T&& |

![Forwarding dry run](images/02-forwarding-dryrun.svg)

> ⚠ The program prints `LV:` / `RV:` (not `Lvalue:` / `Rvalue:` as written in the slide's output box): `LV: 10`, `RV: 20`. Also, for `wrapper(20)` `T = int`, so the call is `forward<int>(arg)` (the slide's `forward<int &&>` gives the same result).
>
> `T&&` is a forwarding reference **only** when `T` is deduced by a template; `int&&` or `vector<T>&&` are plain rvalue references.

## Variadic + Perfect Forwarding

```cpp
#include <utility>
#include <iostream>
using namespace std ;
class Product
{
    public :
        Product ( int id )
        {
            cout << id << endl ;
        }
        Product ( const string& name )       // Invoke Ctors through Generic Factory Function
        {
            cout << name << endl ;
        }
        Product ( string&& name )
        {
            cout << name << endl ;
        }
} ;
```

### Actual Working

```cpp
// factory function
template <typename T, typename... Args>       // T → Product,  Args → For multi-arg ctor
T createObject ( Args&&... rest )
{
    return T ( forward<Args>( rest )... ) ;
}

int main( )
{
    string pname = "Laptop" ;
    Product p1 = createObject<Product> ( 123 ) ;      // Return type given explicitly
    Product p2 = createObject<Product> ( pname ) ;
    Product p3 = createObject<Product> ( "KB" ) ;
}
```

Output:

```
123
Laptop
KB
```

| Call | Args | rest | forward | Ctor |
|---|---|---|---|---|
| `( 123 )` | int | `int &&... rest` | `forward<int>( rest )...` | `Product ( int )` |
| `( pname )` | string& | `string& &&... rest` → `string& ... rest` | `forward<string&>( rest )...` | `Product ( string& )` |
| `( "KB" )` | string (slide) | `string &&... rest` | `forward<string &&>( rest )...` | `Product ( string&& )` |

(Deduction and collapsing rules are the same as above.)

![Factory dry run](images/03-factory-dryrun.svg)

> ⚠ For `"KB"` the deduced `Args` is really `const char (&)[3]` (a string literal is a char array, not a `string`). Inside, `T ( forward<…>( rest )... )` has to convert it to a **temporary** `string`, and a temporary binds to `Product ( string&& )` — so the result shown is correct, just the deduced type on the slide is simplified. `p2` calls `Product ( const string& )`.

## Class Templates

### Problem

**Maintain**

- Stack of Integers
- Stack of Floats

**Solution**

- IntStack - Class for maintaining stack of Integers
- FloatStack - Class for maintaining stack of Floats

**Better Solution**

- Stack – Generic class for stack of any type
- Let compiler generate specific versions of this class

### Class Templates

```cpp
#include <iostream>
using namespace std ;
const int MAX = 5 ;
template <class T>
class Stack
{
    private :
        T arr[ MAX ] ;
        int top ;
    public :
        Stack( )
        {
            top = -1 ;
        }
        void push ( T data )
        {
            if ( top == MAX - 1 )
                cout << "stack is full" ;
            else
            {
                top++ ; arr [ top ] = data ;
            }
        }
} ;
int main( )
{
    Stack <int> s1 ;
    s1.push ( 10 ) ;   s1.push ( 20 ) ;
    Stack <float> s2 ;
    s2.push ( 1.1 ) ;  s2.push ( 2.1 ) ;
}
```

Pictures: `s1.arr[ ]` → 10, 20 (top at 20); `s2.arr[ ]` → 1.1, 2.1 (top at 2.1).

![Class template dry run](images/04-class-template-dryrun.svg)

### Non Type Template Parameters

```cpp
const int MAX = 5 ;                      template <class T, int sz>      // sz → NTTP
template <class T>                       class Stack
class Stack                              {
{                                            private :
    private :                                    T arr[ sz ] ;
        T arr[ MAX ] ;                           int top ;
        int top ;                                ...
    ...                                  } ;
} ;
int main( )                              int main( )
{                                        {
    Stack <int> s1 ;                         Stack <int, 5> s1 ;
    Stack <float> s2 ;                       Stack <float, 10> s2 ;
}                                        }
// Same size stacks                      // Different size stacks
```

### Default Values For Template Parameters

```cpp
#include <iostream>
using namespace std ;
template <class T = int, int sz = 20>
class Stack
{
    private :
        T arr[ sz ] ;
        int top ;
    public :
        void fun( )
        {
            cout << sizeof ( arr ) << endl ;
        }
} ;
int main( )
{
    Stack <int, 5> s1 ;
    Stack <float, 10> s2 ;
    Stack <double> s3 ;
    Stack < > s4 ;
    s1.fun( ) ;      // 20
    s2.fun( ) ;      // 40
    s3.fun( ) ;      // 160
    s4.fun( ) ;      // 80
}
```

![NTTP and defaults](images/05-nttp-defaults.svg)

> NTTP values must be known at compile time (`Stack<int, n>` with a normal variable `n` won't compile). `Stack<int,5>` and `Stack<int,10>` are two **different** types.

### Inheritance In Templates

```cpp
#include <iostream>
using namespace std ;

template <class T>
class Base
{
    private :
        T data ;
    public :
        void set ( T val )
        {
            data = val ;
        }
} ;
template <class T>
class Derived : public Base <T>
{
    public :
        void set ( T v )
        {
            Base<T> :: set ( v ) ;
            cout << v << endl ;
        }
} ;
int main( )
{
    Derived <int> i ;    i.set ( 10 ) ;
    Derived <float> f ;  f.set ( 3.14 ) ;
}
```

**How many classes? → 4** — `Base<int>`, `Derived<int>`, `Base<float>`, `Derived<float>`. Output: `10` and `3.14`.

> Inside a class template, base-class members must be named as `Base<T>::set( )` or `this->set( )` — plain `set( )` would not look into the dependent base `Base<T>`.

## Popular Template Uses

`Templates` → **Smart Pointers ✓**, **Chrono library ✓**, **STL**

## Smart Pointers

**What are they?**

- Readymade template classes
- Wrapper around normal pointers

**Advantage**

- Prevents memory leaks for dynamically allocated objects

**Types**

- `unique_ptr` - single ownership of object
- `shared_ptr` - shared ownership of object

### Control Uniqueness and Sharing

**Goal:** Dynamically create Emp object · Control its uniqueness · Control its sharing

```cpp
#include <iostream>
using namespace std ;
class Emp
{
    public :
        Emp( )  {  cout << "Emp allocated!" << endl ;  }
        ~Emp( ) {  cout << "Emp deallocated!" << endl ;  }
        void show( )
        {
            cout << "Emp::show( )" << endl ;
        }
} ;
```

```cpp
int main( )                          int main( )
{                                    {
    Emp *rawp1 ;                         Emp *rawp1, *rawp2 ;
    rawp1 = new Emp ;                    rawp1 = new Emp ;
    rawp->show( ) ;                      rawp1->show( ) ;
}                                        rawp2 = rawp1 ;
                                         rawp2->show( ) ;
                                         delete rawp1 ;
                                         delete rawp2 ;
                                     }
```

Left output: `Emp allocated!`, `Emp::show( )` → **Memory Leak**, **No control over uniqueness** (anyone can write `Emp *rawp2 = rawp1 ;`).

Right output: `Emp allocated!`, `Emp::show( )`, `Emp::show( )`, `Emp deallocated!` → **Dangling Pointer**, **Double delete**.

**Ideal Solution:**

- Proper destruction - No leak, No DP, No DD
- Uniqueness and Sharing in user's control

![Raw pointer problems](images/06-raw-pointer-problems-dryrun.svg)

> ⚠ `rawp->show( )` on the left is a typo for `rawp1->show( )`. And the right program is undefined behaviour after `delete rawp1` — the second `delete` may crash or corrupt the heap; "Emp deallocated!" may even print twice.

### Solution

```cpp
#include <memory>
int main( )
{
    unique_ptr<Emp> up ;
    up = make_unique<Emp>( ) ;
    up->show( ) ;
}                                    // Emp allocated!  Emp::show( )  Emp deallocated!

int main( )
{
    shared_ptr<Emp> sp1, sp2 ;
    sp1 = make_shared<Emp>( ) ;
    sp1->show( ) ;
    sp2 = sp1 ;
    sp2->show( ) ;
    return 0 ;
}                                    // Emp allocated!  Emp::show( )  Emp::show( )  Emp deallocated!
```

✓ Shorter: `auto up = make_unique<Emp>( ) ;`  `auto sp1 = make_shared<Emp>( ) ;`

- No Leak
- No Dangling ptr. No double delete
- Guaranteed destruction - Scoped
- User-controlled resource sharing

→ **RAII** (Resource Acquisition Is Initialization).

`unique_ptr`, `shared_ptr` - Class templates · `make_unique( )`, `make_shared( )` - Func. templates · `#include <memory>`

### How It Works

```cpp
int main( )
{
    shared_ptr<Emp> sp1 ;
    sp1 = make_shared<Emp>( ) ;
    sp1->show( ) ;
    cout << sp1.use_count( ) ;        // 1
    {
        shared_ptr<Emp> sp2 ;
        sp2 = sp1 ;
        sp2->show( ) ;
        cout << sp1.use_count( ) ;    // 2
    }
    cout << sp1.use_count( ) ;        // 1
    return 0 ;
}
```

`sp1` and `sp2` both point to the Emp object and to a shared count (1 → 2 → 1 → 0). **Emp object destroyed when last pointer goes out of scope.**

![shared_ptr count dry run](images/07-shared-ptr-count-dryrun.svg)

### Manager Functions

```cpp
class Ex                                     class Ex
{                                            {
    private :                                    private :
        unique_ptr<int> up ;                         shared_ptr<int> up ;
    public :                                     public :
        Ex ( int i )                                 Ex ( int i )
        {                                            {
            up = make_unique ( i ) ;                     up = make_shared ( i ) ;
        }                                            }
} ;                                          } ;
```

| Compiler provides (unique_ptr member) | Compiler provides (shared_ptr member) |
|---|---|
| Dtor | Dtor |
| Move Ctor, Move = | Move Ctor, Move = |
| No Copy ctor, Copy = | Copy ctor, Copy = |

![unique vs shared](images/08-unique-vs-shared.svg)

> ⚠ `make_unique ( i )` / `make_shared ( i )` don't compile — the type can't be deduced; write `make_unique<int> ( i )` / `make_shared<int> ( i )`. Because `unique_ptr` can't be copied, a class holding one is move-only; with `shared_ptr` copies of `Ex` **share** the same int (shallow), they don't duplicate it.

## C++ Time Library

**C++ support for time**

- `std::chrono` namespace
- `#include <chrono>`

**std::chrono contains classes**

- `system_clock`, `steady_clock` - Clock, Stopwatch
- `time_point` - To represent a specific point in time
- `duration` - To represent time interval

**Usage**

- System clock - Display current date / time, Logging time stamps
- Steady clock - Measure elapsed time, Timeouts, Delays

### Get Current Time

```cpp
#include <chrono>
#include <iostream>
using namespace std ;
using namespace std::chrono ;
int main( )
{
    time_point<system_clock> tm ;           // like Stack <Emp> s1 ; — a class template object
    tm = system_clock::now( ) ;             // Static method

    time_t ftm = system_clock::to_time_t ( tm ) ;   // seconds
    cout << ctime ( &ftm ) ;                // Thu May 22 09:42:47 2025

    auto d = tm.time_since_epoch( ) ;       // nanosec
    cout << d.count( ) << endl ;            // 1747902403427745919   (Epoch: 1/1/1970, 00:00)
}
```

```cpp
namespace std
{
    namespace chrono
    {
        class time_point { .. } ;
        class system_clock { .. } ;
    }
}
```

> Note: the tick of `system_clock` is implementation-defined — nanoseconds on Linux/g++, 100 ns on MSVC. Use `duration_cast<nanoseconds>(d).count()` to be sure. `ctime` needs `<ctime>`.

### Measure Elapsed Time

```cpp
#include <chrono>
#include <iostream>
using namespace std ;
using namespace std::chrono ;
int main( )
{
    auto stime = steady_clock::now( ) ;     // Static method
    for ( int i = 0 ; i <= 10000 ; i++ )
        cout << i ;
    auto etime = steady_clock::now( ) ;
    auto d = duration_cast<milliseconds> ( etime - stime ) ;
    cout << "Elapsed time: " << d.count( ) << " ms" << endl ;   // Elapsed time: 48 ms
    return 0 ;
}
```

`steady_clock` (in `namespace std::chrono`): Monotonic increasing · Not affected by system clock changes.

### Time Calculations

```cpp
#include <iostream>
#include <chrono>
#include <ctime>
using namespace std ;
using namespace std::chrono ;
using namespace std::chrono_literals ;
int main(  )
{
    time_point <system_clock>  tptNow, tptPast, tptFuture ;
    time_t ftm ;
    tptNow = system_clock::now( ) ;
    ftm = system_clock::to_time_t ( tptNow ) ;
    cout << "Current date: " << ctime ( &ftm ) << endl ;     // Current date: Sat May 24 16:52:07 2025

    auto dur1 = hours ( 3 * 24 + 4 ) ;                      // Subtract 3 days, 4 hours
    tptPast = tptNow - dur1 ;
    ftm = system_clock::to_time_t ( tptPast ) ;
    cout << "Past Date: " << ctime ( &ftm ) << endl ;        // Past Date: Wed May 21 13:52:07 2025

    auto dur2 = 5h + 30min + 45s ;                          // Add 5 hours, 30 min, 45 sec
    tptFuture = tptNow + dur2 ;
    ftm = system_clock::to_time_t ( tptFuture ) ;
    cout << "Future Date: " << ctime ( &ftm ) << endl ;      // Future Date: Sat May 24 22:22:52 2025

    return 0 ;
}
```

Other Chrono Literals: `ns` - nanoseconds, `us` - microseconds (also `ms`, `s`, `min`, `h`).

![Chrono timeline](images/09-chrono-timeline.svg)

> ⚠ Sat May 24 16:52:07 minus 76 hours is **Wed May 21 12:52:07**, not 13:52:07 as on the slide (an extra hour only appears if a daylight-saving change falls in between). Also `ctime( )` already ends its string with `'\n'`, so `<< endl` adds an empty line after each date.

### Summary

| Type / Function | Header | Purpose |
|---|---|---|
| `time_t` | `<ctime>` | Stores time as seconds since epoch |
| `time_point` | `<chrono>` | Stores time as nanoseconds since epoch |
| `ctime( )` | `<ctime>` | Converts time_t → readable string |
| `to_time_t( )` | `<chrono>` | Converts time_point → time_t |
| `from_time_t( )` | `<chrono>` | Converts time_t → time_point |
| `localtime( )` | `<ctime>` | Converts time_t → struct tm (local time) |
| `mktime( )` | `<ctime>` | Converts struct tm → time_t |
| `put_time( )` | `<iomanip>` | Formats struct tm → stream output |
| `get_time( )` | `<iomanip>` | Parses time string → struct tm |
