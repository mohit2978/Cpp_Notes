
## Extras of prev lecture

### Layout - Single Inheritance

```
 Base:    int b ;  virtual void sh( ) ;
    ↑
 Derived: int d ;  virtual void sh( ) ;
```

- `Base bobj` → `[ vptr | b ]` → vptr points to **VTable Base**: `Offset to top = 0`, `RTTI Ptr - Base`, `&Base::sh( )`
- `Derived dobj` → `[ vptr | d ]` → vptr points to **VTable Derived**: `Offset to top = 0`, `RTTI Ptr - Derived`, `&Derived::sh( )`

To see this yourself: `$ g++ -fdump-lang-class Program.cpp` → creates `Program.cpp.class` (the layouts of all classes).

![Single inheritance layout](images/01-layout-single.svg)

> ⚠ As drawn, `dobj` shows only `[ vptr | d ]`, but a Derived object also contains the inherited `b` — the real layout is `[ vptr | b | d ]`.

vTable has adresss to virtual function also Pointer to RTTI table and offset to top (used in multiple inheritance).

### Layout - Multiple Inheritance

```
 Base1: int b1 ; virtual void sh( ) ;      Base2: int b2 ; virtual void sh( ) ;
                  ↖                         ↗
           Derived : Base1, Base2 → int d ; virtual void show( ) ;
```

- `Base1 bobj1` → `[ vptr | b1 ]` → VTable Base1: `Offset = 0`, `RTTI Ptr - Base1`, `&Base1::sh( )`
- `Base2 bobj2` → `[ vptr | b2 ]` → VTable Base2: `Offset = 0`, `RTTI Ptr - Base2`, `&Base1::sh( )`
- `Derived dobj` → `[ vptr | b1 | vptr | b2 | d ]`
  - 1st vptr → **VTable Derived**: `Offset = 0`, `RTTI Ptr - Derived`, `&Derived::sh( )`
  - 2nd vptr → **VTable Base2**: `Offest = -16`, `RTTI Ptr - Derived`, `thunk (-16) &Drived::sh( )` → "From Base2 subobj move by -16 to reach Derived object"

```cpp
Base1 *p1 = &der ; // stores &der
p1 -> show( ) ;
Base2 *p2 = &der   // stores &der + 16
p2 -> show( ) ;
```

![Multiple inheritance thunk dry run](images/02-multiple-inheritance-thunk-dryrun.svg)

