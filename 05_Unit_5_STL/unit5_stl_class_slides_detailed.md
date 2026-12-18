---
title: "Unit 5: STL — Detailed Class Slides"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 5"
category: "slides"
language: "cpp"
source_file: "STL_Class_Slides_Detailed.pptx"
slides: 47
extraction_method: "native_python_pptx"
topics:
  - stl
  - vector
  - std-array
  - iterators
  - begin-end
  - rbegin-rend
---

# Unit 5: STL — Detailed Class Slides

> **Source:** `STL_Class_Slides_Detailed.pptx` | **Slides:** 47

## Slide 1

Introduction to STL

Containers and iterators in C++: vector, array, begin(), end(), rbegin(), rend()

```cpp
vector<int>

array<int, 5>
```

begin()

rbegin()

## Slide 2

Unit overview (as per syllabus)

1

1. Introduction to STL

Concept and importance of STL. Overview of the components: containers, iterators and algorithms.

2

2. Containers

Commonly used containers: vector and array. Declaration, initialisation, traversal, insertion, deletion, element access and size-related operations.

3

3. Iterators

Concept of an iterator and its role in container traversal.

4

4. Basic traversal

Traversing a container using begin(), end(), rbegin() and rend().

2

## Slide 3

Learning outcomes

1

Explain

What STL is, why it is used and what its three components do.

2

Write

Programs that declare, initialise and traverse a vector and an array.

3

Apply

Insertion, deletion, element access and size operations on a vector.

4

Use

Iterators with begin(), end(), rbegin() and rend() to traverse containers forward and backward.

3

## Slide 4

What is STL?

STL (Standard Template Library) is a collection of ready-made, generic classes and functions in C++ for storing data and working on it.

Standard

Part of the C++ language itself. It works with every standard compiler.

Template

One definition works for any data type: vector<int>, vector<double>, vector<string>.

Library

Already written, tested and optimised. We only use it, we do not build it.

4

## Slide 5

Why is STL important?

Saves time: no need to write linked lists, dynamic arrays or sorting from scratch
Fewer bugs: library code is tested by thousands of programmers
Faster programs: implementations are carefully optimised
Reusable: the same style of code works for many containers
Standard: code is easy to read for other C++ programmers

Without STL

```cpp
int a[100];
int n = 0;
```
a[n++] = 5;   // you track size
// only 100 elements possible

With STL

vector<int> v;
v.push_back(5);   // size is kept
// grows automatically

5

## Slide 6

STL has three components

Containers

Store the data

vector, array

Iterators

Point to elements and move between them

begin(), end()

Algorithms

Work on the data

sort, find (later)

Analogy: the container is a bookshelf, the iterator is your finger pointing at a book, the algorithm is the task, such as finding a book.

6

## Slide 7

The three components in detail

| Component | Purpose | Examples | Analogy |
| --- | --- | --- | --- |
| Containers | Hold a collection of elements of one type | vector, array, list, set, map | Bookshelf |
| Iterators | Point to an element and move to the next or previous one | begin(), end(), rbegin(), rend() | Finger on a book |
| Algorithms | Ready-made operations on a range of elements | sort, find, count, reverse | The task to do |

Syllabus focus: containers (vector, array) and iterators.

7

## Slide 8

Types of STL containers

Sequence

Elements stay in the order inserted

vector, array, list, deque

Associative

Elements kept by key, fast search

set, map, multiset

Adaptors

Restricted interface over another container

stack, queue, priority_queue

In this unit we study only vector and array, from the sequence family.

8

## Slide 9

Header files and template syntax

| Header | Gives us | Example use |
| --- | --- | --- |
| <iostream> | cin and cout | cout << x; |
| <vector> | the vector container | vector<int> v; |
| <array> | the array container | array<int, 5> a; |

Write using namespace std; once, or write std::vector, std::array every time.

```cpp
#include <iostream>
#include <vector>
using namespace std;
```

9

## Slide 10

Containers: vector

Declaration, initialisation, traversal, insertion, deletion, element access and size

## Slide 11

vector: a dynamic array

Header: #include <vector>
Size is not fixed: it grows with push_back() and shrinks with pop_back()
Elements are stored side by side, so v[i] is instant
Index starts at 0 and the last index is size() - 1
All elements have the same type, written in angle brackets
Memory is managed by the vector itself

A vector of 4 integers

12

[0]

7

[1]

