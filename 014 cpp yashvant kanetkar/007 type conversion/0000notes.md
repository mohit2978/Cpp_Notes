# Copy / Move Recap & Type Conversion (Yashavant Kanetkar)

> Topics: Deep copy ctor & copy `=` (recap) · Move ctor & move `=` · Copy-and-swap idiom · Copy vs move tips · Type conversion (primary ↔ user-defined) · C++ casts (`static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast`) · `istringstream` / `ostringstream` · User-defined → user-defined (`dmy` ↔ `Date`)

---

## Deep copy impl. — copy ctor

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
        ~ Ex( )                            // called twice
        {
            delete  p ;  p = nullptr ;
            delete  q ;  q = nullptr ;
        }
        Ex ( const Ex& z )
        {
            p = new int ( *z.p ) ;         // * of z.p  — e2's p, q get copies of e1's p, q
            q = new float ( *z.q ) ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ( e1 ) ;
}
```

`e1`: p → 10, q → 5.5 · `e2`: p → its own 10, q → its own 5.5.

> `Ex e2(e1)` → calls the copy constructor!! We want `e2` to have its own copy of `p` and `q`, so we use `new`.
> `*z.p` → `*` of `z.p`; if in doubt use `*(z.p)`.
> The destructor is called twice: once for `e1` and then for `e2`.

## Deep copy impl. — copy `=`

```cpp
class  Ex
{
    // private : int *p ; float *q ;
    // public : ctor, dtor, copy ctor

    Ex&  operator = ( const Ex& z )      // &s to avoid copies
    {
        if ( this != &z )                // if e2 = e2 ;
        {
            delete p ; delete q ;
            p = new int ( *z.p ) ;       // e2's p ← e1's p
            q = new float ( *z.q ) ;
        }
        return *this ;                   // for cascading — returns e2 by ref
    }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ;
    e2 = e1 ;                            // → e2.operator = ( e1 ) ;
}
```

`e2`'s old `0` / `0.0` are deleted (✗) and `e2` points to new `10` / `5.5`.

> By deleting `p` and `q` we are deleting the old `p` and `q`!!
> We return `*this` because we want to do `e3 = e2 = e1`; without returning `*this` this cascading will not work.

## Move ctor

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
            delete p ;  p = nullptr ;
            delete q ;  q = nullptr ;
        }
        Ex ( Ex&& z )
        {
            p = z.p  ;   q = z.q ;            // copy addresses (e2's q ← e1's q)
            z.p = nullptr ; z.q = nullptr ;
        }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ( move ( e1 ) ) ;     // → Ex e2 ( e1&& )   — don't use e1 after move
}
```

- Resources are `int` & `float`
- Move ctor → changes ownership

> Now see the move constructor difference!! The old values whose owner was `e1` are now moved to `e2`!!
> Do not use `e1` after the move, as it now has `nullptr` in it.

## Overloaded move `=`

```cpp
class  Ex
{
    // private int *p, float *q ;
    // public ctor, dtor
    // public copy ctor, copy =
    // public move ctor
    Ex&  operator = ( Ex&& x )
    {
        if ( this != &x )                 // what if e2 = e2 ;
        {
            delete p ; delete q ;
            p = x.p ;  q = x.q ;          // e2's p ← e1's p
            x.p = nullptr ;  x.q = nullptr ;
        }
        return *this ;                    // for cascading — returns e2 by ref
    }
} ;
int main( )
{
    Ex  e1 ( 10, 5.5 ) ;
    Ex  e2 ;
    e2 = move ( e1 ) ;      // → e2.operator = ( move ( e1 ) ) ;  → e2.operator = ( Ex && ) ;
}                           // don't use e1 after move
```

> We first delete `e2`'s `p` and `q`. `e1`'s `p` and `q` are `x.p` and `x.q`.
> We check `this != &x` so that someone doing `e2 = move(e2)` doesn't break it.

![Move = — dry run](images/01-move-assign-dryrun.svg)

## Copy `=` — "copy and swap idiom"