> ⚠ Slide typos: VTable of `Base2 bobj2` should hold `&Base2::sh( )` (not `&Base1::sh`), and `&Drived::sh` → `&Derived::sh`. Also, for the VTables to hold `&Derived::sh`, `Derived` must override `sh( )` — the box only shows `show( )`. And `p1->show( )` / `p2->show( )` would not compile through `Base1*` / `Base2*` (they don't have `show`); the intended call is `p1->sh( )` / `p2->sh( )`, which is what the thunk is about.
>
> **Thunk:** `p2` points 16 bytes into the object. `Derived::sh` expects `this` = start of the whole object, so the thunk subtracts 16 from `this` and then jumps to `Derived::sh`.

### Diamond With Virtual Functions

`Base (int b, virtual sh( ))` ← `Derived1 (int d1, sh( ))`, `Derived2 (int d2, sh( ))` ← `Derived3 (int d12, sh( ))` (virtual inheritance):

- `bobj` → `[ vptr | b ]` → `&Base::sh` — **8 bytes**
- `d1obj` → `[ vptr | d1 | vptr | b ]` → `&Derived1::sh`, `&Base::sh`
- `d2obj` → `[ vptr | d2 | vptr | b ]` → `&Derived2::sh`, `&Base::sh` — **32**
- `d3obj` → `[ vptr | d1 | d12 | vptr | d2 | vptr | b ]` → `&Derived3::s`, `&Derived2::s`, `&Base::s` — **48 bytes**

### Diamond with No Virtual Function

Same diamond, plain `show( )`:

- `d3obj` → `[ vbptr | d1 | d12 | vbptr | d2 | b ]` → **40 bytes**, `Offset: 32` and `Offset: 16` (where `b` is from each vbptr)

- Derived1 - Primary base class
- Derived2 - Non-primary base class
- Derived3 - Most derived class

**Layout:** Primary base → Most derived → Non-primary base → Common base

![Diamond layouts](images/03-diamond-layouts.svg)

> ⚠ `bobj` = vptr (8) + int (4) is **16** bytes on 64-bit (padding), not 8 — 8 only fits a 32-bit build or a typo. Also, g++ does not really have a separate "vbptr"; that slot is the normal vptr and the virtual-base offset lives in the vtable. The numbers are from one compiler — learn the idea, not the exact sizes.

----

## C++ I/O

### C++ I/O System

**Expectations**

- Perform IO of char, numbers, strings, objects
- Perform IO from/to KB, Screen, N/w, Port, Printer

**Solution: Perform all IO using Streams**

**What is a Stream?**

- Sequence of bytes that travel from source to destination over a communication path

`Source` —(001011, **Input Stream**)→ `C++ Program` —(110011, **Output Stream**)→ `Destination`

To get Input/output from all above listed sources we use IO streams.

### Stream-based IO

**To perform, I/O C++ program can**

- Read from a stream or Write to a stream

**Linking of Streams to physical devices**

- Done by C++ I/O system: `Program → Stream Lib → CRT → OS → Disk`

**Streams are implemented by**

- Classes in std namespace - IOStream Library

**Benefits of using Streams**

- Streams hide details of communication from you
- Methods are same, implementation changes as per device

### IO library

**Several classes**

- `basic_ios` - Root class

**Different classes for different IO**

- Console IO - `istream`, `ostream`
- String IO - `istringstream`, `ostringstream`, `stringstream`
- File IO - `ifstream`, `ofstream`, `fstream`

**Predefined global objects of different stream classes**

- `cin` - istream object
- `cout`, `clog`, `cerr` - ostream objects

**Difference**

- `cerr` - unbuffered output - sent to screen immediately
- `clog` - buffered output - sent to screen when buffer is flushed

![Streams overview](images/04-streams.svg)

For string IO ,we use istringstream for input and ostringstream for output , for both Io we use string stream.

### OS Streams

**OS manages 3 standard stream**

- `stdin` - FD 0, tied with `cin`
- `stdout` - FD 1, tied with `cout`
- `stderr` - FD 2, tied with `clog` and `cerr`

**Redirection**

- stdin can be redirected to receive input from file
- stdout, stderr can be redirected to send output to file

**Specialty**

- These streams are already open
- They are ready to receive/send input/output data

FD--> file descriptor

### Stream Redirection

```cpp
#include <fstream>
#include <iostream>
using namespace std ;
int main( )
{
    cout << "This is cout" << endl ;
    cerr << "This is cerr" << endl ;
    ofstream lf ( "logfile.txt" ) ;
    clog.rdbuf ( lf.rdbuf( ) ) ;
    clog << "This is clog" << endl ;
    return 0 ;
}
```

- A buffer is associated with every stream
- 0-arg `rdbuf( )` returns `streambuf *`
- 1-arg `rdbuf( )` sets stream buffer
- Initially clog is tied with stdout
- We are tying it with file's stream buffer

```
$ ./a.out   1> output.txt   2> error.txt
C:> a.exe    > output.txt   2> error.txt
```

→ Redirects errors and logs.

![Redirection dry run](images/05-redirection-dryrun.svg)

showm two CMS here one of windows and one of linux in both we have `1>output.txt 2>error.txt`.In windows one 1 is misprinted here.

1 is FD for stdout .so whatever we write to cout woll go to logfile.txt and 2 is FD for stderr ,whatever we write to cerr will go to error.txt !!

clog is also tied to FD 2 but we want cerr goes to different file and clog to different file . So for that we create ofStream object `lf`. we have `rdbuf()` one is 0-arg and other is 1-arg buffer.

To attach clog to rdbuf() of logfile.txt we call `clog.rdbuf(If.rdbuf())`.

> ⚠ Corrections:
> - `cout` (FD 1) goes to **output.txt**, not logfile.txt. Only `clog` goes to logfile.txt (after the `rdbuf` call).
> - The Windows line isn't a misprint: `>` alone means `1>` (FD 1 is the default for `>`), on both Windows and Linux.
> - Slide says "Initially clog is tied with stdout" — it is **stderr** (FD 2), as the OS Streams slide says.
> - It is `lf.rdbuf()` (small L), not `If`.
> - Good practice: save and restore the old buffer — `auto old = clog.rdbuf ( lf.rdbuf( ) ) ; … clog.rdbuf ( old ) ;` — otherwise at program end `clog` still points into `lf`'s buffer after `lf` is destroyed.

## Stream Manipulations

```cpp
#include <iomanip>      // → >= 1 arg
#include <iostream>     // → 0 arg — Sticky
using namespace std ;
int main( )
{
    int i = 752 ;   float a = 425 ;  float b = 123.500328f ; bool flag = true ;
    char str[ ] = "Dream. Then make it happen!" ;
    cout << hex << i << endl ;                                 // 2f0
    cout << showbase << hex << i << endl ;                     // 0x2f0
    cout << uppercase << showbase << hex << i << endl ;        // 0X2F0
    cout << dec << i << endl ;                                 // 752
    cout << internal << showpos << setw ( 10 ) << i << endl ;  // +      752
    cout << i << endl ;                                        // +752
    cout << setw ( 40 ) << str << endl ;                       //              Dream. Then make it happen!
    cout << left << setw ( 40 ) << str << endl ;               // Dream. Then make it happen!
    cout << boolalpha << flag ;                                // true
    return 0 ;
}
```

![Manipulators](images/06-manipulators.svg)

hex is manipulator which converts int to hex. This program shows various manipulators.

`endl` is also a manipultor.

`showpos` to show `+` sign

`internal` to show spaces between 752 and `+`

`iostream` has zero arg manipulators but `iomanip` has `>=1` arguments in manipulator.

`0-arg` manipulators are sticky ,it effect willnot go until you specify any other manipulator. above we have specified `hex` but thenwe need integer values so to get integer value we must specify `decimal` else `hex` effect will still be there.

boolean values print 1 or 0 so to get `true` or `false` use manipulator `boolalpha`.

Manipulators are not `keywords` that are `functions`.

> Note: `setw` is **not** sticky — it applies only to the next output (that's why the next `cout << i` prints `+752` without padding, while `showpos` is still on). `a` and `b` are declared but not used on the slide.

### User-defined Stream Manipulators

```
cout << endl ;                         cout << tab ;
   ↓                                      ↓
cout.operator << ( endl ) ;            cout.operator << ( tab ) ;
   ↓ Calls                                ↓ Calls
ostream::operator << ( )               ostream::operator << ( )
   ↓ Calls                                ↓ Calls
ostream& endl ( ostream& o )           ostream& tab ( ostream& o )
{                                      {
    return o << '\n' ;                     return o << '\t' ;
}                                      }
```

On left you can see endl flow endl is passed as function pointer.Similarly we can pass `tab` to function pointer.

> Note: the real `endl` also **flushes** the stream (`o << '\n' << flush`); the slide shows a simplified version.

### User-defined 1-Arg Manipulator

```cpp
#include <iostream>
using namespace std ;
class roman
{
    private :
        unsigned long num ;
    public :
        roman ( unsigned long n ) : num ( n ) { }
        friend ostream& operator << ( ostream& o, const roman& r ) ;
} ;
int main( )
{
    cout << roman ( 2019 ) << endl ; // MMXIX
    cout << roman ( 1752 ) << endl ; // MDCCLII
}

ostream& operator << ( ostream& o, const roman& r )
{
    struct key { const char* ch ; int val ; } ;
    key z[ ] = {
                { "M", 1000 }, { "CM", 900 }, { "D", 500 }, { "CD", 400 }, { "C", 100 }, { "XC", 90 },
                { "L", 50 }, { "XL", 40 }, { "X", 10 }, { "IX", 9 }, { "V", 5 }, { "IV", 4 }, { "I", 1 }
               } ;
    unsigned long value = r.num ;
    int sz = sizeof ( z ) / sizeof ( z[ 0 ] ) ;
    for ( int i = 0 ; i < sz ; i++ )
    {
        while ( value >= z[ i ].val )
        {
            o << z[ i ].ch ;   value -= z[ i ].val ;
        }
    }
    return o ;
}
```

 respective roman number will be printed out.

How it works: for each key from biggest to smallest, while the value is still ≥ that key, print its letters and subtract. `roman(2019)` makes a temporary object; `cout << roman(2019)` calls the friend `operator<<`.

![Roman dry run](images/07-roman-dryrun.svg)

## File IO

### Char IO

```cpp
#include <fstream>
#include <string>
#include <iostream>
using namespace std ;
int main( )
{
    char ch ;
    string source, target ;
    cout << "Source filename: " ;
    cin >> source ;
    cout << "Target filename: " ;
    cin >> target ;
    ifstream infile ( source ) ;
    ofstream outfile ( target ) ;
    while ( ! infile.eof( ) )     // eof( ) → Returns true on reaching end
    {
        infile.get ( ch ) ;       // ┐ Similar?
        cout << ch ;              // │
        outfile.put ( ch ) ;      // ┘
    }
    infile.close( ) ;
    outfile.close( ) ;
    return 0 ;
}
```

("Similar?" — `cout << ch` and `outfile.put( ch )` both write one char; `<<` is formatted output, `put` is unformatted.)

> ⚠ `while ( ! infile.eof( ) )` runs **one extra time**: `eof()` becomes true only after a `get` has failed, so the last character gets written twice. Correct: `while ( infile.get ( ch ) ) { cout << ch ; outfile.put ( ch ) ; }`.

### Line IO

```cpp
#include <fstream>
#include <string>
#include <iostream>
using namespace std ;
int main( )
{
    string source, target ;
    string str ;
    cout << "Source file name: " ;
    cin >> source ;
    cout << "Target file name: " ;
    cin >> target ;
    ifstream infile ( source ) ;
    ofstream outfile ( target ) ;
    while ( infile )                    // or  while ( ! infile.eof( ) )
    {
        getline ( infile, str ) ;
        outfile << str << endl ;        // Or  outfile.write ( str, str.size( ) ) ;
    }
    infile.close( ) ;
    outfile.close( ) ;
    return 0 ;
}
```

- char - `get( )`, `put( )`
- line - `getline( )`, `write( )`

> ⚠ Same extra-iteration problem: use `while ( getline ( infile, str ) ) outfile << str << endl ;`. And `write` needs a `const char*`: `outfile.write ( str.c_str( ), str.size( ) ) ;` (and it does not add the newline).

### Record IO

```cpp
#include <fstream>
#include <iostream>
using namespace std ;
int main( )
{
    struct Employee
    {
        char name[ 20 ] ;
        int age ;
        float sal ;
    } ;
    Employee e ;

    ofstream outfile ;
    outfile.open ( "EMP.DAT", ios::out | ios::binary ) ;

    char ch = 'Y' ;
    while ( ch == 'Y' || ch == 'y' )
    {
        cout << endl << "Enter data: " ;
        cin >> e.name >> e.age >> e.sal ;
        outfile.write ( reinterpret_cast<const char *> ( &e ), sizeof ( e ) ) ;
        cout << "Add another (Y/N) " ;
        cin >> ch ;
    }
    outfile.close( ) ;

    ifstream infile ;
    infile.open ( "EMP.DAT", ios::in | ios::binary ) ;   // reinterpret_cast<char*> → No const char *

    while ( infile.read ( reinterpret_cast< char * > ( &e ), sizeof ( e ) ) )
    {
        cout << e.name << '\t' << e.age << '\t' << e.sal << endl ;
    }
    infile.close( ) ;
    return 0 ;
}
```

Memory of `e`: `name` 20 bytes (at 401), `age` 4 bytes (at 421), `sal` 4 bytes (at 425) → each record is 28 bytes. `write` takes `const char*` (it only reads your object); `read` takes `char*` (it fills your object).

### Random Access IO

The file is a row of fixed 28-byte records (`20 | 4 | 4`, `20 | 4 | 4`, `20 | 4 | 4`, …).

**Two pointers exist**

- get pointer – position from where next read will happen
- put pointer – position where next write will take place

**Position get pointer**

- `file.seekg ( 56L ) ;  // set at 56th byte`
- `file.seekg ( -28L, ios::cur ) ;  // other reference: beg, end` → Enum consts in `seekdir`

**Position put pointer**

- `file.seekp ( 28L ) ;  // set at 28th byte`
- `file.seekp ( 0L, ios::beg ) ;  // beg, end`

![Record and random access IO](images/08-record-random-io.svg)

> Offsets count from 0, so `seekg ( 56L )` puts the get pointer at the start of the **3rd** record (records start at 0, 28, 56). `seekg ( -28L, ios::cur )` moves back one record. `tellg( )` / `tellp( )` tell the current position.

## exception handling

### Types of Errors

`Errors` → `Syntax`, `Semantic`, `Runtime`

- **Syntax Errors** – Grammatical Errors, Compiler's responsibility
- **Semantic Errors** – Logical errors, Programmer's responsibility
- **Runtime Errors** – Abnormal condition during execution, Prog.'s responsibility

![Error types](images/11-error-types.svg)

### Examples of Runtime Errors

**Runtime errors** – Often called Exceptions

**Example 1**

```cpp
int a, b, c ;
cin >> b >> c ;
a = b / c ;          // c could be 0
```

**Example 2**

```cpp
int a[ 10 ], i ;
cin >> i ;
a[ i ] = 500 ;       // i could be outside 0–9
```

> ⚠ Important: in C++ neither of these **throws** an exception by itself. Integer division by zero and out-of-bounds array writes are *undefined behaviour* (usually a crash or silent memory corruption). You must check and `throw` yourself (as `check()` does below), or use something like `vector::at()`, which throws `out_of_range`.

### Runtime Error Handling

**C style**

- Print error or Return error codes

**Problems**

- Memorizing error codes
- Propogation of error codes from one function to another

**Example**

- `main( ) → f( ) → g( ) → h( ) → z( )`
- Error occurs in `z( )`
- To tackle it in `main( )` - propagation necessary

![Propagation dry run](images/09-propagation-dryrun.svg)

### Exception Handling Mechanism

**C++ Style**

- Manage errors in OO manner
- Represent error in the form of an exception object

**Either Use or Define an exception class**

- Use - Library has readymade exception classes: `overflow_error`, `underflow_error`, `out_of_range`, `bad_cast`, `bad_alloc`
- Define - Inherit it if necessary

**When an exception occurs**

- Create an exception object
- Throw exception object using `throw`
- Catch the thrown exception object using `catch`
- Put suspect code in `try` block

### Using Standard Exception

```cpp
#include <iostream>
#include <stdexcept>
using namespace std ;
void check ( int index, int size )
{
    if ( index < 0 || index >= size )
        throw out_of_range ( "Index out of range" ) ;
}
int main( )
{
    int arr[ ] = { 1, 2, 3, 4, 5 } ;
    try
    {
        int index = 10 ;
        check ( index, 5 ) ;
        int value = arr[ index ] ;     // never reached
        cout << value << endl ;
    }
    catch ( out_of_range& e )
    {
        cerr << e.what( ) << endl ;
    }
    cout << "Carry on program..." ;
    return 0 ;
}
```

Output:

```
Index out of range
Carry on program...
```

`check(10, 5)` throws → the rest of the `try` is skipped → `catch` prints the message (`what()`) → program continues normally after the catch.

### User-defined Exception

```cpp
class myex
{
    public :
        char str[ 100 ] ;
        myex ( char *s )
        {
            strcpy ( str, s ) ;
        }
} ;
```

### Throw Exception

```cpp
#include <iostream>
using namespace std ;
const int MAX = 5 ;
class stack
{
    private :
        int stk [ MAX ] ;
        int top ;
    public :
        stack( )
        {
            top = -1 ;
        }
        void push ( int data )
        {
            if ( top == MAX - 1 )
                throw myex ( "stack full" ) ;
            else
            {
                top++ ;   stk [ top ] = data ;
            }
        }
        int pop( )
        {
            if ( top == -1 )
                throw myex ( "stack empty" ) ;
            else
            {
                int n = stk [ top ] ; top-- ;
                return n ;
            }
        }
} ;
```

### Catch Exception

```cpp
int main( )
{
    stack s ;
    try
    {
        s.push ( 10 ) ; s.push ( 20 ) ;
        s.push ( 30 ) ; s.push ( 40 ) ;
        s.push ( 50 ) ; s.push ( 60 ) ;    // 60 → throw myex ( "stack full" )
        s.push ( 70 ) ; s.push ( 80 ) ;    // never executed
    }
    catch ( myex e )                       // Multiple catch blocks can occur
    {
        cout << e.str ;                    // stack full
    }
}
```

![Stack exception dry run](images/10-stack-exception-dryrun.svg)

> ⚠ To compile with modern C++: `myex ( char *s )` must be `myex ( const char *s )` (a string literal like `"stack full"` is `const char*`), and `#include <cstring>` for `strcpy`. Catch by reference — `catch ( myex& e )` — to avoid a copy (and slicing when you catch a base class). Also, our own class named `stack` clashes with `std::stack` only if `<stack>` is included; fine here.

### noexcept Keyword

```cpp
void fun( ) noexcept
{
    ...
}
```

→ Brings code clarity.

In C++ , noexcept is a specification that tells the compiler (and readers of your code) whether a function is guaranteed not to throw exceptions.

```cpp
void foo() noexcept;   // foo() will not throw
void bar() noexcept(false); // bar() *may* throw
```

> Note: if a `noexcept` function does throw, the exception is not passed to the caller — `std::terminate()` is called and the program ends. `noexcept` also lets the compiler optimise (e.g. `vector` uses a `noexcept` move constructor when it grows).
