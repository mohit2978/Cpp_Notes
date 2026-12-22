
## Reuse in C

**Functions can be reused across programs**

- Ex. `printf( )`, `scanf( )`, etc.
- Ex. `myfun( )`, `ourfun( )`, etc.

**Functions have to be used on "as is where is" basis**

- Source code not available
- Cannot be improved
- Ex. Color, and Position in `printf( )` — you cannot make `printf()` print in colour or at a given position, because you don't have its source
- Reinvention rather than reuse — so you end up writing a new function from scratch

In C we used to have reuse but There was limitations as

- Source code was not available so we cannot do any chnages.

## Reuse in C++

![Reuse in C++](images/01-reuse-tree.svg)

```
                Reuse
          ┌───────┴────────┐
 Source-code Level    Object-code Level ✓
          │            ┌───────┴───────┐
      Templates   Containership   Inheritance
```

- **Source code level reuse** – Source code must be available
- **Object code level reuse** – Doesn't need source code

Source-code level reuse--> source code should be available to reuse.Templates in Cpp known as Generics in Java.

Object-code level--> Object code should be available to reuse.

## Containership & Inheritance

![HAS-A vs IS-A](images/02-has-a-vs-is-a.svg)

| Containership | Inheritance |
|---|---|
| `StringList` box contains a `String` box | `Button` → arrow up to → `Window` |
| Stringlist contains String | Button is like a window |
| "Has a" relationship | "Like a" relationship |

conatinership --> HAS-a

Inheritance --> IS-a

### Containership & Inheritance Example

Three classes: `Car`, `Engine`, `Vehicle`.

```
 Vehicle
    ↑
 ┌──────────┐
 │   Car    │
 │ [Engine] │
 └──────────┘
```

- **Relationship between Vehicle and Car** → "Like a" Relationship (inheritance — Car is derived from Vehicle)
- **Relationship between Car and Engine** → "Has a" Relationship (containership — Car object contains an Engine object)

### One More Example

A screenshot of an IDE (Visual Studio) is shown. Its main window has a **Program** window (code editor), a **Project** window (solution explorer on the right) and an **Error** window (error list at the bottom).

- **I (Inheritance):** `Main Window`, `Prog. Window`, `Error Window`, `Project Window` — each of them **is a** `Window` → all four are derived from class `Window`.
- **C (Containership):** `Main Window` **contains** `Error Window`, `Program Window`, `Project Window` → the main window object has the other three as members.

So the same set of classes uses **both** mechanisms at the same time.

I--> Inheritance

C--> Containership

## Containership — program

```cpp
#include <string.h>
#include <iostream>
using namespace std ;
class MyString
{
    private :
        char str[ 100 ] ;
    public :
        MyString( )
        {
            str[ 0 ] = '\0' ;
        }
        MyString ( const char *s )
        {
            strcpy ( str, s ) ;
        }
        void show( )           // show( ) → Print str
        {
            cout << str ;
        }
} ;
class StringList
{
    private :
        MyString s[ 50 ] ; int c ;     // StringList CONTAINS 50 MyString objects
    public :
        StringList( ) : c ( 0 ) { }
        void add ( MyString t )
        {
            s[ c ] = t ; c++ ;
        }
        void display( )        // display( ) → Call show( ) c times
        {
            for ( int i = 0 ; i < c ; i++ )
                s[ i ].show( ) ;
        }
} ;
int main( )
{
    StringList sl ;
    MyString s1 ( "Ajay" ) ;  sl.add ( s1 ) ;
    MyString s2 ( "Amol" ) ;  sl.add ( s2 ) ;
    sl.display( ) ;
}
```

Output: `AjayAmol` (no space / `endl` is printed between them).

Memory picture of `sl`: an array `s[50]` of `MyString` objects + an `int c`.

> ⚠ The slide writes `void add ( Mytring t )` — a typo, it must be `MyString`. The slide only describes `show()` and `display()` in boxes ("Print str", "Call show( ) c times"); their bodies above are filled in from that description.

![StringList dry run](images/03-stringlist-dryrun.svg)

## Construction in Containership

```cpp
class Index
{
    private :
        int count ;
    public :
        Index ( int c )
        {
            count = c ;
        }
} ;
class Ex
{
    private :
        int i ; float j ; Index obj ;
    public :
        Ex ( int x, float y, int z ) : i ( x ), j ( y ), obj ( z ) { }   // obj ( z ) → Calls Index ( int )
} ;
int main( )
{
    Ex e1 ( 10, 1.1, 4 ) ;
}
```

Object `e1` → `i = 10`, `j = 1.1`, `obj.count = 4`.

**Space**

- For `e1`
- Not for `Index`, `Ex`

This one is wrong ✖:

