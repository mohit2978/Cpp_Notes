# OOP Intro (Yashavant Kanetkar)

> Topics: `\n` vs `endl` (timing) · `constexpr` default arguments · Lambda capture list rules · Capture list vs parameter list · C++ vs Java comparators · Programming paradigms · Class & objects · `string` class · Program 1 & 2 (public / private) · Namespaces · Access specifiers · IO in C++

---

## `\n` versus `endl`

Proof that `endl` is slower than `\n`!! We compared the timings of both!!

```cpp
#include <chrono>
#include <iostream>
using namespace std ;
using namespace std::chrono ;
int main( )
{
    int i ;
    auto stime = system_clock::now( ) ;

    for ( i = 1 ; i <= 20000 ; i++ )
        cout << i << '\n' ;

    auto etime = system_clock::now( ) ;
    auto diff = duration_cast<milliseconds> ( etime - stime ) ;
    cout << "Elapsed time : " << diff.count( ) << " millisec" << endl ;
}
```

- `\n` → place `\n` in the o/p buffer
- `endl` → place `\n` in the o/p buffer, **flush** the buffer
- Flush → send output to the screen immediately
- No way to see the contents of the output buffer

| | Time for 20000 lines |
|---|---|
| `\n` | 1475 millisec |
| `endl` | 1678 millisec |

`endl` uses `\n` internally!! `endl` puts the data in and then **flushes the output buffer to the screen immediately**, so it is slower!!

Some compilers do not implement `endl` as an immediate flush — they flush only when the output buffer is full — so it is compiler dependent; **better use `\n`**!!

> Above we used `std::chrono`. `chrono` is a namespace inside namespace `std`, so `chrono` is a **nested namespace** in `std`!!

![\n vs endl — dry run](images/01-newline-vs-endl-dryrun.svg)

## Default values for arguments

```cpp
#include <iostream>
using namespace std ;
void  printit ( int x = 10, float y = 4.65 )     // default can be: global variable, function
{
    cout << x << y << endl ;
}
int main( )
{
    printit ( 15, 3.14 ) ;      // 15 3.14
    printit ( 25 ) ;            // 25 4.65
    printit( ) ;                // 10 4.65
}
```

```cpp
constexpr int fact ( int n )
{
    ...
}
constexpr int k = 4 ;
void  printit ( int x = 10, float y = fact ( k ) )
{
    cout << x << y << endl ;
}
```

> When `k` is known at the compilation stage, we can tell `fact(k)` will run at the compilation stage!! Here `k` is `constexpr`, so it is known at compilation, so `fact(k)` will run at compilation here!!

## Lambda capture list

| Capture | Meaning |
|---|---|
| `[ ]` | Captures nothing from surrounding scope |
| `[ = ]` | Captures all variables by value |
| `[ & ]` | Captures all variables by reference |
| `[ x ]` | Captures x by value |
| `[ &x ]` | Captures x by reference |
| `[ =, &x ]` | Captures all variables by value, x by reference |
| `[ &, x ]` | Capture all variables by reference, x by value |

**If `=` or `&` is used, it must come first:**
- `[ =, &x ]` ✓ ⟷ `[ &x, = ]` ✗
- `[ &, x ]` ✓ ⟷ `[ x, & ]` ✗

```cpp
int a = 5, b = 20 ;
auto lambda = [ =, &b ]( )
{
    b =  a * 2 ;      // Ok
    a = b * 2 ;       // Error
} ;
lambda( ) ;
cout << b ;           // 10
```

- Global var → no need to capture
- Static var → no need to capture
- Local var → capture if needed

> **Note:** Must remember that `=` and `&` must come first in the capture list!! We first mention the generalization and then specific variables!!

## Why have a capture list and parameters in a lambda??

```cpp
#include <algorithm>
#include <iostream>
using namespace std ;
int main( )
{
    int arr[ ] = { 6, 1, 4, 2, 8 } ;
    bool ascending = true ;
    sort ( arr, arr + 5, [ ascending ] ( int a, int b )
                         {
                             return ascending ? a < b : a > b ;
                         } ) ;

    for ( int n : arr )
        cout << n << endl ;      // 1 2 4 6 8
    return 0 ;
}
```

