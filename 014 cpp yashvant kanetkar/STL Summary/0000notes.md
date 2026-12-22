

![What each container is built on](images/02-container-internals.svg)

## Containers

### Vector

**Implementation:** Vector is implemented as a dynamic array

**Operations:**

```cpp
# include <vector>
std::vector<int> vec ;                  // declaration
vec.push_back ( 10 ) ;                  // insert at the end - amortized O(1)
vec.size( ) ;                           // get number of elements - O(1)
vec.insert ( vec.begin( ) + i, 20 ) ;   // insert at index i (0-based) - O(n)
vec .erase ( vec.begin( ) + i ) ;       // remove at index i (0-based) - O(n)
vec.pop_back( ) ;                       // remove last element - O(1)
vec.clear( ) ;                          // remove all elements - O(n)
```

**Time Complexity:**

- Access - O(1)
- Insert/Delete at end - O(1) amortized
- Insert/Delete elsewhere - O(n)
- Search - O(n)

![Vector growth dry run](images/01-vector-growth-dryrun.svg)

> "Amortized O(1)": when the array is full, `push_back` allocates a bigger block (usually ×1.5 or ×2) and moves everything — that one push is O(n), but it happens so rarely that on average each push is O(1). Use `vec.reserve(n)` if you know the size in advance.

### List

**Implementation:** List is implemented as a doubly linked list

**Operations:**

```cpp
# include <list>
std::list<int> ls ;          // declaration
ls.push_back ( 10 ) ;        // insert at the end - O(1)
ls.push_front ( 20 ) ;       // insert at the beginning - O(1)
ls.pop_back( ) ;             // remove last element - O(1)
ls.pop_front( ) ;            // remove first element - O(1)
ls.size( ) ;                 // get number of elements - O(1)
ls.front( ) ;                // get first element - O(1)
ls.back( ) ;                 // get last element - O(1)
ls.clear( ) ;                // remove all elements - O(n)
```

**Time Complexity:**

- Access - O(n)
- Insert/Delete at end - O(1)
- Insert/Delete elsewhere - O(n)
- Search - O(n)

> Note: "elsewhere O(n)" counts the walk to reach the position. If you already have an iterator to the spot, `ls.insert(it, x)` / `ls.erase(it)` is **O(1)** — that's the main advantage of a list. No `ls[i]` (no random access).

### Set

**Implementation:** Set is implemented as a balanced binary search tree (Red-Black Tree)

**Operations:**

```cpp
#include <set>
std::set <int> s ;       // declaration
s.insert (1) ;           // insert an element - O(log n)
s.find (1) ;             // find an element - O(log n)
s.erase (1) ;            // remove an elements - O(log n)
s.clear( ) ;             // remove all elements - O(n)
s.size( ) ;              // get the number of elements - O(1)
```

**Time Complexity:**

- Insert - O(log n)
- Delete - O(log n)
- Search - O(log n)

(Elements are kept **sorted** and **unique**; `multiset` allows duplicates.)

### Map

**Implementation:** Map is implemented as a balanced binary search tree (Red-Black Tree)

**Operations:**

```cpp
#include <map>
std::map<int, int> m ;       // declaration
m[ 1 ] = 2 ;                 // insert or update a key-value pair - O(log n)
m.emplace ( 1, 2 ) ;         // insert a key-value pair - O(log n)
m.find ( 1 ) ;               // find an element by key - O(log n)
m.erase ( 1 ) ;              // remove an element by key - O(log n)
m.clear( ) ;                 // remove all elements - O(n)
```

**Time Complexity:**

- Insert - O(log n)
- Delete - O(log n)
- Search by key - O(log n)

> Note: `m[k]` **inserts** a default value if `k` is missing (even when you only read it); use `m.find(k)` or `m.count(k)` to just check. `emplace` does nothing if the key already exists.

### Unordered Set

**Implementation:** Unordered Set is implemented as a hash table

**Operations:**

```cpp
# include <unordered_set>
std::unordered_set<int> us      // declaration
us.insert (1 ) ;                // insert an element - Average : O(1), Worst : O(n)
us.find ( 1 ) ;                 // find an element - Average : O(1), Worst : O(n)
us.erase ( 1 ) ;                // remove an element - Average : O(1), Worst : O(n)
us.clear( ) ;                   // remove all elements - O(n)
us.size( ) ;                    // get the number of elements - O(1)
```

**Time Complexity:**

