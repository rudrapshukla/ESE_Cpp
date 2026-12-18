---
title: "Unit 5: Standard Template Library (STL) — Lecture Slides"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 5"
category: "slides"
language: "cpp"
source_file: "unit-5.pdf"
pages: 15
extraction_method: "native_pypdf"
topics:
  - stl
  - containers
  - iterators
  - algorithms
  - vector
  - array
---

# Unit 5: Standard Template Library (STL) — Lecture Slides

> **Source:** `unit-5.pdf` | **Pages:** 15

## Slide 1

Unit 5: Standard Template Library
Md Firoz Alam
Programming for Problem Solving using C++
Department of Computer Science and Engineering
KIET Deemed To Be University
August 2026
Md Firoz Alam (KIET) C++ Unit 5 August 2026 1 / 15

## Slide 2

Where This Unit Sits in the Course
Unit 5 — Standard Template Library
Ready-made containers and algorithms
21 hours of lectures
Unit 2
Arrays & Pointers
Unit 3
Functions & Recursion
Unit 4
Strings & Structures
Unit 5
Standard Template Library
Unit 5
Standard Template Library
Four units, 21 hours each — 105 lecture hours in total.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 2 / 15

## Slide 3

Unit 5 at a Glance 21 hours
Topics
• Introduction to STL and its components
• Containers, iterators, algorithms
• vector — the dynamic array
• array — the safe fixed array
• Basic operations: insert, delete, traverse
• Algorithms: sort, find, count, reverse,
min_element, max_element
One-line summary
Everything you hand-coded in Units 2–4 —
resizing, searching, sorting — already
exists, tested and fast. STL is that library.
You still need to know how it works underneath.
That is why the arrays came first.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 3 / 15

## Slide 4

The Three Parts of STL
Containers
hold the data
vector, array, list, map
Iterators
point into a container
begin(), end()
Algorithms
do the work
sort, find, count
The iterator is the glue: because every container offers
the same kind of iterator, one sort works on all of them.
Why this design matters
Without iterators, the library would need sortVector, sortList, sortArray... With them, there is a single
sort(first, last).
Md Firoz Alam (KIET) C++ Unit 5 August 2026 4 / 15

## Slide 5

vector — An Array That Grows
```cpp
#include <vector>
vector<int> v; // empty
vector<int> w = {4,9,2}; // with values
vector<int> z(5, 0); // five zeros
```
v.push_back(10); // add at the end
v.pop_back(); // remove the last one
```cpp
cout << v.size(); // how many
cout << v[0] << v.at(0); // at() checks the range, [] does not
```
v.clear(); if (v.empty()) ...
4
[0]
9
[1]
2
[2]
push_back(7)
4 9 2 7
[3]
size grows automatically — no new/delete
Compare with Unit 2: a raw array’s size is fixed at declaration. A vector reallocates for you and frees its own
memory.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 5 / 15

## Slide 6

array — A Fixed Array With Manners
```cpp
#include <array>
array<int, 5> a = {4, 9, 2, 7, 5}; // size is part of the type
```
a.size(); // 5 -- a raw array cannot tell you this
a.at(7); // throws instead of corrupting memory
```cpp
a.front(); a.back(); a.fill(0);
for (int x : a) cout << x; // range-based for loop
int a[5] array<int,5> vector<int>
```
Size fixed? yes yes no, grows
Knows its size? no size() size()
Bounds checking none at() at()
Lives on stack stack heap
Copyable / returnable no yes yes
Rule of thumb: fixed and small ⇒ array. Size unknown until run time ⇒ vector.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 6 / 15

## Slide 7

Iterators — begin() and end()
4
[0]
9
[1]
2
[2]
7
[3]
5
[4]
begin() end()
end() points one past the last element —
it is a stop sign, never a value you read
```cpp
vector<int> v = {4,9,2,7,5};
for (auto it = v.begin(); it != v.end(); ++it) // classic iterator loop
cout << *it << " "; // * to read the value
for (int x : v) cout << x << " "; // same thing, shorter
```
An iterator behaves like a pointer
*it reads it, ++it moves to the next one. If Unit 2’s pointers made sense, iterators are the
same idea with a safer interface.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 7 / 15

## Slide 8

Insert and Delete in the Middle
vector<int> v = {4, 9, 2, 7, 5};
v.insert(v.begin() + 2, 99); // 4 9 99 2 7 5
v.erase(v.begin() + 0); // 9 99 2 7 5
v.erase(v.begin(), v.begin()+2); // remove a range: 2 7 5
4
[0]
9
[1]
2
[2]
7
[3]
5
[4]
before
994 9 2 7 5after
the tail shifts right — ex-
actly the loop you wrote by
hand in Unit 2
Cost: inserting or erasing in the middle is O(n) because of the shift. push_back at the end is cheap.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 8 / 15