```cpp
# include <utility>
Ex& Ex :: operator = ( const Ex& z )     // slide writes "Ex :: Ex& operator =" — the return type comes first
{
    Ex temp ( z ) ;
    swap ( p, temp.p ) ;
    swap ( q, temp.q ) ;
    return *this ;
}
int main( )
{
    Ex e1 ( 10, 5.5 ) ;
    Ex e2 ;
    e2 = e1 ;            // e2.operator = ( e1 ) ;
    e1 = e1 ;            // e1.operator = ( e1 ) ;
}
```

> `Ex temp(z)` calls the copy constructor; we have a deep-copy copy constructor, so `temp` has new `p` and `q`.
> It is just cleaner code. It's called **copy and swap**.
> When we do `e1 = e1`, new addresses of `p` and `q` will be pointed to by `e1`'s `p` and `q`.
> It is slower, as it first needs to create `temp` by deep copy, but it is clean. Also no `if` condition is needed for `e1 = e1`.
> *(When `temp` dies at the end of the function, its destructor frees the old memory that was swapped into it.)*

![Copy and swap — dry run](images/02-copy-and-swap-dryrun.svg)

### Very imp — tips: copy and move

- **Bindings**
  - lvalue ref to lvalue, rvalue ref to rvalue
  - const lvalue ref to rvalue
- **`std::move( )`** → converts an lvalue to an rvalue reference
- **If move ctor and move `=` are not defined**
  - No error. Copy ctor gets called → `Ex e2 ( move ( e1 ) ) ;` → `Ex e2 ( Ex && expression )` → `Ex ( const Ex& z ) ;`
  - No error. Copy `=` gets called → `e2 = move ( e1 ) ;` → `e2.operator = ( Ex && expression )` → `Ex& operator = ( const Ex& z ) ;`
- **Which to use when?**
  - Copy → if we wish to use the old and new objects
  - Move → if we don't mind losing the old object's resources

> So if you call the move constructor or move assignment but you have not written them, the copy constructor or copy assignment will be called.

---

## Type conversion

- **Primary type to primary type** ✓ → `int` to `double`, `double` to `float`, etc.
- **Primary type to user-defined type** → `int` to `MyString`
- **User-defined type to primary type** → `MyString` to `int`
- **User-defined type to user-defined type** → `dmy` to `Date`

![Type conversion & casts](images/05-conversion-kinds.svg)

### Primary to primary

```cpp
float a = 30 ;          // int to float     ┐ widening conversion
double b = 1.55f ;      // float to double  ┘ no warning

int a = 3.14 ;          // double to int    ┐ narrowing conversion
float b = 6.28 ;        // double to float  ┘ warning
```

**Solution → type casting:**

```cpp
int a = ( int ) 3.14 ;            // C style
float b = ( float ) 6.28 ;

int a = int ( 3.14 ) ;            // C++ style
float b = float ( 6.28 ) ;
```

### C++ casting syntax

- **Static casting** ✓
  - Compile-time check whether the cast is correct
  - Narrowing conversions, conversion to `void *`, move operation
- **Dynamic casting** → later
  - Runtime check whether the conversion is safe
  - Used only with pointers/references
- **Const casting** ✓ → to convert `const` to non-const
- **Reinterpret casting** ✓ → one pointer type to another

> Dynamic casting needs inheritance, so we will see it later.

### Static casting

```cpp
int  i ;
float  f = 3.14 ;
i = static_cast < int > ( f ) ;      // same as  i = int ( f ) ;

char  str[ ] = "Nagpur" ;
cout << str ;                        // Nagpur

void  *vptr ;
vptr = static_cast < void * > ( str ) ;
cout << vptr ;                       // 0x7ffcbd7d3cd4

Sample  *sptr ;
Example  *eptr ;
sptr = ( Sample * ) eptr ;                    // no error
sptr = static_cast < Sample * > ( eptr ) ;    // reports error
```

> If I do `i = int(f)` → compile-time checks will not be applied. `static_cast` checks whether the casting is feasible or not.
> In the 2nd example, `char *` is converted to `void *`.
> We cannot cast anything to anything. If you simply use `sptr = (Sample *)eptr` it will not give any error, but `static_cast` will give an error.

### Const casting