30

[2]

5

[3]

size() = 4
First index = 0
Last index = size() - 1 = 3
v[2] is 30

11

## Slide 12

Declaring and initialising a vector

| Statement | Meaning | Contents |
| --- | --- | --- |
| vector<int> a; | empty vector | (nothing), size 0 |
| vector<int> b(5); | 5 elements, all zero | 0 0 0 0 0 |
| vector<int> c(3, 7); | 3 elements, each 7 | 7 7 7 |
| vector<int> d = {1, 2, 3}; | initialiser list | 1 2 3 |
| vector<int> e(d); | copy of another vector | 1 2 3 |
| vector<string> s = {"ab", "cd"}; | vector of strings | ab cd |

vector<int> v(5) is five zeros. vector<int> v = {5} is one element with value 5.

12

## Slide 13

Program: declaring vectors and printing them

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> a;
vector<int> b(5);
vector<int> c(3, 7);
vector<int> d = {1, 2, 3};
cout << a.size() << " " << b.size() << endl;
for (int x : b) cout << x << " ";
cout << endl;
for (int x : c) cout << x << " ";
cout << endl;
for (int x : d) cout << x << " ";
cout << endl;
```

Output

0 5
0 0 0 0 0
7 7 7
1 2 3

How it works

a is empty, so a.size() is 0
b(5) creates five zeros
c(3, 7) creates 7 7 7
Range-based for prints d

13

## Slide 14

Traversing a vector: three ways

For v = {10, 20, 30} all three print:  10 20 30

1. Index loop

Use when you need the index

```cpp
for (int i = 0; i < v.size(); i++)
    cout << v[i] << " ";
```

2. Range-based for

Shortest; best for reading all elements

```cpp
for (int x : v)
    cout << x << " ";
```

3. Iterator loop

Works for every STL container

for (auto it = v.begin();
     it != v.end(); ++it)
```cpp
    cout << *it << " ";
```

14

## Slide 15

Program: read N numbers and find the sum

```cpp
Headers: <iostream>, <vector>   using namespace std;

int n;
cin >> n;
vector<int> v(n);
for (int i = 0; i < n; i++)
    cin >> v[i];
int sum = 0;
for (int x : v)
    sum += x;
cout << "Sum = " << sum << endl;
```

Input and output

Input:
5
4 8 15 16 23

Output:
Sum = 66

How it works

```cpp
vector<int> v(n) makes room for n numbers
cin >> v[i] reads into each position
```
Range-based for adds every element
Sum = 4 + 8 + 15 + 16 + 23 = 66

15

## Slide 16

Size-related operations

| Function | What it does | Example for v = {1, 2, 3} |
| --- | --- | --- |
| v.size() | number of elements | 3 |
| v.empty() | true (1) if there is no element | 0, because it has elements |
| v.resize(n) | change size to n; new elements are 0 | resize(5) gives 1 2 3 0 0 |
| v.clear() | remove all elements | size becomes 0 |
| v.capacity() | space reserved, never less than size() | may be larger than size() |

Last valid index is v.size() - 1. Never use v[v.size()].

16

## Slide 17

Program: size-related operations

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {1, 2, 3};
cout << v.size() << endl;
cout << v.empty() << endl;
v.resize(5);
for (int x : v) cout << x << " ";
cout << endl;
v.resize(2);
for (int x : v) cout << x << " ";
cout << endl;
v.clear();
cout << v.size() << " " << v.empty() << endl;
```

Output

3
0
1 2 3 0 0
1 2
0 1

How it works

Line 1: size is 3
Line 2: empty() is 0, meaning false
resize(5) adds two zeros at the end
resize(2) keeps only the first two
After clear(): size 0 and empty 1

17

## Slide 18

Element access

| Expression | Meaning | For v = {10, 20, 30} |
| --- | --- | --- |
| v[i] | element at index i, no checking | v[1] is 20 |
| v.at(i) | element at index i, with checking | v.at(1) is 20 |
| v.front() | first element | 10 |
| v.back() | last element | 30 |

front() and back() on an empty vector are undefined. Check empty() first.

These return references, so they can be assigned: v.front() = 5;  v[1] = 25;

18

## Slide 19