## Slide 9

Algorithms — <algorithm>
```cpp
#include <algorithm>
vector<int> v = {4, 9, 2, 7, 5, 9};
sort(v.begin(), v.end()); // 2 4 5 7 9 9
sort(v.begin(), v.end(), greater<int>()); // 9 9 7 5 4 2 (descending)
reverse(v.begin(), v.end());
auto it = find(v.begin(), v.end(), 7);
if (it != v.end()) cout << "found at " << (it - v.begin());
cout << count(v.begin(), v.end(), 9); // 2
cout << *min_element(v.begin(), v.end()); // 2
cout << *max_element(v.begin(), v.end()); // 9
```
4 9 2 7 5
unsorted
sort
2 4 5 7 9
sorted
Md Firoz Alam (KIET) C++ Unit 5 August 2026 9 / 15

## Slide 10

Removing Duplicates — unique + erase
unique does not delete anything. It shuffles the distinct values to the front and hands back an
iterator to the leftover junk, which you then erase.
2 2 4 5 5 9sorted
2 4 5 9 ? ?after unique
returned iterator
erase from here to end()
sort(v.begin(), v.end()); // unique needs sorted input
v.erase(unique(v.begin(), v.end()), v.end()); // the standard idiom
Order matters
On unsorted data, unique only removes adjacent duplicates. Always sort first.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 10 / 15

## Slide 11

Putting It Together — Marks Analysis in 10 Lines
```cpp
#include <iostream>
#include <vector>
#include <algorithm> // sort, count, unique
#include <numeric> // accumulate
using namespace std;
int main() {
vector<int> marks = {78, 91, 65, 91, 84, 55};
sort(marks.begin(), marks.end());
cout << "Lowest : " << marks.front() << endl; // 55
cout << "Highest: " << marks.back() << endl; // 91
cout << "Average: " << accumulate(marks.begin(), marks.end(), 0)
```
/ (double)marks.size() << endl; // 77.3
```cpp
cout << "91s : " << count(marks.begin(), marks.end(), 91) << endl;
marks.erase(unique(marks.begin(), marks.end()), marks.end());
for (int m : marks) cout << m << " "; // 55 65 78 84 91
}
```
The Unit 2 version of this program was roughly sixty lines of hand-written loops.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 11 / 15

## Slide 12

Unit 5 — Lab Work
Suggested LAB problems
• Basic vector operations
• Basic array container operations
• Traversal using iterators
• Insert and delete at a given position
• Sorting and searching with STL algorithms
• min_element, max_element, count
• Removing duplicates
Application-based problems
• Marks / result analysis system
• Inventory management using vector
• Attendance record tracker
• Queue simulation for a service counter
• Duplicate-entry cleaner for a dataset
• Leaderboard with ranking
Md Firoz Alam (KIET) C++ Unit 5 August 2026 12 / 15

## Slide 13

Unit 5 — Wrap Up
Must remember
• STL = containers + iterators + algorithms.
• end() is one past the last element.
• at() checks bounds, [] does not.
• vector grows; array is fixed but knows its size.
• find returns end() when it fails — always test.
• sort before unique.
• Algorithms take a range, not a container.
Quick self-check
1 What does v.size() give after three
push_backs on an empty vector?
2 How do you know find did not find anything?
3 Why is *v.end() wrong?
Answers: 3, it returns v.end(), it points past the last element and
holds no value.
Course complete
Units 2–5, 105 lecture hours: arrays and pointers,
functions and recursion, strings and structures, and
the STL.
Md Firoz Alam (KIET) C++ Unit 5 August 2026 13 / 15

## Slide 14

References I
B. Stroustrup, The C++ Programming Language, 4th ed. Boston, MA: Addison-Wesley, 2013.
N. M. Josuttis, The C++ Standard Library: A Tutorial and Reference, 2nd ed. Boston, MA:
Addison-Wesley, 2012.
E. Balagurusamy, Object Oriented Programming with C++, 8th ed. New Delhi: McGraw-Hill Education,
2020.
cppreference.com, “C++ Standard Library.” [Online]. Available: https://en.cppreference.com/
Md Firoz Alam (KIET) C++ Unit 5 August 2026 14 / 15

## Slide 15

Thank You
Questions?