```cpp
#include <iostream>
using namespace std ;
void display ( char * ) ;
int main( )
{
    const char *ptr = "What's up?" ;
    display ( const_cast  < char * > ( ptr ) ) ;
    return 0 ;
}
void display ( char *p )
{
    cout << p << endl ;      // What's up?
}
```

- Bad idea
- Used to interact with old code

> Const casting is a bad idea, as you should not change a const, but sometimes we need it. Then we can use **const casting**!!
> *(Casting away const is fine for reading; actually **modifying** a truly const object through the result is undefined behaviour.)*

### Reinterpret casting

```cpp
void write ( const char *p )      // library function
{
    ...
    ...
}

struct book b ;                    // name | nop | price   @501
struct employee e ;                // name | age | sal     @401   (slide typo: "stuct")
write ( reinterpret_cast <const char *> ( &b ) ) ;
write ( reinterpret_cast <const char *> ( &e ) ) ;
```

> We're telling the compiler: reinterpret the pointer as a `const char *` (treat the struct's bytes as raw characters).

---

## Primary to user-defined & vice versa

```cpp
#include <sstream>
#include <iostream>
using namespace std ;
class MyString
{
    private :
        string str ;
    public :
        MyString ( int a )
        {
            str = to_string ( a ) ;      // all ints, floats
        }
        MyString ( const char *s )
        {
            str = s ;
        }
        operator int( )                  // return type?
        {
            int  num ;
            istringstream iss ( str ) ;
            iss >> num ;                 // 3 * 1 + 2 * 10 + 1 * 100
            return ( num ) ;
        }
} ;
int main( )
{
    MyString s1 ( 456 ) ;      // ┐ primary to user-defined
    MyString s2 ( "123" ) ;    // ┘
    int i = int ( s2 ) ;       // ┐ user-defined to primary
    int j = s2 ;               // ┘ → i = s2.operator int ( ) ;
}
```

> When we do `int i = int(s2)`, `s2` is `"123"`; then with `iss >> num` we extract an int from the string.
> There's no return type for `operator int()`, as it is obvious it will return an `int`.
> `istringstream` → tells that instead of reading from the console, we're reading from a string stream.
> Similarly, we have `ostringstream` → means giving output into a string.

![MyString conversions — dry run](images/03-mystring-conversion-dryrun.svg)

---

## User-defined to user-defined

- **Example**
  - Conversion from `dmy` to `Date`
  - `dmy` uses integers — 17, 11, 94
  - `Date` uses a string — `"17/11/94"`
- **2 possibilities**
  - Conversion function in the source object — `dmy`
  - Conversion function in the destination object — `Date`
- **What if we provide both?** → compilation error

> See above `dmy` and `Date`: `dmy` → source, `Date` → destination.

### Conversion function in the source object (dmy → Date)

```cpp
#include <sstream>
#include <iostream>
using namespace std ;
class Date
{
    private :
        string dt ;
    public :
        Date( )
        {
            dt = "" ;
        }
        Date ( const string& s )
        {
            dt = s ;
        }
        void displayData( )
        {
            cout << dt << endl ;
        }
} ;

class dmy
{
    private :
        int day, mth, yr ;
    public :
        dmy( )
        {
            day = mth = yr = 0 ;
        }
        dmy ( int d, int m, int y )
        {
            day = d ;
            mth = m ;
            yr = y ;
        }
        operator Date( )
        {
            ostringstream  oss ;
            oss << day << '/' << mth << '/' <<  yr ;
            return ( Date ( oss.str( ) ) ) ;      // returns string, calls ctor
        }
} ;
int main( )
{
    Date d1 ;
    dmy d2 ( 17, 11, 94 ) ;
    d1 = Date ( d2 ) ;          // → d1 = d2.operator Date ( ) ;
    d1 = d2 ;
    d1.displayData( ) ;         // 17/11/94
    return 0 ;
}
```

> In `dmy` we have the conversion function.
> With `ostringstream` we're writing something into a string.

### Conversion function in the destination object (dmy → Date)

Let's put the conversion in the destination object.