Program: accessing and changing elements

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {10, 20, 30, 40};
cout << v[0] << " " << v[2] << endl;
cout << v.at(1) << endl;
cout << v.front() << " " << v.back() << endl;
v[1] = 25;
v.front() = 5;
for (int x : v) cout << x << " ";
cout << endl;
```

Output

10 30
20
10 40
5 25 30 40

How it works

v[0] and v[2] are 10 and 30
at(1) gives 20
front() is 10 and back() is 40
Assignments change v to 5 25 30 40

19

## Slide 20

at() throws an exception, [] does not

Headers: <iostream>, <vector>, <stdexcept>

```cpp
vector<int> v = {1, 2, 3};
try {
    cout << v.at(5) << endl;
} catch (out_of_range& e) {
    cout << "Index out of range" << endl;
}
cout << "Program continues" << endl;
```

Output

Index out of range
Program continues

How it works

v has indexes 0 to 2 only
v.at(5) throws out_of_range
catch handles it and the program goes on
v[5] would give no error, only garbage

20

## Slide 21

Insertion functions

Each row starts from v = {10, 20, 30}

| Statement | Meaning | Result |
| --- | --- | --- |
| v.push_back(40) | add at the end | 10 20 30 40 |
| v.insert(v.begin() + 1, 15) | add before index 1 | 10 15 20 30 |
| v.insert(v.begin(), 5) | add at the front | 5 10 20 30 |
| v.insert(v.end(), 2, 99) | add 2 copies at the end | 10 20 30 99 99 |

insert(position, value) adds the value BEFORE position and shifts later elements right.

21

## Slide 22

How insert() shifts the elements

v.insert(v.begin() + 1, 15)

Before

10

[0]

20

[1]

30

[2]

After

10

[0]

15

[1]

20

[2]

30

[3]

15 is placed here

20 and 30 shift one place right to make room.

Size grows from 3 to 4.

Insert and erase in the middle move elements, so they cost more than push_back and pop_back.

22

## Slide 23

Program: insertion

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {10, 20, 30};
v.push_back(40);
v.insert(v.begin() + 1, 15);
v.insert(v.begin(), 5);
v.insert(v.end(), 2, 99);
for (int x : v) cout << x << " ";
cout << endl;
cout << "Size = " << v.size() << endl;
```

Output

5 10 15 20 30 40 99 99
Size = 8

How it works

push_back: 10 20 30 40
insert at index 1: 10 15 20 30 40
insert at front: 5 10 15 20 30 40
insert 2 copies of 99 at the end
Final size is 8

23

## Slide 24

Deletion functions

Each row starts from v = {5, 10, 15, 20}

| Statement | Meaning | Result |
| --- | --- | --- |
| v.pop_back() | remove the last element | 5 10 15 |
| v.erase(v.begin() + 1) | remove the element at index 1 | 5 15 20 |
| v.erase(v.begin() + 1, v.begin() + 3) | remove indexes 1 and 2 | 5 20 |
| v.clear() | remove all elements | (empty), size 0 |

erase(first, last) removes from first up to, but not including, last.

24

## Slide 25

Program: deletion

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {5, 10, 15, 20, 25, 30};
v.pop_back();
v.erase(v.begin());
v.erase(v.begin() + 1, v.begin() + 3);
for (int x : v) cout << x << " ";
cout << endl;
cout << "Size = " << v.size() << endl;
```

Output

10 25
Size = 2

How it works

pop_back: 5 10 15 20 25
erase first element: 10 15 20 25
erase range [1, 3): removes 15 and 20
Result: 10 25 with size 2

25

## Slide 26

Vector operations at a glance

| Operation | Purpose | Cost (n = size) |
| --- | --- | --- |
| push_back(x) | add at end | fast, usually constant |
| pop_back() | remove last | constant |
| insert(pos, x) | add at position | moves elements, up to n |
| erase(pos) | remove at position | moves elements, up to n |
| v[i], at(i), front(), back() | read or change an element | constant |
| size(), empty() | ask about size | constant |
| clear() | remove everything | up to n |

26

## Slide 27

Containers: array

Fixed-size container with the same easy access functions

## Slide 28

std::array: a fixed-size container

Header: #include <array>
Size is written in the declaration and cannot change
Elements are stored side by side, index starts at 0
Knows its own size: a.size()
Has [], at(), front(), back(), begin(), end()
No push_back, pop_back, insert or erase

```cpp
array<int, 5> a;
array<int, 5> b = {1, 2, 3};
array<int, 3> c = {};
b.fill(7);
```

a: values not defined
b: 1 2 3 0 0
c: 0 0 0
b after fill(7): 7 7 7 7 7

28

## Slide 29

Program: working with std::array

```cpp
Headers: <iostream>, <array>   using namespace std;