```cpp
Ex ( int x, float y, int z )
{
    i = x ; j = y ; obj = z ;    // ✖
}
```

Why ✖ — before the body of `Ex()` runs, every member must already be constructed. For `obj` the compiler would call `Index()` (0-arg ctor), but `Index` only has `Index(int)` → compile error. A contained object that has no default constructor **must** be built in the member initializer list: `obj ( z )`.

![Construction in containership dry run](images/04-containership-construction-dryrun.svg)

>Note:Space is not reseved for classes ,it is reserved for objects

---
### Inheritance

```cpp
class Index
{
    protected :              // was  private :  ✖ → changed to  protected :
        int count ;
    public :
        Index( )
        {
            count = 0 ;
        }
        void display( )
        {
            cout << count ;
        }
        void operator ++ ( )
        {
            count ++ ;
        }
} ;
class Index1 : public Index
{
    public :
        void operator --( )
        {
            count -- ;
        }
} ;
int main( )
{
    Index1 i ;          // was  Index i ;  ✖ → changed to  Index1 i ;
    i.display( ) ;      // 0
    ++i ;               // i.operator ++( ) ;
    i.display( ) ;      // 1
    --i ;
    i.display( ) ;      // 0
}
```

- `count` had to be changed from `private` to `protected`, otherwise `Index1::operator--()` cannot touch it.
- The object in `main()` had to be changed from `Index i` to `Index1 i`, otherwise `--i` doesn't exist.
- `++i` is compiled as `i.operator ++( )`.

![Index1 dry run](images/05-index1-inheritance-dryrun.svg)

instead of calling `i++` we can do it in function or can overload operator `++`.Similarly for `--` overload operator.

If i purchased this class with library so then we not get Source code we get object code. so will not able to add overload operator `--`.

even in software companies we will not be able to add code in existing working class.

So solution is `Inheritance`.

` protected memebers` can be accessed by Children classes.

> ⚠ Small catch in the slide: changing `private` → `protected` in `Index` is itself a change to the base class's source. If you really only have object code, the base author must already have made `count` protected (or given a protected/public way to change it). That is why library authors mark data that children may need as `protected`.

### Access Mechanism

![Access mechanism](images/06-access-mechanism.svg)

`class base` has `private`, `protected`, `public` sections. `class der : public base` also has `private`, `protected`, `public` sections. In `main( )` we create `base b ;` and `derived d ;`.

| Section | from der's own functions (left) | via `b` in main (1st column) | via `d` in main (2nd column) |
|---|---|---|---|
| base private | ✖ | ✖ | ✖ |
| base protected | ✓ | ✖ | ✖ |
| base public | ✓ | ✓ | ✓ |
| der private | ✓ (own) | ✖ | ✖ |
| der protected | ✓ (own) | ✖ | ✖ |
| der public | ✓ (own) | ✖ | ✓ |

1st tick or cross refers for `base b`!! so using b we can access base class public memebers only of base class and cannot access child class at all.

1nd ticj or cross refers to `derived d` using which can use public memebers of both base and child class.

the left tick means can we use member of base to derived , we can only use protected of base in derived class!!

> ⚠ Precisely: inside the derived class you can use the **protected and public** members of base (the slide shows ✓ for both). Only base's **private** members are ✖. "Only protected" is meant as "protected is the extra one you get compared to outsiders".

Just colored picture below:

(The coloured picture is the same diagram as above — green lines/ticks for derived-class functions, red for `base b`, purple for `derived d`. The SVG above already uses those colours.)

---

#### Which one gets called??

```cpp
class Sample
{
    public :
        void fun1( )
        {
            cout << "Hello" ;
        }
        void fun2( )
        {
            cout << "Bye" ;
        }
} ;
class NewSample : public Sample
{
    public :
        void fun2( )
        {
            cout << "Hi" ;
        }
        void fun3( )
        {
            cout << "GM" ;
        }
        void fun4( )
        {
            Sample :: fun2( ) ;
            cout << "Adieu" ;
        }
} ;
int main( )
{
    NewSample s ;
    s.fun1( ) ;           // Hello
    s.fun2( ) ;           // Hi
    s.fun3( ) ;           // GM
    s.fun4( ) ;           // ByeAdieu
    s.Sample::fun2( ) ;   // Bye
}
```

Output (as shown on slide, one per call):

```
Hello
Hi
GM
ByeAdieu
Bye
```

> ⚠ There is no `endl`, so the real console shows it all on one line: `HelloHiGMByeAdieuBye`.

All of `NewSample` will be accessed ,If not in `NewSample` then of `Sample`

last call we explicitly call `sample class`!!

![Which gets called dry run](images/07-which-gets-called-dryrun.svg)

### Different Cases