```cpp
#include <sstream>
#include <iostream>
using namespace std ;
class  dmy
{
    private :
        int day, mth, yr ;
    public :
        dmy( )
        {
            day = mth = yr = 0 ;
        }
        dmy ( int d, int m, int y )
        {
            day = d ; mth = m ; yr = y ;
        }
        int getDay( )
        {
            return ( day ) ;
        }
        int getMth( )
        {
            return ( mth ) ;
        }
        int getYr( )
        {
            return ( yr ) ;
        }
} ;

class Date
{
    private :
        string dt ;
    public :
        Date( )
        {
            dt = "" ;
        }
        Date ( const string &s )
        {
            dt = s ;
        }
        void displayData( )
        {
            cout << dt << endl ;
        }
        Date ( dmy  t )                    // acts as conversion function
        {
            int d, m, y ;
            d = t.getDay( ) ;
            m = t.getMth( ) ;
            y = t.getYr( ) ;
            ostringstream oss ;
            oss << d << '/' << m << '/' << y ;
            dt = oss.str( ) ;
        }
} ;
int main( )
{
    Date d1 ;
    dmy d2 ( 17, 11, 94 ) ;
    d1 = Date ( d2 ) ;
    d1.displayData( ) ;      // 17/11/94
}
```

![dmy → Date — dry run](images/04-dmy-date-dryrun.svg)

### Assignment

- **Conversion from dmy to Date**
  - Conversion function in the source object → `Date( )` operator in `dmy`
  - Conversion function in the destination object → ctor `Date ( dmy )`
- **Conversion from Date to dmy**
  - Conversion function in the source object → `dmy( )` operator in `Date`
  - Conversion function in the destination object → ctor `dmy ( Date )`

---

### Date → dmy: conversion function in the source object

```cpp
#include <sstream>
#include <iostream>
using namespace std ;
class dmy
{
    private :
        int day, mth, yr ;
    public :
        dmy( ) : day ( 0 ), mth ( 0 ), yr ( 0 ) { }
        dmy ( int d, int m, int y ) : day ( d ), mth ( m ), yr ( y ) { }
        void displayData( )
        {
            cout << day << " " << mth << " " << yr << endl ;
        }
} ;

class Date
{
    private :
        string  dt ;
    public :
        Date( ) : dt ( "" ) { }
        Date ( const string &s ) : dt ( s ) { }
        operator dmy( )
        {
            int d, m, y ;   char sep1, sep2 ;
            istringstream iss ( dt ) ;
            iss >> d >> sep1 >> m >> sep2 >> y ;
            return dmy ( d, m, y ) ;
        }
} ;
int main( )
{
    Date d1 ( "17/11/94" ) ;
    dmy d2 ;
    d2 = dmy ( d1 ) ;
    d2.displayData( ) ;      // 17 11 94
    return 0 ;
}
```

### Date → dmy: conversion function in the destination object

```cpp
class Date
{
    private :
        string dt ;
    public :
        Date( ) : dt ( "" ) { }
        Date ( const string &s ) : dt ( s ) { }
        string getData( )
        {
            return dt ;
        }
        void displayData( )
        {
            cout << dt << endl ;
        }
} ;

class dmy
{
    private :
        int day, mth, yr ;
    public :
        dmy( ) : day ( 0 ), mth ( 0 ), yr ( 0 )  { }
        dmy ( int d, int m, int y ) : day ( d ),
                                      mth ( m ),
                                      yr ( y )  { }
        dmy ( Date d )  ;
        void displayData( )
        {
            cout << day << "/"
                 << mth << "/"
                 << yr << endl ;
        }
} ;
int main( )
{
    Date d1 ( "17/11/94" )  ;
    dmy d2 ;
    d2 = dmy ( d1 )  ;
    d2.displayData( )  ;      // slide shows 17 11 94
}
```

> ⚠ The slide only **declares** `dmy ( Date d ) ;` — it still needs a definition, e.g.:
>
> ```cpp
> dmy :: dmy ( Date d )
> {
>     char sep1, sep2 ;
>     istringstream iss ( d.getData( ) ) ;
>     iss >> day >> sep1 >> mth >> sep2 >> yr ;
> }
> ```
>
> Also, this `displayData()` prints with `/`, so the real output is `17/11/94`, not `17 11 94`.