array<int, 5> a = {1, 2, 3};
cout << a.size() << endl;
for (int x : a) cout << x << " ";
cout << endl;
a[3] = 40;
a.at(4) = 50;
cout << a.front() << " " << a.back() << endl;
for (auto it = a.begin(); it != a.end(); ++it)
    cout << *it << " ";
cout << endl;
```

Output

5
1 2 3 0 0
1 50
1 2 3 40 50

How it works

size() is 5 as declared
Missing values become 0: 1 2 3 0 0
a[3] and a.at(4) are assigned
begin()/end() work just like in vector

29

## Slide 30

vector versus array

| Feature | vector | array |
| --- | --- | --- |
| Header file | <vector> | <array> |
| Size | changes at run time | fixed in the declaration |
| push_back, pop_back | available | not available |
| insert, erase | available | not available |
| [], at(), front(), back(), size() | available | available |
| begin(), end(), rbegin(), rend() | available | available |
| Use it when | number of elements is not known | number of elements is fixed |

30

## Slide 31

Iterators

Concept of iterators and their role in traversing a container

## Slide 32

What is an iterator?

An iterator points to one element of a container
It works like a pointer: *it gives the element
++it moves to the next element
Same style for every STL container, even ones with no index
Type: vector<int>::iterator, or simply auto
Reverse traversal uses a reverse iterator

```cpp
vector<int> v = {10, 20, 30};
auto it = v.begin();
cout << *it;   // read: 10
```
*it = 99;      // change
++it;          // next element
```cpp
cout << *it;   // 20

auto it = v.begin();
vector<int>::iterator it = v.begin();
```

32

## Slide 33

begin() and end()

v = {10, 20, 30, 40}

10

[0]

20

[1]

30

[2]

40

[3]

past end

begin()

end()

begin() points to the first element, so *v.begin() is 10

end() points one past the last element. Never use *v.end()

33

## Slide 34

Forward traversal with begin() and end()

```cpp
vector<int> v = {10, 20, 30};

for (auto it = v.begin();
```
     it != v.end(); ++it)
```cpp
    cout << *it << " ";
```

| Step | it points to | *it | Prints |
| --- | --- | --- | --- |
| 1 | index 0 | 10 | 10 |
| 2 | index 1 | 20 | 20 |
| 3 | index 2 | 30 | 30 |
| 4 | end() | - | loop stops |

Initialisation: it = v.begin() starts at the first element
Condition: it != v.end() stops after the last element
Update: ++it moves to the next element
Output:  10 20 30

34

## Slide 35

Program: iterator declared with its full type

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {10, 20, 30};
vector<int>::iterator it;
for (it = v.begin(); it != v.end(); ++it)
    cout << *it << " ";
cout << endl;
```

Output

10 20 30

How it works

vector<int>::iterator is the full type
it is declared first, then used in the for
*it reads the current element
auto it = ... is the shorter form

35

## Slide 36

Program: changing elements via iterator

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {1, 2, 3, 4};
for (auto it = v.begin(); it != v.end(); ++it)
    *it = *it * 2;
for (auto it = v.begin(); it != v.end(); ++it)
    cout << *it << " ";
cout << endl;
```

Output

2 4 6 8

How it works

*it = *it * 2 writes into the vector
First loop doubles every element
Second loop only prints them
Result: 2 4 6 8

36

## Slide 37

rbegin() and rend(): reverse traversal

rend

10

[0]

20

[1]

30

[2]

rend()

rbegin()

rbegin() starts at the last element
++it moves towards the front
rend() is before the first element

for (auto it = v.rbegin();
     it != v.rend(); ++it)
```cpp
    cout << *it << " ";
```

Output:
30 20 10

37

## Slide 38

Program: forward and reverse together

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {10, 20, 30, 40};
cout << "Forward: ";
for (auto it = v.begin(); it != v.end(); ++it)
    cout << *it << " ";
cout << endl;
cout << "Reverse: ";
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << " ";
cout << endl;
```

Output

Forward: 10 20 30 40
Reverse: 40 30 20 10

How it works

begin()/end() give the original order
rbegin()/rend() give the reverse order
Both loops use ++it
The vector itself is not changed

38

## Slide 39

Iterator arithmetic

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {10, 20, 30, 40, 50};
auto it = v.begin();
cout << *it << endl;
it = it + 2;
cout << *it << endl;
cout << it - v.begin() << endl;
cout << *(v.end() - 1) << endl;
cout << *(v.begin() + 4) << endl;
```

Output

10
30
2
50
50

How it works

it + 2 jumps two elements ahead
it - v.begin() gives the index
*(v.end() - 1) is the last element
*(v.begin() + 4) is index 4

39

## Slide 40

The four traversal functions

| Function | Points to | Returns | Loop condition |
| --- | --- | --- | --- |
| begin() | first element | iterator | start of forward loop |
| end() | one past the last element | iterator | it != v.end() |
| rbegin() | last element | reverse_iterator | start of reverse loop |
| rend() | one before the first element | reverse_iterator | it != v.rend() |

Never dereference end() or rend(). They do not point to a real element.

40

## Slide 41

Worked examples and revision

Two solved problems, common mistakes, practice questions and a quick check

## Slide 42

Example 1: print in reverse, find the sum

```cpp
Headers: <iostream>, <vector>   using namespace std;

int n;
cin >> n;
vector<int> v(n);
for (auto it = v.begin(); it != v.end(); ++it)
    cin >> *it;
int sum = 0;
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    cout << *it << " ";
    sum += *it;
}
cout << endl << "Sum = " << sum << endl;
```

Input and output

Input:
5
3 8 1 9 4

Output:
4 9 1 8 3
Sum = 25

How it works

Iterators read the input
rbegin()/rend() print reversed
sum = 3+8+1+9+4 = 25

42

## Slide 43

Example 2: remove all occurrences

```cpp
Headers: <iostream>, <vector>   using namespace std;