- Insert - Average : O(1), Worst : O(n)
- Delete - Average : O(1), Worst : O(n)
- Search - Average : O(1), Worst : O(n)

> ⚠ The declaration line is missing its `;` — `std::unordered_set<int> us ;`.

### Unordered Map

**Implementation:** Unordered map is implemented as a hash table

**Operations:**

```cpp
# include <unordered_map>
std::unordered_map<int, int> um ;   // declaration
um[ 1 ] = 2 ;                       // insert or update a key-value pair - Average : O(1), Worst : O(n)
um.emplace ( 1, 2 ) ;               // insert a key-value pair - Average : O(1), Worst : O(n)
um.find ( 1 ) ;                     // find an element by key - Average : O(1), Worst : O(n)
um.erase ( 1 ) ;                    // remove an element by key - Average : O(1), Worst : O(n)
um.clear( ) ;                       // remove all element - O(n )
um.size( ) ;                        // get the number of element - O(1)
```

**Time Complexity:**

- Insert - Average : O(1), Worst : O(n)
- Delete - Average : O(1), Worst : O(n)
- Search by key - Average : O(1), Worst : O(n)

![unordered_map dry run](images/06-unordered-map-dryrun.svg)

(Worst case O(n) happens when many keys land in the same bucket.)

### Stack

**Implementation:** Stack is implemented as a deque

**Operations:**

```cpp
# include <stack>
std::stack<int>st ;      // declaration
st.push (10 ) ;          // push an element - O(1)
st.pop( ) ;              // pop an element - O(1)
st.top( ) ;              // get the top element - O(1)
st.size( ) ;             // get the number of element - O(1)
st.empty( ) ;            // check if the stack is empty - O(1)
st.clear( ) ;            // remove all elements - O(n)
```

**Time Complexity:**

- Push - O(1)
- Pop - O(1)
- Top - O(1)

### Queue (queue)

**Implementation:** Queue is implemented as a deque

**Operations:**

```cpp
# include <queue>
std::queue<int>q ;       // declaration
q.push (10) ;            // enqueue an element - O(1)
q.pop( ) ;               // dequeue an element - O(1)
q.front( ) ;             // get the front element - O(1)
q.size( ) ;              // get the number of elements - O(1)
q.empty( ) ;             // check if the queue is empty - O(1)
q.clear( ) ;             // remove all elements - O(n)
```

**Time Complexity:**

- Eqnque - O(1)
- Deque - O(1)
- Front - O(1)

### Priority Queue

**Implementation:** Priority _queue is implemented as a heap

**Operations:**

```cpp
# include <queue>
std: : priority queue <int>pq ;    // declaration
pq.push (10 ) ;                    // insert an element - O(log n)
pq.pop( ) ;                        // remove the top element - O(log n)
pq.top( ) ;                        // get the top element - O(1)
pq.size( ) ;                       // get the number of element - O(1)
pq.empty( ) ;                      // check if the priority queue is empty - O(1)
pq.clear( ) ;                      // remove all elements - O(n)
```

**Time Complexity:**

- Insert - O(log n)
- Delete - O(log n)
- Max - O(log n)
- Get Max - O(1)

![Priority queue dry run](images/05-priority-queue-dryrun.svg)

> ⚠ Corrections for stack / queue / priority_queue:
> - **None of them has `clear( )`** — those lines don't compile. Empty them with `while ( !st.empty( ) ) st.pop( ) ;` or assign a new one: `st = stack<int>( ) ;`.
> - `queue` also has `q.back( )`. "Eqnque/Deque" = Enqueue/Dequeue.
> - Correct spelling: `std::priority_queue<int> pq ;` (underscore, no space in `std::`).
> - `priority_queue` is a **max**-heap by default (top = largest). Min-heap: `priority_queue<int, vector<int>, greater<int>> pq ;`. "Max - O(log n)" means removing the max (= pop); reading it (`top`) is O(1).
> - `stack`/`queue` use `deque` by default but are *adaptors* — you can choose another container, e.g. `stack<int, vector<int>>`.

![Complexity table](images/03-complexity-table.svg)

## Algorithm

### Sort

By default, it sorts in ascending order, algorithm used is Introsort

```cpp
# include <algorithm>
std::sort ( vec.begin( ), vec.end( ) ) ;                        // ascending order
std::sort ( vec.begin( ), vec.end( ), std::greater<int>( ) ) ;   // descending order
```

Time Complexity - O(n log n)

