# Notes

## Polymorphism

![Polymorphism tree](images/01-polymorphism-tree.svg)

```
                 Polymorphism
          ┌───────────┴────────────┐
  One Thing, Several Forms   One Action, Different Activities
          │                        │
  Compile-time Polymorphism   Run-time Polymorphism
```

---

### Compile-Time Polymorphism

**One thing, several forms** → done using

- **Function Overloading**
  ```cpp
  i = abs ( -24 ) ;
  a = abs ( 1.5f ) ;
  l = abs ( -12L ) ;
  ```
- **Operator Overloading**
  ```cpp
  int l, j, k ;
  k = l + j ;
  Comp c1, c2, c3 ;
  c3 = c1 + c2 ;
  ```

- **Binding** – Deciding which function to call
- **Compile time polymorphism** – Binding done during compilation

### Run-Time Polymorphism

**One Action** → **Mouse Click** → **Different Activities** → **Close Window** / **Display Menu**

(Example on slide: Notepad — clicking the `X` closes the window, clicking `File` displays the File menu with New, New Window, Open…, Save, Save As…, Page Setup…, Print…, Exit. Same action — a click — but different activity.)

- **Action** – Function call
- **Activity** – Execute different functions at different times
- **Run time Polymorphism** – Binding is done at run-time

### Problem

A Paint-like app draws rectangles and circles (ellipses) on a canvas, in any order. Class design: `Circle` and `Rectangle` are both derived from `Shape`.

**Requirements**

- App should be able to draw Rectangles & Circles
- Order of drawing should be preserved

**Solution**

- Inheritance, Upcasting, Virtual Function

Already seen Inheritance , now we will see Polymorphism and Upcasting!!

---

### Upcasting — without `virtual`

```cpp
#include <iostream>
using namespace std ;
class Shape
{
    public :
        void draw( )
        {
            cout << "Shape" ;
        }
} ;
class Circle : public Shape
{
    public :
        void draw( )
        {
            cout << "Circle" ;
        }
} ;
class Rectangle : public Shape
{
    public :
        void draw( )
        {
            cout << "Rectangle" ;
        }
} ;
int main( )
{
    Shape *p ;
    Circle c ;
    Rectangle r ;
    p = &c ;  // no error        ← Upcasting
    p -> draw( ) ;               // Shape
    p = &r ;                     // ← Upcasting
    p -> draw( ) ;               // Shape
}
```

**Type of p binds the call.**

Storing an object of derived class object in pointer to base is called as `Upcasting`.

Both here will show `Shape` as output because type of pointer is `Shape` class. To show different output we use `virtual`!!

### With `virtual`

```cpp
#include <iostream>
using namespace std ;
class Shape
{
    public :
        virtual void draw( )     // virtual → Keyword
        {
            cout << "Shape" ;
        }
} ;
class Circle : public Shape
{
    public :
        void draw( )
        {
            cout << "Circle" ;
        }
} ;
class Rectangle : public Shape
{
    public :
        void draw( )
        {
            cout << "Rectangle" ;
        }
} ;
int main( )
{
    Shape *p ;
    Circle c ;
    Rectangle r ;
    p = &c ;  // no error
    p -> draw( ) ;               // Circle
    p = &r ;
    p -> draw( ) ;               // Rectangle
}
```

**Contents of p binds the call.**

![Upcasting with and without virtual](images/02-upcasting-virtual-dryrun.svg)

Almost same code ,just putting virtual keyword!!

>Note:If function not declared virtual ,Type of object helps to bind the call ,if declared as virtual then contents of pointer helps to bind the call

> ⚠ Wording: "Type of object" here means the **type of the pointer** (`Shape*`), exactly as the slide says "Type of p binds the call".

How this happens?? automatically general answer ,but in programming nothing happens automatically. (Answer: VPTR + VTABLE — see below.)

### Pure Virtual function

