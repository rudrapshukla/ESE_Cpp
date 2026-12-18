---
title: "Unit 5: STL — Question Bank with Solutions (30 MCQs & 20 C++ Programs)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 5"
category: "question_bank_with_solutions"
language: "cpp"
source_files:
  - "STL_Question_Bank.docx"
  - "STL_Answers_and_Explanations.docx"
deduplicated_sources:
  - "STL_Question_Bank 2.docx (byte-identical duplicate)"
  - "unit5_stl_answers_and_explanations.md (merged Part B solutions inline)"
extraction_method: "native_python_docx_merged"
topics:
  - stl
  - vector
  - std-array
  - iterators
  - algorithms
  - mcq
  - solved-programs
---

# Unit 5: STL — Question Bank with Solutions

> **Sources merged:** `STL_Question_Bank.docx` + `STL_Answers_and_Explanations.docx` | **30 MCQs + 20 Solved C++ Programs**

## Contents

- [Part A — Multiple Choice Questions (30 MCQs)](#part-a--multiple-choice-questions-30-mcqs)
- [Part B — Coding Questions & Solutions (20 Programs)](#part-b--coding-questions--solutions-20-programs)

## Part A — Multiple Choice Questions (30 MCQs)
### Q1. Which header file is used for cin and cout?

- A) <stdio.h>
- B) <iostream>
- C) <math.h>
- D) <string.h>

**Answer:** B) <iostream>

**Explanation:** The <iostream> header provides the standard input and output stream objects, including cin for input and cout for output.

### Q2. What does STL stand for in C++?

- A) Standard Template Library
- B) Simple Type Library
- C) Standard Type Language
- D) System Template Library

**Answer:** A) Standard Template Library

**Explanation:** STL is a collection of ready-made template classes and functions for common data structures and algorithms.

### Q3. Which of the following are the three main components of STL?

- A) Classes, objects and functions
- B) Loops, arrays and pointers
- C) Containers, iterators and algorithms
- D) Variables, constants and operators

**Answer:** C) Containers, iterators and algorithms

**Explanation:** STL is built from containers (store data), iterators (move through data) and algorithms (work on data).

### Q4. Which header file must be included to use vector?

- A) <array>
- B) <list>
- C) <vectors>
- D) <vector>

**Answer:** D) <vector>

**Explanation:** The vector container is declared in the <vector> header.

### Q5. Which header file must be included to use std::array?

- A) <vector>
- B) <array>
- C) <arrays>
- D) <stdlib.h>

**Answer:** B) <array>

**Explanation:** The std::array container is declared in the <array> header.

### Q6. Which is the correct way to declare an empty vector of integers?

```cpp
- A) vector v<int>;
- B) int vector v;
- C) vector(int) v;
- D) vector<int> v;

**Answer:** D) vector<int> v;

**Explanation:** The element type goes inside angle brackets after the container name: vector<int> v;
```

### Q7. What is the output of the following code?

```cpp
vector<int> v(5);
cout << v.size();
```

- A) 5
- B) 0
- C) 1
- D) Garbage value

**Answer:** A) 5

**Explanation:** The constructor vector<int> v(5) creates 5 elements, each initialised to 0, so the size is 5.

### Q8. What is the output of the following code?

```cpp
vector<int> v(3, 7);
for (int x : v) cout << x << " ";
```

- A) 3 7
- B) 0 0 0
- C) 7 7 7
- D) 7 3

**Answer:** C) 7 7 7

**Explanation:** vector<int> v(3, 7) creates 3 elements, each with the value 7.

### Q9. What is the output of the following code?

```cpp
vector<int> v = {1, 2, 3};
v.push_back(4);
cout << v.size();
```

- A) 3
- B) 4
- C) 5
- D) Compile error

**Answer:** B) 4

**Explanation:** push_back() adds one element at the end, so the size grows from 3 to 4.

### Q10. What does pop_back() do on a vector?

- A) Removes the first element
- B) Removes the last element and returns it
- C) Removes all the elements
- D) Removes the last element without returning it

**Answer:** D) Removes the last element without returning it

**Explanation:** pop_back() deletes the last element and its return type is void.