- **Case I** — Use existing functionality as it is (`fun1` above)
- **Case II** — Override existing functionality (`fun2` above)
- **Case III** — Provide new functionality (`fun3` above)
- **Case IV** — Combination of existing and new functionality (`fun4` above)

> ⚠ Terminology: `NewSample::fun2` here is really *hiding* (redefining) `Sample::fun2`, because `fun2` is not `virtual`. True *overriding* (decided at run time through a base pointer) needs `virtual` — next chapter.

---
### Object Sizes

```cpp
class Base
{
    private :   int i ;
    protected : int j ;
    public :    int k ;
} ;
class Der : public Base
{
    private :   int x ;
    protected : int y ;
    public :    int z ;
} ;
int main( )
{
    Base bobj ; Der dobj ;
    cout << sizeof ( bobj ) << sizeof ( dobj ) ;   // 12 24
}
```

- `bobj` → `i j k` → 3 ints = 12 bytes
- `dobj` → `i j k x y z` → 6 ints = 24 bytes

![Object sizes](images/08-object-sizes.svg)

Simple enough!!

> ⚠ Note: even the **private** `i` of Base is inside `dobj` — derived can't *access* it, but it is still *there*. Also, without `endl`/space the real output is `1224` (assuming 4-byte `int`).

---

### Calling function and ctors(Constructors)

Left — calling a base function from a derived function (normal way):

```cpp
class Sample
{
    public :
        void fun1( )
        {
            cout << "Hi" ;
        }
} ;
class NewSample : public Sample
{
    public :
        void fun1( )
        {
            cout << "Bye" ;
            Sample :: fun1( ) ;      // Normal way
        }
} ;
int main( )
{
    NewSample s ; s.fun1( ) ;        // Bye
                                     // Hi
}
```

Right — calling base constructor from derived constructor (special way):

```cpp
class Sample
{
    public :
        Sample( )
        {
            cout << "Sample's Ctor " ;
        }
} ;
class NewSample : public Sample
{
    public :
        NewSample( ) : Sample( )     // Optional — Special way
        {
            cout << "NewSample's Ctor" ;
        }
} ;
int main( )
{
    NewSample s ;                    // Sample's Ctor
                                     // NewSample's Ctor
}
```

On left we calling base class function by child class fucntion And on right we calling base class constructor with Child class constructor .

In constructor , above first base class constructor will be callled and then child class constructor.

Now let us see for 1-arg constructor.

### Calling 1-Arg Ctors

```cpp
class Sample
{
    private :
        int i ;
    public :
        Sample ( int j )
        {
            i = j ;
        }
} ;
class NewSample : public Sample
{
    public :
        NewSample ( int k ) : Sample ( k )   // If not mentioned, 0-arg Ctor of Sample is assumed
        {
        }
} ;
int main( )
{
    NewSample s ( 15 ) ;
}
```

If `: Sample ( k )` is not written, the compiler assumes `Sample( )` — and since `Sample` has no 0-arg ctor here, that would be a compile error. So for a base with only a 1-arg ctor, calling it from the initializer list is compulsory.

### Why construction always happpen base to derived?

```cpp
class Base
{
    protected :
        int i ;
    public :
        Base( )
        {
            i = 4 ;
        }
} ;
class Derived : public Base
{
    private :
        int j ;
    public :
        Derived( )
        {
            j = i * 2 ;
        }
} ;
int main( )
{
    Derived d1 ;       // d1 → i = 4, j = 8
}
```

**Construction** — Proceeds from Base to Derived.

Because if Base is not called first base class varibales will not set up. So to get base class Variables and function set up , Base class is called first.

(Here `Derived()` uses `i`; if `Base()` had not already run, `i` would be garbage and `j` would be garbage too.)

![Constructor order dry run](images/09-ctor-order-dryrun.svg)

### Types Of Inheritance - I

![Derivation visibility](images/10-derivation-visibility.svg)

Each of the three pictures shows `class b` (private / protected / public) above and `class d : ___ b` (private / protected / public) below. The **protected & public** of `b` go into:

- `class d : public b` → **protected & public** (same)
- `class d : protected b` → **protected**
- `class d : private b` → **private**

In case `class d:public b` --> protected and public of base will be same visibility in d

In case `class d:protected b` --> protected and public of base will be protected in d

In case `class d:private b` --> protected and public of base will be private in d

In newer languages like `Java` we have only public inheritance.

> Extra: if you write nothing, `class d : b` means **private** inheritance and `struct d : b` means **public**. In all three cases base's private members are never accessible inside `d`.

### Types Of Inheritance - II

![Inheritance types](images/11-inheritance-types.svg)