- **Capture list** → configuration info
- **Parameter list** → comparator args

![Capture list vs parameter list — dry run](images/02-capture-vs-params-dryrun.svg)

### C++ vs Java comparators

For C++ remember: we use `a < b` or `a > b`, but in Java we can't use `a < b` or `a > b` as a Comparator, because a Comparator in Java must return an `int`, not a `boolean`.

In C++, a comparator (used in `std::sort`, `std::priority_queue`, etc.) is a binary predicate that returns:
- `true` if the first element should come before the second,
- `false` otherwise.

Java's `Comparator<T>` expects a method that returns:
- negative int → if the first argument is "less than" the second
- zero → if equal
- positive int → if "greater than"

So in Java we use a difference (`a - b`), and in C++ we use `>` or `<`.

---

## Programming paradigms (patterns)

| Structured — C, Pascal | OOP — C++, Java, C# |
|---|---|
| Main function → Function 1, 2, 3 → Function 4, 5 → Function 6 | Objects (Data + Member functions) talking to each other |
| **Interaction of functions** | **Interaction of objects** |

> In **structured programming** the whole importance was given to functions; data was given no importance!!
> We need data and functions to co-exist, so we need an **Object-Oriented Programming language**!!
> In OOP it is the interaction of objects with functions!!

![Programming paradigms](images/04-paradigms.svg)

## Programmer's perspective

- **Class is a user-defined data type**
  - Can contain data and functions
  - Functions access or manipulate the data
- **Objects**
  - Are created from classes
  - The class indicates what objects would contain

| Class Employee | Object e1 | Object e2 |
|---|---|---|
| name, age | Sanjay, 30 | Sameer, 32 |
| set(), show() | set(), show() | set(), show() |

> A **class does not occupy any space in memory**; it is the **object** which takes up memory!!
> `string` is a class already written for us!!

![Class and objects](images/05-class-objects.svg)

## `string` class

```cpp
#include <bits/stdc++.h>        // non-standard → avoids the need for multiple #includes
using namespace std ;
int main( )
{
    string a = "Nagpur" ;       // internally uses a char array
    char ch1, ch2, ch3, ch4 ;

    ch1 = a[ 2 ] ;
    ch2 = a.at ( 2 ) ;          // safer
    ch3 = a.front( ) ;
    ch4 = a.back( ) ;
    cout << ch1 << " " << ch2 << " " << ch3 << " " << ch4 << endl ;    // g g N r
    return 0 ;
}
```

`a[0] a[1] a[2] a[3] a[4] a[5]` = `N a g p u r`

`a[20]` will print some garbage value, but `a.at(20)` will give an error!!

### `a[20]`

- Accesses index 20 without bounds checking.
- If the index is invalid (like here), it invokes undefined behavior.
- May print garbage, crash, or nothing — depending on memory.

### `a.at(20)`

- Performs bounds checking.
- Since `"Nagpur"` has length 6, index 20 is out of range.
- Will throw an exception: `std::out_of_range`.

![string access — dry run](images/03-string-access-dryrun.svg)

### Basic operations

```cpp
string  str = "Anil" ;

// location
cout << &str ;                       // 0x7ffd7e79d9a05

// length, copy, append, compare
string  str1 = "Sunil", str2 ;
int l = str1.size( ) ;               // 5
str2 = str1 ;                        // Sunil
str2 = str2 + str1 ;  // str2 += str1   → SunilSunil
int c = str.compare ( str2 ) ;       // 65 - 83 = -18
```

> *("Anil" vs "SunilSunil": first letters differ, 'A' (65) − 'S' (83) = −18. The standard only promises a **negative** number here; the exact −18 is what g++ gives.)*

### Other string operations

```cpp
// string manipulation
string s1 = "Mary had a little lamp" ;
s1.append ( " xyz" ) ;              // another way to append
s1.insert ( 5, " abc" ) ;           // insert at 5th position
s1.erase ( 5, 9 ) ;                 // delete 9 chars starting at position 5
s1.replace ( 1, 3, "xyz" ) ;        // replace a substring
s1.clear( ) ;                       // delete all

// substring and searching
string sub = s1.substr ( 0, 4 ) ;               // get a substring
int p1 = s1.find ( "xyz" ) ;                    // find substring, 0 if not found
int p2 = s1.rfind ( "xyz" ) ;                   // find substring from right
int p3 = s1.find_first_of ( "aeiou" ) ;         // find first occ. of vowel. 1
int p4 = s1.find_last_of ( "aeiou" ) ;          // find last occ. of vowel. 19
int p5 = s1.find_first_not_of ( "aeiou" ) ;     // find first occ. of consonant
int p6 = s1.find_last_not_of ( "aeiou" ) ;      // find last occ. of consonant
```