### Q11. What is the output of the following code?

```cpp
vector<int> v = {10, 20, 30};
cout << v[1];
```

- A) 10
- B) 30
- C) 20
- D) Compile error

**Answer:** C) 20

**Explanation:** Indexing starts at 0, so v[1] is the second element, 20.

### Q12. Which member function gives access to an element with bounds checking?

- A) at()
- B) operator []
- C) front()
- D) begin()

**Answer:** A) at()

**Explanation:** at() checks the index and throws an exception when it is out of range. operator [] does not check.

### Q13. What happens when the following code runs?

```cpp
vector<int> v = {1, 2, 3};
cout << v.at(5);
```

- A) It prints 0
- B) It throws an out_of_range exception
- C) It prints a garbage value
- D) Compile-time error

**Answer:** B) It throws an out_of_range exception

**Explanation:** Index 5 is outside the valid range 0 to 2, so at() throws std::out_of_range.

### Q14. Which function returns a reference to the first element of a vector?

- A) back()
- B) first()
- C) begin()
- D) front()

**Answer:** D) front()

**Explanation:** front() returns a reference to the first element. begin() returns an iterator, not the element itself.

### Q15. The function v.empty() returns true when:

- A) The vector has no elements
- B) All elements of the vector are 0
- C) The vector has reached its maximum size
- D) The first element is 0

**Answer:** A) The vector has no elements

**Explanation:** empty() checks only whether size() is 0, not the values stored.

### Q16. What happens to a vector after calling clear()?

- A) Only the last element is removed
- B) All elements are set to 0 but the size stays the same
- C) All elements are removed and size() becomes 0
- D) The vector variable is destroyed and cannot be used again

**Answer:** C) All elements are removed and size() becomes 0

**Explanation:** clear() removes every element. The vector can still be used and new elements can be added.

### Q17. Which statement about std::array is true?

- A) Its size can grow using push_back()
- B) Its size is fixed at compile time
- C) Its size is decided at run time
- D) It can store only int values

**Answer:** B) Its size is fixed at compile time

**Explanation:** The size of std::array is a template parameter, so it must be known at compile time and cannot change.

### Q18. What is the output of the following code?

```cpp
array<int, 4> a = {1, 2};
cout << a[3];
```

- A) 1
- B) 2
- C) 0
- D) Garbage value

**Answer:** C) 0

**Explanation:** Elements without an initial value in the braces are value-initialised, so a[2] and a[3] are 0.

### Q19. Which function is NOT available in std::array?

- A) push_back()
- B) size()
- C) at()
- D) front()

**Answer:** A) push_back()

**Explanation:** std::array has a fixed size, so it has no push_back() or pop_back().

### Q20. What is the output of the following code?

```cpp
array<int, 6> a;
cout << a.size();
```

- A) 0
- B) 5
- C) 7
- D) 6

**Answer:** D) 6

**Explanation:** size() returns the number of elements fixed in the declaration, which is 6.

### Q21. What does v.begin() return?

- A) The value of the first element
- B) An iterator to the first element
- C) An iterator one position past the last element
- D) The integer 0

**Answer:** B) An iterator to the first element

**Explanation:** begin() returns an iterator pointing to the first element. Use *v.begin() to get the value.

### Q22. What does v.end() point to?

- A) The last element
- B) The first element
- C) One position past the last element
- D) The element before the first

**Answer:** C) One position past the last element

**Explanation:** end() marks the position after the last element. It must not be dereferenced.

### Q23. Which condition is true for an empty vector v?

- A) v.begin() != v.end()
- B) v.front() returns 0
- C) v.size() == 1
- D) v.begin() == v.end()

**Answer:** D) v.begin() == v.end()

**Explanation:** With no elements, the first position and the one-past-last position are the same.

### Q24. What does v.rbegin() point to?

- A) The last element (start of reverse traversal)
- B) The first element
- C) One position past the last element
- D) The element before the first

**Answer:** A) The last element (start of reverse traversal)

**Explanation:** rbegin() is a reverse iterator that starts at the last element.

### Q25. What does v.rend() point to?