- **Simple Inheritance** — `Base` ← `Derived`
- **Multiple Levels of Inheritance** — `Base` ← `Derived1` ← `Derived2`
- **Hierarchical Inheritance** — `Base` ← `Derived1`, `Base` ← `Derived2`
- **Multiple Inheritance** — `Base1` ← `Derived` → `Base2` (one class, two parents)

### Diamond Problem

```
              Base
           (int b, show())
           ↗          ↖
   Derived1             Derived2
 (int d1, show())    (int d2, show())
           ↖          ↗
             Derived3
          (int d12, show())
```

- `Base b` → `[ b ]`
- `Derived1 der1` → `[ b | d1 ]`
- `Derived2 der2` → `[ b | d2 ]`
- `Derived3 der3` → `[ b | d1 | b | d2 | d12 ]` ✗

In Derived3 ,we have b of Base from `Derived1` as well as from `Derived2`.Similarly `show()` function. So there is ambiguity in Derived 3 which b we are refering to either of `Derived1` or of `Derived2`.

### Solution

```cpp
class Base
{
    private :
        int b ;
    public :
        void show( ) ;
} ;
class Derived1 : virtual public Base
{
    private :
        int d1 ;
    public :
        void show( ) ;
} ;
class Derived2 : virtual public Base
{
    private :
        int d2 ;
    public :
        void show( ) ;
} ;
class Derived3 : public Derived1, Derived2
{
    private :
        int d12 ;
    public :
        void show( ) ;
} ;
```

`Derived3 der3` → `[ b | d1 | d2 | d12 ]` — only **one** `b` now.

![Diamond dry run](images/12-diamond-dryrun.svg)

 we write `virtual Base` not `virtual public Base`

> ⚠ Correction: `virtual public Base` (as on the slide) is valid and is the usual way to write it; `public virtual Base` is also allowed (order doesn't matter). Writing only `virtual Base` in a **class** means **private** virtual inheritance (default for `class` is private), so then `Base`'s public members would become private in `Derived1`.
>
> ⚠ Also on the slide: `class Derived3 : public Derived1, Derived2` makes `Derived1` public but `Derived2` **private** (each base gets its own access specifier). Write `public Derived1, public Derived2` if both should be public.
>
> ⚠ The `[ b | d1 | d2 | d12 ]` picture is the idea only: with virtual bases the compiler also adds hidden pointers/offsets inside the object, so `sizeof(der3)` is usually more than 4 ints.

### Inheritance Summary

- Base class - Parent class. Derived class - Child class
- Derived class object contains all base class data
- Der. class obj. may not be able to access all base class data
- In inheritance chain construction happens from B to D
- Inheritance facilitates - Inherit, Suppress, Extend
- Inherit - Do nothing
- Suppress - Hide base class implementation
- Extend – New functionality, Combo

### A Practical Scenario

**A company has created software in C++**

- There are several classes in it

**It intends to create next version of the software**

**Following requirements have to be met in new version**

- A new Auto Update feature should be added
- Bug was discovered while saving files > 400 kb
- Data encryption function is too slow
- While opening a file progress should also be displayed
- Rest of the functionality is acceptable

### Requirement Analysis

| Requirement | Action |
|---|---|
| A new Auto Update feature should be added | New - `autoupdate( )` |
| Bug was discovered while saving files > 400 kb | Change - `save( )` |
| Data encryption function is too slow | Change - `encrypt( )` |
| While opening a file opening progress should be displayed | Combination - `open( )` |
| Rest of the functionality is acceptable | Use Existing - `fun( )` |

### Implementation

```cpp
class Ex
{
    void fun( )
    {
    }
    void save( )
    {
    }
    void enc( )
    {
    }
    void open( )
    {
    }
} ;
class NewEx : public Ex
{
    void save( )
    {
        // fix bug
    }
    void enc( )
    {
    }
    void autoupdate( )
    {
    }
    void open( )
    {
        // progress bar
        Ex::open( ) ;
    }
} ;

NewEx x ; x.fun( ) ; x.save( ) ; x.enc( ) ; x.autoupdate( ) ; x.open( ) ;
```

Arrows on the slide:

- `x.fun( )` → `Ex::fun( )` (not in NewEx → Inherit)
- `x.save( )` → `NewEx::save( )` (Suppress — bug fixed)
- `x.enc( )` → `NewEx::enc( )` (Suppress — faster)
- `x.autoupdate( )` → `NewEx::autoupdate( )` (Extend — new)
- `x.open( )` → `NewEx::open( )` which shows progress and then calls `Ex::open( )` (Combo)

> ⚠ As written on the slide, all members are in the default `private` section of a `class`, so `x.fun()` etc. from outside would not compile. Add `public :` at the top of both `Ex` and `NewEx`.

![NewEx dry run](images/13-newex-dryrun.svg)