> ⚠ `find` returns **`string::npos`** (not 0) when the substring is not found — 0 would mean "found at the very start". Store the result in `size_t` (or compare with `string::npos`). The "1" and "19" comments refer to the original `"Mary had a little lamp"` (before `clear()`).

---

## Program 1

```cpp
# include <iostream>              // makes the cout object available
using namespace std ;            // can use std elements directly
class  Sample
{
    public :
        int  i ;  float  j ;
} ;
int main( )
{
    Sample  s1 = { 10, 3.14 } ;     // 'class' is optional here
    cout  <<  s1.i  <<  s1.j ;
    Sample  s2 = { 20, 6.28 } ;
    cout  <<  s2.i  <<  s2.j ;      // cascading
    return 0 ;
}
```

- `s1` → i = 10, j = 3.14
- `s2` → i = 20, j = 6.28
- `s1`, `s2` → **objects**

> We can use `class Sample s1` or ignore the `class` keyword and use `Sample s1`!!

## Program 2

```cpp
# include <iostream>
using namespace std ;
class  Sample
{
    private :
        int  i ;  float  j ;
    public :
        void  setData ( int  x,  float  y )
        {
            i =  x ;   j = y ;
        }
} ;
int main( )
{
    Sample  s1 , s2 ;
    s1.setData ( 10, 3.14 ) ;
    s2.setData ( 20, 6.28 ) ;
    return 0 ;
}
```

- Encapsulation at work
- Data hiding at work
- Can functions be hidden? *(Yes — a member function written under `private:` can only be called by other members.)*

![Private data, public setData — dry run](images/06-encapsulation-dryrun.svg)

## Namespace

- **What is it** → a container for related classes, objects & functions
- **namespace std**
  - Contains library classes — `istream`, `ostream`
  - Contains objects — `cin`, `cout`
- **In the absence of `using namespace std`**
  - `std :: cout << s1.i  <<  s1.j ;`
  - `std :: cin >> s1.i >> s1.j ;`

### std namespace organization

| File — ostream | File — istream | File — iostream |
|---|---|---|
| `namespace std { class ostream { ... } ; } ;` | `namespace std { class istream { ... } ; } ;` | `namespace std { ostream cout ; istream cin ; ... } ;` |

- A namespace can be split over multiple files
- `ostream` is included in `istream`
- `istream` is included in `iostream`

![std namespace organization](images/07-std-namespace.svg)

### Custom and global namespace

```cpp
#include  <iostream>
namespace MyNamespace
{
    class  Sample
    {
        public :
            void greet( )
            {
            }
    } ;
}
int main( )
{
    MyNamespace :: Sample obj ;       // slide says "Mynamespace" — names are case-sensitive, must match
    obj.greet( ) ;
}
```

```cpp
#include  <iostream>
class  Sample
{
    public :
        void greet( )
        {
        }
} ;
int main( )
{
    Sample obj1 ;
    obj1.greet( ) ;
    ::Sample obj2 ;      // proof: a class with no namespace lives in the GLOBAL namespace
    obj2.greet( ) ;
}
```

## Access specifiers

- **Access specifiers**
  - `private`, `public`
  - Defaults: structure → public, class → private
- **Access mechanism**
  - public members → accessible from outside the class
  - private members → NOT accessible from outside the class
- **Usually** → data private, functions public
- **Within a class, any member can access any other**

## IO in C++

- **IO** → C: function based, C++: object based
- **Objects**
  - `cout` → console o/p object, `cin` → console i/p object
  - Defined in the header file `iostream`
- **Operators** → `<<` insertion, `>>` extraction
- **Convention**
  - `#include <cmath>` or `<math.h>` → for C header files
  - `#include <iostream>` → for C++ header files