- A) The last element
- B) The first element
- C) The position before the first element
- D) One position after the last element

**Answer:** C) The position before the first element

**Explanation:** rend() marks the end of reverse traversal, which is the position just before the first element.

### Q26. What is the output of the following code?

```cpp
vector<int> v = {1, 2, 3, 4};
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << " ";
```

- A) 4 3 2 1
- B) 1 2 3 4
- C) 4 3 2 1 0
- D) Compile error because ++ cannot be used on a reverse iterator

**Answer:** A) 4 3 2 1

**Explanation:** A reverse iterator moves from the last element to the first when incremented.

### Q27. Which is the correct iterator type to traverse a vector<int> forward?

- A) iterator<vector<int>>
- B) vector<int>::iterator
- C) vector<int>::reverse_index
- D) int::iterator

**Answer:** B) vector<int>::iterator

**Explanation:** Each container defines its own iterator type, written as container<type>::iterator.

### Q28. What is the output of the following code?

```cpp
vector<int> v = {1, 2, 3};
v.insert(v.begin() + 1, 99);
for (int x : v) cout << x << " ";
```

- A) 99 1 2 3
- B) 1 2 99 3
- C) 1 99 3
- D) 1 99 2 3

**Answer:** D) 1 99 2 3

**Explanation:** insert() places 99 before the element at position begin() + 1, so the old 2 and 3 shift right.

### Q29. What is the output of the following code?

```cpp
vector<int> v = {5, 6, 7};
v.erase(v.begin());
for (int x : v) cout << x << " ";
```

- A) 5 6
- B) 5 7
- C) 7
- D) 6 7

**Answer:** D) 6 7

**Explanation:** erase(v.begin()) removes the first element, 5, and the rest shift left.

### Q30. What is the output of the following code?

```cpp
vector<int> v = {4, 8, 12};
cout << *(v.end() - 1);
```

- A) 4
- B) 12
- C) 8
- D) Undefined behaviour

**Answer:** B) 12

**Explanation:** end() is one past the last element, so end() - 1 is the last element and dereferencing it gives 12.

## Part B — Coding Questions & Solutions (20 Programs)
### Coding Question 1

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and print all elements using an iterator (from begin() to end()). |
| Input Format | The first line contains an integer N. The second line contains N space-separated integers. |
| Output Format | Print all N elements of the vector, separated by spaces, in their original order. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    for (vector<int>::iterator it = v.begin(); it != v.end(); ++it) {
        if (it != v.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** it starts at begin() and moves one step at a time with ++it until it reaches end(). *it gives the value at the current position. A space is printed before every element except the first.

### Coding Question 2

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and print them in reverse order using rbegin() and rend(). |
| Input Format | The first line contains an integer N. The second line contains N space-separated integers. |
| Output Format | Print the elements in reverse order, separated by spaces. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    for (auto it = v.rbegin(); it != v.rend(); ++it) {
        if (it != v.rbegin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** rbegin() points to the last element and rend() is one step before the first. With a reverse iterator, ++it moves backwards through the vector, so the elements come out in reverse order.

### Coding Question 3

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and find the sum of all elements by traversing with an iterator. |
| Input Format | The first line contains an integer N. The second line contains N space-separated integers. |
| Output Format | Print a single integer: the sum of all elements. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int sum = 0;
    for (auto it = v.begin(); it != v.end(); ++it) {
        sum += *it;
    }
    cout << sum << endl;
    return 0;
}
```

**Explanation:** Start with sum = 0 and add *it for every position the iterator visits. The largest possible sum is 100 x 1000 = 100000, which fits in int.

### Coding Question 4

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and find the maximum and minimum elements using an iterator. |
| Input Format | The first line contains an integer N. The second line contains N space-separated integers. |
| Output Format | Print the maximum and the minimum element separated by a space. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int mx = v[0], mn = v[0];
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it > mx) mx = *it;
        if (*it < mn) mn = *it;
    }
    cout << mx << " " << mn << endl;
    return 0;
}
```

**Explanation:** Initialise both mx and mn with the first element (not with 0, because all numbers can be negative). Walk through the vector and update mx or mn whenever a bigger or smaller value is found.

### Coding Question 5

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and count how many are even and how many are odd. Zero is an even number. |
| Input Format | The first line contains an integer N. The second line contains N space-separated integers. |
| Output Format | Print the count of even numbers and the count of odd numbers separated by a space. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int even = 0, odd = 0;
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it % 2 == 0) even++;
        else odd++;
    }
    cout << even << " " << odd << endl;
    return 0;
}
```

**Explanation:** A number is even when the remainder after dividing by 2 is 0. This also works for negative numbers (-2 % 2 is 0) and for zero. Everything else is odd. In C++, -3 % 2 gives -1, which is not 0, so it is correctly counted as odd.

### Coding Question 6

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector, then insert a value X at position P (0-based) using the insert() function. Print the updated vector. |
| Input Format | The first line contains N. The second line contains N integers. The third line contains two integers X and P. |
| Output Format | Print the vector after insertion, separated by spaces. |
| Constraints | 1 <= N <= 100 -1000 <= element, X <= 1000 0 <= P <= N |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int x, p;
    cin >> x >> p;
    v.insert(v.begin() + p, x);
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (it != v.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** insert(position, value) adds the value before the given position and shifts later elements to the right. v.begin() + p is the iterator to index p. When p equals N, the position is end(), so the value is added at the end.

### Coding Question 7

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector, then delete the element at position P (0-based) using the erase() function. Print the remaining elements. If the vector becomes empty, print EMPTY. |
| Input Format | The first line contains N. The second line contains N integers. The third line contains P. |
| Output Format | Print the remaining elements separated by spaces, or EMPTY if no element is left. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 0 <= P < N |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int p;
    cin >> p;
    v.erase(v.begin() + p);
    if (v.empty()) {
        cout << "EMPTY" << endl;
    } else {
        for (auto it = v.begin(); it != v.end(); ++it) {
            if (it != v.begin()) cout << " ";
            cout << *it;
        }
        cout << endl;
    }
    return 0;
}
```