vector<int> v = {1, 2, 2, 3, 2, 4};
int x = 2;
for (auto it = v.begin(); it != v.end(); ) {
```
    if (*it == x)
```cpp
        it = v.erase(it);
    else
        ++it;
}
for (int y : v) cout << y << " ";
cout << endl;
```

Output

1 3 4

How it works

erase() returns the next valid iterator
So we write it = v.erase(it)
++it only when nothing was erased
2 2 2 removed from the vector gives 1 3 4

43

## Slide 44

Common mistakes

1

Dereferencing end()

*v.end() is undefined. The last element is *(v.end() - 1).

2

Index out of range

v[5] on a 3-element vector gives no error. at() throws an exception.

3

Erasing inside a loop

erase() invalidates the iterator. Use it = v.erase(it).

4

(5) is not {5}

vector<int> v(5) is five zeros. vector<int> v = {5} is one element.

5

size() - 1 on empty vector

size() is unsigned, so 0 - 1 becomes a huge number. Check empty() first.

6

--it on a reverse loop

With rbegin()/rend() always use ++it. The reverse iterator already moves backwards.

44

## Slide 45

Practice questions from the question bank

| Level | Coding questions | Skills practised |
| --- | --- | --- |
| Warm-up | Q1, Q2, Q3, Q11 | forward and reverse printing, sum, front(), back(), size() |
| Easy | Q4, Q5, Q10, Q12, Q13, Q14, Q17, Q18 | max/min, even/odd count, at(), array, swap, search |
| Medium | Q6, Q7, Q8, Q9, Q19, Q20 | insert, erase, pop_back, push/pop queries, append, prefix sums |
| Challenge | Q15, Q16 | remove all occurrences, palindrome with begin() and rbegin() |

Also attempt all 30 MCQs, then check with the answer key.

45

## Slide 46

Quick check

Question 1

```cpp
vector<int> v(3, 7);
v.push_back(1);
cout << v.size();
```

Your answer:

Question 2

```cpp
vector<int> v={1,2,3,4};
for (auto it=v.rbegin();
```
   it!=v.rend(); ++it)
```cpp
  cout << *it << " ";
```

Your answer:

Question 3

```cpp
vector<int> v={5,6,7};
v.erase(v.begin());
```
// What is in v now?

Your answer:

46

## Slide 47

Key takeaways

1

STL = containers + iterators + algorithms

2

vector can grow and shrink; array has a fixed size

3

push_back, pop_back, insert, erase, at, front, back, size, empty

4

begin()/end() go forward, rbegin()/rend() go backward

5

erase() returns the next valid iterator, so use it = v.erase(it)
