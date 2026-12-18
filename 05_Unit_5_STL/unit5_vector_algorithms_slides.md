---
title: "Unit 5: STL — Vector Algorithms Slides"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 5"
category: "slides"
language: "cpp"
source_file: "Vector_Algorithms_Cpp.pptx"
slides: 12
extraction_method: "native_python_pptx"
topics:
  - stl
  - vector
  - sort
  - find
  - reverse
  - count
  - min-max
---

# Unit 5: STL — Vector Algorithms Slides

> **Source:** `Vector_Algorithms_Cpp.pptx` | **Slides:** 12

## Slide 1

FIRST YEAR PROGRAMMING

Vector Algorithms

STL algorithms: sort, find, reverse, count, min and max

40

10

30

10

20

begin()

end()

a vector, and the range the algorithms work on

## Slide 2

What are STL algorithms?

Ready-made functions

Already written and tested. You just call them.

Live in <algorithm>

Add one include line at the top.

Work on a range

You give a start and an end of the data.

```cpp
#include <vector>
#include <algorithm>
using namespace std;

vector<int> v =
    {40, 10, 30, 10, 20};
```

This vector is used on every slide.

2

## Slide 3

begin() and end()

40

0

10

1

30

2

10

3

20

4

begin()

end()

[begin, end)

from begin up to, but not including, end

```cpp
sort(v.begin(), v.end());            // all
sort(v.begin(), v.begin() + 3);      // first 3
```

Every algorithm in this deck takes this pair first.

3

## Slide 4

The six at a glance

| Function | What it does | Gives back |
| --- | --- | --- |
| sort | Puts elements in order | nothing, changes the vector |
| find | Searches for a value | a position (iterator) |
| reverse | Flips the order | nothing, changes the vector |
| count | Counts a value | a number (int) |
| min_element | Finds the smallest | a position (iterator) |
| max_element | Finds the largest | a position (iterator) |

4

## Slide 5

```cpp
sort()

sort(v.begin(), v.end());
```
// 10 10 20 30 40

sort(v.begin(), v.end(), greater<int>());
// 40 30 20 10 10

```cpp
sort changes the vector itself. Add greater<int>() for largest first. It needs #include <functional>.
```

Before

40

10

30

10

20

sort()

10

10

20

30

40

5

## Slide 6

```cpp
find()

auto it = find(v.begin(), v.end(), 30);

if (it != v.end())
    cout << "Index " << it - v.begin();
else
    cout << "Not found";
```

Output   Index 2

40

0

10

1

30

2

10

3

20

4

it

find returns the position of the first match. No match? It returns v.end().

6

## Slide 7

```cpp
reverse()

reverse(v.begin(), v.end());
```
// 20 10 30 10 40

Works in place. The first element swaps with the last, and so on.

Tip: sort, then reverse, gives largest first.

Before

40

10

30

10

20

reverse()

20

10

30

10

40

7

## Slide 8

```cpp
count()

int n = count(v.begin(), v.end(), 10);
cout << n;       // 2

count returns how many elements equal the value. The vector is not changed.
```

40

10

30

10

20

2

times 10 appears

8

## Slide 9

```cpp
min_element and max_element

auto lo = min_element(v.begin(), v.end());
auto hi = max_element(v.begin(), v.end());

cout << *lo;               // 10
cout << *hi;               // 40
cout << hi - v.begin();    // 0
```

40

0

10

1

30

2

10

3

20

4

lo

hi

Ties: the first match wins.

Remember the star. lo is a position. *lo is the smallest value.

9

## Slide 10

Putting it together

```cpp
vector<int> m = {72, 45, 88, 45, 91};

auto lo = min_element(m.begin(), m.end());
auto hi = max_element(m.begin(), m.end());
int  n  = count(m.begin(), m.end(), 45);
cout << *lo << " " << *hi << " " << n;

// 45 91 2
sort(m.begin(), m.end());     // 45 45 72 88 91
auto p = find(m.begin(), m.end(), 88);
cout << p - m.begin();        // 3
reverse(m.begin(), m.end());  // 91 88 72 45 45
```

Lowest

45

Highest

91

45 appears

2 times

88 sits at index

3 (after sort)

10

## Slide 11

Common mistakes

Forgetting the include

Wrong  no #include <algorithm>

Right  #include <algorithm>

Printing the position

```cpp
Wrong  cout << lo;

Right  cout << *lo;
```

Using end() as a value

Wrong  *find(v.begin(),v.end(),99)

Right  if (it != v.end())

Passing the vector

```cpp
Wrong  sort(v);

Right  sort(v.begin(), v.end());
```

11

## Slide 12

Recap

Include <algorithm> and pass a range: v.begin(), v.end().

```cpp
sort and reverse change the vector in place.

find, min_element and max_element give a position. Use * for the value.

count gives a number.
```

Try it yourself

1   Read 6 numbers into a vector, sort them and print them.

2   Search for a number the user types. Print its index or "not found".

3   Print the smallest, the largest and how often a value appears.

12