**Explanation:** erase(iterator) removes the element at that position and shifts later elements to the left. After erasing, empty() tells us whether anything is left, so we can print EMPTY for the N = 1 case.

### Coding Question 8

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector, then remove the last K elements using pop_back(). Print the remaining elements. If the vector becomes empty, print EMPTY. |
| Input Format | The first line contains N. The second line contains N integers. The third line contains K. |
| Output Format | Print the remaining elements separated by spaces, or EMPTY if no element is left. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 0 <= K <= N |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int k;
    cin >> k;
    for (int i = 0; i < k; i++) v.pop_back();
    if (v.empty()) {
        cout << "EMPTY" << endl;
    } else {
        for (auto it = v.begin(); it != v.end(); ++it) {
            if (it != v.begin()) cout << " ";
            cout << *it;
        }
        cout << endl;
    }
    return 0;
}
```

**Explanation:** pop_back() removes one element from the end, so calling it K times removes the last K elements. K never exceeds N, so pop_back() is never called on an empty vector. K = 0 simply leaves the vector unchanged.

### Coding Question 9

| Section | Description |
| --- | --- |
| Problem Statement | An empty vector is given. Perform Q operations on it. Operation "1 x" means push_back(x). Operation "2" means pop_back(). Finally print the size of the vector followed by its elements. |
| Input Format | The first line contains Q. Each of the next Q lines is either "1 x" or "2". A pop operation is given only when the vector is not empty. |
| Output Format | Print the final size, followed by the elements of the vector, all separated by spaces. If the vector is empty, print only 0. |
| Constraints | 1 <= Q <= 100 -1000 <= x <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int q;
    cin >> q;
    vector<int> v;
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int x;
            cin >> x;
            v.push_back(x);
        } else {
            v.pop_back();
        }
    }
    cout << v.size();
    for (auto it = v.begin(); it != v.end(); ++it) cout << " " << *it;
    cout << endl;
    return 0;
}
```

**Explanation:** Read the operation type first. For type 1, also read x and push_back it. For type 2, there is no extra value, so just pop_back(). At the end print size() followed by every element. When the vector is empty, the loop prints nothing, so only 0 appears.