```cpp
#include <iostream>
using namespace std ;
class Shape                              // → Abstract class
{
    public :
        virtual void draw( ) = 0 ;       // → Pure virtual fun
} ;
class Circle : public Shape
{
    public :
        void draw( )
        {
            cout << "Circle" ;
        }
} ;
class Rectangle : public Shape
{
    public :
        void draw( )
        {
            cout << "Rectangle" ;
        }
} ;
int main( )
{
    Circle c1, c2, c3, c4, c5 ;
    Rectangle r1, r2, r3, r4, r5 ;
    Shape *p[ 10 ] = { &c1, &r4, .. } ;
    for ( int i = 0 ; i <= 9 ; i++ )
        p[ i ] -> draw( ) ;              // Order preserved
}                                        // Same action, Different activity
```

> ⚠ The slide writes `using namepace std ;` — typo for `namespace`. And `{ &c1, &r4, .. }` means "fill all 10 addresses in the order you want them drawn" — every one of the 10 must be filled, otherwise the empty ones are `nullptr` and `p[i]->draw()` would crash.

![Pure virtual array dry run](images/03-pure-virtual-array-dryrun.svg)

(Spaces between the outputs in the SVG are only for readability; the program prints them joined.)

We mark function as virtual and assign that function as 0 this is just grammar telling that this is pure virtual function.

We cannot create object of `Abstarct class` but can create pointer of that class. so `Shape *` is fine but not `Shape s;`

A class can have `many pure virtual function`!!Also along with pure function we can have any number of functions.

### Imp — Moral…

**Upcasted pointer**

- `Base *b ; Derived d ; b = &d ;`

**Abstract class**

- Contains at least one pure virtual function
- May contain non-virtual function
- Object creation not possible

**Virtual function mechanism**

- Call through an Upcasted pointer
- If function signatures are same
  - Base class version if non-virtual
  - Derived class version if virtual

**A virtual function is early bound if called through object**

**A virtual function is late bound if called thro pointer (upcasted or not)**

Here above `Virtual Function mech` if 1st two points met the Base class function be called if function is not virtual else if it is virtual then Derived class be called.

> Extra: a call through a **reference** (`Shape &s = c; s.draw();`) is also late bound — references behave like pointers here. Also, a derived class that does not override every pure virtual function is itself abstract.

## Sizes

### Surprised?

```cpp
class Ex
{
} ;

int main( )
{
    Ex e1, e2 ;
    cout << sizeof ( e1 ) ;
    cout << sizeof ( e2 ) ;      // 1  1
}
```

**Every object is of non-zero bytes.**

```cpp
class Ex
{
    public :
        virtual void f( )
        {
        }
} ;
int main( )
{
    Ex e1, e2 ;
    cout << sizeof ( e1 ) ;
    cout << sizeof ( e2 ) ;      // 8  8
}
```

**Every object with a virtual function has a VPTR.**

![Object sizes with VPTR](images/04-object-sizes-vptr.svg)

On left even though `Ex` has no data members we created object of it so To get memory a min of 1B is given to Empty class.

Now if you put a virtual function in class you see size is 8. even though no data memebers. You remove `virtual` keyword size again will be 1.

If you add `int ` data member than on right you get `12` as output.