(Introsort = quicksort that switches to heapsort if recursion gets too deep, and insertion sort for tiny ranges.)

### Binary Search

The array must be sorted

```cpp
std: : binary_search ( vec.begin( ), vec.end( ), val ) ;
```

Time Complexity - O(n log n)

> ⚠ Binary search is **O(log n)**, not O(n log n) (O(n log n) is the cost of sorting first). It returns only `true`/`false`; use `lower_bound` to get the position. Spelling: `std::binary_search`.

### Lower Bound and Upper Bound

The array must be sorted

```cpp
auto lb = std::lower_bound ( vec .begin( ), vec .end( ), val ) ; // not less than val
auto ub = std::upper_bound ( vec.begin( ), vec .end( ), val ) ; // greater than val
```

Time Complexity - O(log n)

![lower/upper bound dry run](images/04-lower-upper-bound-dryrun.svg)

Both return **iterators**; index = `lb - vec.begin( )`. If no such element, they return `vec.end( )`.

### Max Element and Min Element

Returns an iterator to the maximum/minimum element.

```cpp
auto max_it = std::max_element ( vec. begin( ), vec.end( ) ) ;
auto min_it = std::min_element ( vec. begin( ), vec.end( ) ) ;
```

Time Complexity - O(n)

(Use `*max_it` to get the value.)

## Utlities

### Pair

Simple container to store two values

```cpp
# include <utility>
std::pair<int, int> p = { 1, 2 } ;      // p.first = 1, p.second = 2
```

### Tuple

Generalization of pair to hold more than two items.

```cpp
# include <tuple>
std::tuple<int, char, double> t = { 1, 'a', 2 .0} ;    // get<0>(t) = 1, get<1>(t) = 'a', get<2>(t) = 2.0
```

### Swap

Exchange the values of two variables. Time complexity - O(1)

```cpp
std::swap ( a, b ) ;
```

### Reverse

Reverse the elements of a container. Time complexity - O(n ).

```cpp
std::reverse ( vec, begin( ), vec,end( ) ) ;
```

### Fill

Assigns the given value to the elements in the range. Time complexity - O(n).

```cpp
std::fill (vec.begin( ), vec.end( ).val ) ;
```

### Count

Count the number of occurrences of a value in a range.

```cpp
std::count ( vec.begin( ), vec, end( ), val ) ;
```

### Memory Set

Fill the first n bytes of the memory area pointed to by ptr with the constant byte val. Time complexity - O(n).

```cpp
# include <cstring>
std::memset ( ptr, val,n ) ; // entire with val std: : memset ( ptr, -1, sizeof (ptr) ) ;
```

### Min and Max

Returns the minimum / maximum of two values.

```cpp
std::min (a, b) ;
std::mix (a, b ) ;
```

### Absolute

Returns the absolute value of a number.

```cpp
std : : abs ( val ) ;
```

### String Stream

Used to manipulate strings as if they were input/output streams.

```cpp
# include <sstream>
std::stringatream ss ;
ss << "Hello" ;
ss >> str ;
```

### String Functions

`stoi, stol, stoll, stoul, stoull, stof, stod stold`: Convert string to integer/long/long long/ unsigned long/ unsigned long long/ float/ double/long double

`to_string( )` - Convert number to string

`getline( )` - Read a line from input stream

```cpp
std::stol ( "10" ) ;
std::to_string ( 10 ) ;
std::getline ( std::cin, str ) ;
```

> ⚠ Typos on the utility slides — the correct forms are:
> - `std::reverse ( vec.begin( ), vec.end( ) ) ;` (dots, not commas)
> - `std::fill ( vec.begin( ), vec.end( ), val ) ;` (comma before `val`)
> - `std::count ( vec.begin( ), vec.end( ), val ) ;` — O(n)
> - `std::max ( a, b ) ;` (not `mix`)
> - `std::stringstream ss ;` (not `stringatream`)
> - `std::tuple … = { 1, 'a', 2.0 } ;` and `std::abs`, `std::memset` (no spaces in `std::`)
> - `memset ( ptr, -1, sizeof (ptr) )` fills only `sizeof(ptr)` bytes = the size of a **pointer** (8), not the array. For an array use `sizeof ( arr )`, or `n * sizeof ( arr[0] )` through a pointer. `memset` sets **bytes**, so it only works for ints with `0` or `-1`; use `std::fill` for other values.
> - `std::swap` is O(1) for single values (it moves); for whole arrays it is O(n).