### Coding Question 10

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector, then answer Q queries. In each query an index i is given; print the element at that index using at(). |
| Input Format | The first line contains N. The second line contains N integers. The third line contains Q. The fourth line contains Q indices. |
| Output Format | Print the Q answers on one line, separated by spaces. |
| Constraints | 1 <= N, Q <= 100 -1000 <= element <= 1000 Every index i satisfies 0 <= i < N |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int q;
    cin >> q;
    for (int i = 0; i < q; i++) {
        int idx;
        cin >> idx;
        if (i > 0) cout << " ";
        cout << v.at(idx);
    }
    cout << endl;
    return 0;
}
```

**Explanation:** at(idx) returns the element at that index and, unlike v[idx], checks that the index is valid. Each query is answered immediately after reading the index, and the same index can be asked more than once.

### Coding Question 11

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and print its first element using front(), its last element using back(), and its size using size(). |
| Input Format | The first line contains N. The second line contains N integers. |
| Output Format | Print the first element, the last element and the size, separated by spaces. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    cout << v.front() << " " << v.back() << " " << v.size() << endl;
    return 0;
}
```

**Explanation:** front() gives the first element, back() gives the last element and size() gives the number of elements. For a vector with one element, front() and back() are the same value.

### Coding Question 12

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read 10 integers into an array<int, 10> and count how many elements are strictly greater than the first element. |
| Input Format | One line containing 10 space-separated integers. |
| Output Format | Print a single integer: the count of elements greater than the first element. |
| Constraints | -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    array<int, 10> a;
    for (int i = 0; i < 10; i++) cin >> a[i];
    int count = 0;
    for (int i = 1; i < 10; i++) {
        if (a[i] > a[0]) count++;
    }
    cout << count << endl;
    return 0;
}
```

**Explanation:** std::array<int, 10> has a fixed size, so no N is read. Compare every element after the first one with a[0] and count the ones that are strictly greater. Equal values are not counted.

### Coding Question 13

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and swap the first and the last element. Print the resulting vector. |
| Input Format | The first line contains N. The second line contains N integers. |
| Output Format | Print the vector after swapping, separated by spaces. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int temp = v.front();
    v.front() = v.back();
    v.back() = temp;
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (it != v.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** front() and back() return references, so assigning to them changes the vector. A temporary variable holds the first value while the two ends are exchanged. With N = 1, both refer to the same element, so nothing changes.

### Coding Question 14

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read 8 integers into an array<int, 8>. Using an iterator, replace every negative number with 0 and print the array. |
| Input Format | One line containing 8 space-separated integers. |
| Output Format | Print the 8 elements after the change, separated by spaces. |
| Constraints | -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    array<int, 8> a;
    for (int i = 0; i < 8; i++) cin >> a[i];
    for (auto it = a.begin(); it != a.end(); ++it) {
        if (*it < 0) *it = 0;
    }
    for (auto it = a.begin(); it != a.end(); ++it) {
        if (it != a.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** An iterator can also change values: *it = 0 writes directly into the array. We first fix all negative numbers in one pass and then print the array in a second pass.

### Coding Question 15

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and remove every occurrence of a given value X using erase(). Print the remaining elements. If no element is left, print EMPTY. |
| Input Format | The first line contains N. The second line contains N integers. The third line contains X. |
| Output Format | Print the remaining elements separated by spaces, or EMPTY if no element is left. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 -1000 <= X <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int x;
    cin >> x;
    auto it = v.begin();
    while (it != v.end()) {
        if (*it == x) {
            it = v.erase(it);
        } else {
            ++it;
        }
    }
    if (v.empty()) {
        cout << "EMPTY" << endl;
    } else {
        for (auto i = v.begin(); i != v.end(); ++i) {
            if (i != v.begin()) cout << " ";
            cout << *i;
        }
        cout << endl;
    }
    return 0;
}
```

**Explanation:** erase() returns an iterator to the element that comes after the removed one, and the old iterator becomes invalid. So we assign it = v.erase(it) and do NOT increment in that case. If we incremented anyway, we would skip the next element, which fails on inputs like 1 1 with X = 1.