> ⚠ Correction: on a 64-bit build you get **16**, not 12 — VPTR (8) + int (4) = 12, then padding to a multiple of 8 (the pointer's alignment) makes it 16. On a 32-bit build the VPTR is 4 bytes, so the sizes are 4 and 8. (Real output also prints `11` / `88` joined, since there is no space or `endl`.)

### VTABLE And VPTR

**VTABLE**

- One per class
- Contains addresses of only Virtual functions

**VPTR**

- One per object
- Present only if class contains a virtual function
- VPTR always points to VTABLE

**What does VPTR point to**

- Circle object's VPTR points to Circle class's VTABLE
- Rect object's VPTR points to Rect class's VTABLE

### VTABLE example

```cpp
class Shape
{
    public :
        virtual void draw1( )
        {
        }
        virtual void draw2( )
        {
        }
} ;
class Circle : public Shape
{
    public :
        void draw1( )
        {
        }
        void draw2( )            // Once virtual, Always virtual
        {
        }
} ;
int main( )
{
    Shape *p ;
    Shape q ; Circle c ;
    p = &q ;
    p -> draw2( ) ;              // → Slot no. 2
    p = &c ;
    p -> draw2( ) ;              // → Slot no. 2
}
```

Memory picture on the slide (addresses are examples):

| | value | at |
|---|---|---|
| `p` (first) | 100 | |
| `q` → VPTR | 60 | 100 |
| VTABLE of Shape | `&Shape::draw1`, `&Shape::draw2` | 60 |
| `p` (later) | 200 | |
| `c` → VPTR | 40 | 200 |
| VTABLE of Circle | `&Circle::draw1`, `&Circle::draw2` | 40 |

**Base class order used for all VTables** — `draw1` is slot 1 and `draw2` is slot 2 in every VTABLE of this hierarchy, so `p->draw2()` is compiled as "call whatever is in slot 2 of the VTABLE that `p`'s object points to".

![VTABLE dry run](images/05-vtable-vptr-dryrun.svg)

Slot no2 of Vatble will be called.

Once a function is virtual in base class then it will be virtual in all child classes .

VTable has adress of all virtual function.

---

## Early and late Bindings

**Early Binding**

- If call is made using object

**When called using object**

- No late binding even if function is virtual

**Late binding**

- There must be Inheritance
- Function sign in Base and Derived must be same
- In Base class function must be virtual
- Call must be made using pointer

![Binding decision](images/06-binding-decision.svg)

Virtual function does not decide late binding it is the above condition which tells whether late or early binding happens or not.

Let us see cases when we cannnot tell at compile time which fucntion will be called.

### Show Me The Cases

**Case I**

```cpp
int main( )
{
    Shape q ;
    Circle c ;
    int a ;
    cin >> a ;
    if ( a == 1 )
        fun ( &q ) ;
    else
        fun ( &c ) ;
}
void fun ( Shape *p )
{
    p -> Draw2( ) ;
}
```

**Case II**

```cpp
int main( )
{
    Shape s1, s2 ;
    Circle c1, c2 ;
    Shape *p[ ] = { &s1, &c1, &s2, &s2 } ;
    for ( int i = 0 ; i < 4 ; i++ )
        fun ( p[ i ] ) ;
}
void fun ( Shape *p )
{
    p -> Draw2( ) ;
}
```

> ⚠ `Draw2` should be `draw2` (C++ is case-sensitive). Also `fun` must be declared before `main` (or defined above it) to compile.

This(Left one) p->Draw2() will be bound at runtime as at runtime we decide which object be bounded.

Also same at right one ,at runtime we get to know which one p is bound to.

Let practise a bit.

### Case I — calls through objects

Classes used in all the next cases:

```cpp
class base
{
    void h( ) ;
    virtual void f( ) ;
    virtual void g( ) ;
} ;
class der1 : public base
{
    void h( ) ;
    virtual void f( ) ;
} ;
class der2 : public der1
{
    virtual void x( ) ;
    virtual void g( ) ;
    virtual void f( ) ;
} ;
```

```cpp
main( ) { base b ;  b.h( ) ;  b.f( ) ;  b.g( ) ; }          // base::h  base::f  base::g
main( ) { der1 d1 ; d1.h( ) ; d1.f( ) ; d1.g( ) ; }         // der1::h  der1::f  base::g
main( ) { der2 d2 ; d2.h( ) ; d2.f( ) ; d2.g( ) ; d2.x( ) ; } // der1::h  der2::f  der2::g  der2::x
```

**All types known — All calls early bound.**

Here all are early bounded as no pointer in here.As no pointer so we know which object it is bounded to so we know at compile time which one to call.

der d2.h() is not in der2, so will go to der1. All other will be executed in der2.

Early binding is called as `static binding` and late binding is also called as `dynamic binding`.

### Case II — base pointer

```cpp
main( )
{
    base *b ;
    der1 d1 ;
    b = &d1 ;
    b -> h( ) ;      // Early Bound → base::h
    b -> f( ) ;      // VTABLE of der1: &der1::f → der1::f
    b -> g( ) ;      // VTABLE of der1: &base::g → base::g
}
main( )
{
    base *b ;
    der2 d2 ;
    b = &d2 ;
    b -> h( ) ;      // Early Bound → base::h
    b -> f( ) ;      // VTABLE of der2: &der2::f
    b -> g( ) ;      // VTABLE of der2: &der2::g
    b -> x( ) ;      // ✖ (VTABLE of der2 has &der2::x, but still error)
}
```

VTABLEs: base → `&base::f, &base::g` · der1 → `&der1::f, &base::g` · der2 → `&der2::f, &der2::g, &der2::x`.

![Case II dry run](images/07-case2-dryrun.svg)

Above in case-2 we have Vtable .Early binding is easy as no virtual function h().

in top main() b has der1 so f() and g() of der1 is called . This Pointer will have which object is defined at runtime as object is made at runtime.b->g() goes to Vtable of der1 which has function of base class.

In later main,we have f() ,g(),x() ,`x() is not virtual in base class`.so we cannot call x() from here , will get compilation error. 

Yes you make der3 and there you make virtual function x() and then call x() from der3 object you will be able to call.

> ⚠ More precisely: in the top main only `f()` comes from der1 — `g()` resolves to `base::g` (der1 didn't override g), as your next sentence says. And `x()` is not just "not virtual" in base — it **doesn't exist** in base at all. The compiler checks names using the pointer's type (`base*`), so `b->x()` is a compile error even though der2's VTABLE has a slot for x. Calling `x()` through a `der2` object or a `der2*` works.

### Case III — `der1` pointer

```cpp
main( )
{
    der1 *d ;
    der2 d2 ;
    d = &d2 ;
    d -> h( ) ;      // der1::h (h not virtual → early bound, uses pointer type der1)
    d -> f( ) ;      // &der2::f
    d -> g( ) ;      // &der2::g
    d -> x( ) ;      // ✖
}
```

See here x() cannot be called again as x() is not defined virtual in der1. 

> ⚠ Same point: `x()` is not declared in der1 at all, so a `der1*` can't see it. (If der1 had even a non-virtual `x()`, the call would compile and run `der1::x`.)

### Case IV — no inheritance

```cpp
class base { void h( ) ; virtual void f( ) ; virtual void g( ) ; } ;
class der1 { void h( ) ; virtual void f( ) ; } ;      // NOT derived from base

main( )
{
    base *b ;
    der1 d1 ;
    b = ( base* ) &d1 ;
    b -> h( ) ;      // base::h  (early bound)
    b -> f( ) ;      // slot 1 of der1's VTABLE → &der1::f
    b -> g( ) ;      // slot 2 doesn't exist in der1's VTABLE → Undefined behavior
}
```

`b = static_cast < base * > &d1 ;` → **Compiler error if no Inheritance**.

![Cases at a glance](images/08-cases-table.svg)

Here no inheritance ,So virtual function not work here ,`draw Vtable always`!!

> ⚠ The whole of Case IV is undefined behaviour, not only `b->g()` — `b->f()` "working" is just luck of the layout. Correct syntax is `static_cast < base * > ( &d1 )` (with brackets); use `static_cast`/`dynamic_cast` instead of C-style casts so the compiler stops you.

Now let us see dimond problem.

### Diamond problem — object layout

Top: `Base (int b, show( ))` ← `Derived1 (int d1, show( ))`, `Derived2 (int d2, show( ))` ← `Derived3 (int d12, show( ))`, with virtual inheritance, `show()` **not** virtual:

`der3` = `d1 | vbptr | d2 | vbptr | d12 | b` → **40 bytes**, both vbptrs → `Offset: 36`.

Bottom: same, but `Base` has `virtual show( )`:

`der3` = `vptr | vptr | vptr | vptr | d12 | d1 | d2 | b` → **48 bytes**, the vptrs → `&Derived3::s Offset: 44`, `&Derived1::s Offset: 44`, `&Derived2::s Offset: 44`, `&Base::s`.

![Diamond layout](images/09-diamond-layout.svg)

vbptr-->Virtual base pointer

vbptr points to where Base b object is present offset to that from starting of class.

Once you made Show as virtual there be no `vbptr`

> ⚠ These layouts are what one compiler (MSVC-style, 64-bit) shows; they are not fixed by the C++ standard. Sizes and order change between compilers — e.g. GCC/Clang never use a separate vbptr; they always keep the virtual-base offset inside the vtable. So remember the idea (a hidden pointer tells where the single shared `b` lives), not the exact numbers.