### Coding Question 16

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to check whether a vector is a palindrome (reads the same from front to back and back to front). Compare elements using begin() and rbegin() iterators. |
| Input Format | The first line contains N. The second line contains N integers. |
| Output Format | Print YES if the vector is a palindrome, otherwise print NO. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    bool palindrome = true;
    auto f = v.begin();
    auto r = v.rbegin();
    while (f != v.end()) {
        if (*f != *r) {
            palindrome = false;
            break;
        }
        ++f;
        ++r;
    }
    cout << (palindrome ? "YES" : "NO") << endl;
    return 0;
}
```

**Explanation:** f moves from the front and r moves from the back at the same time. In a palindrome, the first element equals the last, the second equals the second last, and so on. One mismatch is enough to print NO. Checking the whole length (not just half) is also correct, only slightly slower.

### Coding Question 17

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read 5 integers into an array<int, 5> and print the elements at index 0, 2 and 4. |
| Input Format | One line containing 5 space-separated integers. |
| Output Format | Print the elements at index 0, 2 and 4, separated by spaces. |
| Constraints | -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    array<int, 5> a;
    for (int i = 0; i < 5; i++) cin >> a[i];
    cout << a[0] << " " << a[2] << " " << a[4] << endl;
    return 0;
}
```

**Explanation:** Indexes start at 0, so the 1st, 3rd and 5th elements are at index 0, 2 and 4. [] gives direct access to any element of an array.

### Coding Question 18

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and find the index of the first occurrence of a value X. If X is not present, print -1. |
| Input Format | The first line contains N. The second line contains N integers. The third line contains X. |
| Output Format | Print the 0-based index of the first occurrence of X, or -1 if it is not found. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 -1000 <= X <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    int x;
    cin >> x;
    int ans = -1;
    for (auto it = v.begin(); it != v.end(); ++it) {
        if (*it == x) {
            ans = it - v.begin();
            break;
        }
    }
    cout << ans << endl;
    return 0;
}
```

**Explanation:** Subtracting begin() from an iterator gives its index (it - v.begin()). We stop at the first match with break, which gives the first occurrence. If the loop ends without a match, ans stays -1.

### Coding Question 19

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read two vectors A (size N) and B (size M). Create a third vector C that contains all elements of A followed by all elements of B. Use the insert() function with iterators to append B to C. Print C. |
| Input Format | The first line contains N. The second line contains N integers (vector A). The third line contains M. The fourth line contains M integers (vector B). |
| Output Format | Print the elements of C separated by spaces. |
| Constraints | 1 <= N, M <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n, m;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];
    cin >> m;
    vector<int> b(m);
    for (int i = 0; i < m; i++) cin >> b[i];

    vector<int> c = a;
    c.insert(c.end(), b.begin(), b.end());

    for (auto it = c.begin(); it != c.end(); ++it) {
        if (it != c.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** c starts as a copy of a. insert(c.end(), b.begin(), b.end()) copies the whole range of b to the end of c in one call, giving all elements of A followed by all elements of B.

### Coding Question 20

| Section | Description |
| --- | --- |
| Problem Statement | Write a C++ program to read N integers into a vector and build a second vector of prefix sums using push_back(). The i-th prefix sum is the sum of the first i elements. Print the second vector. |
| Input Format | The first line contains N. The second line contains N integers. |
| Output Format | Print the N prefix sums separated by spaces. |
| Constraints | 1 <= N <= 100 -1000 <= element <= 1000 |

#### C++ Solution

```cpp
#include <iostream>
#include <vector>
#include <array>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    vector<int> prefix;
    int sum = 0;
    for (auto it = v.begin(); it != v.end(); ++it) {
        sum += *it;
        prefix.push_back(sum);
    }
    for (auto it = prefix.begin(); it != prefix.end(); ++it) {
        if (it != prefix.begin()) cout << " ";
        cout << *it;
    }
    cout << endl;
    return 0;
}
```

**Explanation:** Keep a running sum. After adding each element to it, push_back the running sum into the second vector. The i-th stored value is then the sum of the first i elements. The largest possible value is 100000, which fits in int.
