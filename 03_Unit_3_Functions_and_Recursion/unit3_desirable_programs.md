---
title: "Unit 3: Functions & Recursion — Desirable C++ Programs"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 3"
category: "programs"
language: "cpp"
source_file: "Function_and_Recursion(Desirable Programs).pdf"
pages: 6
extraction_method: "native_pypdf"
topics:
  - functions
  - recursion
  - tower-of-hanoi
  - searching
  - sorting
  - desirable-programs
---

# Unit 3: Functions & Recursion — Desirable C++ Programs

> **Source:** `Function_and_Recursion(Desirable Programs).pdf` | **Pages:** 6

## Contents

- [1. Tower of Hanoi Using Recursion](#1-tower-of-hanoi-using-recursion)
- [2. Linear Search Using a User-Defined Function](#2-linear-search-using-a-user-defined-function)
- [3. Bubble Sort Using a User-Defined Function](#3-bubble-sort-using-a-user-defined-function)
- [4. Cosmic Navigation LCM Calculator](#4-cosmic-navigation-lcm-calculator)
- [5. Recursive Harmony in Melodyland — Print Array Using Recursion](#5-recursive-harmony-in-melodyland-print-array-using-recursion)

Function and Recursion

## 1. Tower of Hanoi Using Recursion
```cpp
#include <iostream>
using namespace std;

void towerOfHanoi(int n, char source, char auxiliary, char destination) {

    // Base case: no disks remain to be moved.
    if (n <= 0)
        return;
```

    // Move the top n-1 disks from source to auxiliary.
    towerOfHanoi(n - 1, source, destination, auxiliary);

    // Move the largest remaining disk to destination.
```cpp
    cout << "Move disk - " << n
```
         << " from pole "
         << source << " to " << destination << endl;

    // Move the n-1 disks from auxiliary to destination.
```cpp
    towerOfHanoi(n - 1, auxiliary, source, destination);
}

int main() {
    int N;
    cin >> N;

    towerOfHanoi(N, 'A', 'B', 'C');

    return 0;
}
```

## 2. Linear Search Using a User-Defined Function
```cpp
#include <iostream>
using namespace std;

int linearSearch(int arr[], int n, int key) {

    // Visit each element from the beginning of the array.
    for (int i = 0; i < n; i++) {
        if (arr[i] == key)
            return i;  // Return the first matching 0-based index.
    }

    return -1;  // Return -1 when the key is not found.
}

int main() {
    int n, key;
    cin >> n;

    int arr[20];

    for (int i = 0; i < n; i++)
        cin >> arr[i];

    cin >> key;

    int index = linearSearch(arr, n, key);

    // Display the result of the search.
    if (index != -1)
        cout << "Found at index: " << index;
    else
        cout << "Not Found";

    return 0;
}
```

## 3. Bubble Sort Using a User-Defined Function
```cpp
#include <iostream>
using namespace std;

void bubbleSort(int arr[], int n) {

    // Each pass places the largest remaining value at the end.
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;

        // Compare adjacent elements in the unsorted portion.
        for (int j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {

                // Swap the adjacent elements.
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = true;
            }
        }
```

        // Stop early if this pass did not require any swaps.
        if (!swapped)
```cpp
            break;
    }
}

int main() {
    int n;
    cin >> n;

    int arr[20];

    for (int i = 0; i < n; i++)
        cin >> arr[i];

    bubbleSort(arr, n);

    for (int i = 0; i < n; i++) {
        cout << arr[i];
        if (i != n - 1)
            cout << " ";
    }

    return 0;
}
```

## 4. Cosmic Navigation LCM Calculator
Approach: The recursive Euclidean algorithm finds the GCD; the LCM is then calculated using (a / GCD(a, b)) × b.
```cpp
#include <iostream>

// Recursive Euclidean algorithm for finding the GCD.
int findGCD(int a, int b) {
    if (b == 0)
        return a;

    return findGCD(b, a % b);
}

// LCM(a, b) = (a / GCD(a, b)) * b.
int findPairLCM(int a, int b) {
    return (a / findGCD(a, b)) * b;
}

// Find LCM(a, b, c) by combining the LCM of the first two values with c.
int findLCM(int a, int b, int c) {
    int lcmOfFirstTwo = findPairLCM(a, b);
    return findPairLCM(lcmOfFirstTwo, c);
}

int main() {
    int P1, P2, P3;

    // Input: prompt user for three positive integers
    std::cin >> P1 >> P2 >> P3;

    // Validate input
    if (P1 <= 0 || P2 <= 0 || P3 <= 0) {
        std::cout << "Invalid input";
        return 1;  // Exit program with an error code
    }

    // Output: print the LCM of three numbers
    int lcm = findLCM(P1, P2, P3);
    std::cout << lcm;

    return 0;
}
```

## 5. Recursive Harmony in Melodyland — Print Array Using Recursion
```cpp
#include <iostream>
```

// Function to print the elements of the array recursively
void printArray(int arr[], int size, int index) {
    // Base case: stop when all array elements have been printed.
```cpp
    if (index == size)
        return;

    // Print the current element.
    std::cout << arr[index];

    // Print a space only if another element follows.
    if (index < size - 1)
        std::cout << " ";

    // Recursive case: continue with the next array index.
    printArray(arr, size, index + 1);
}

int main() {
    int size;
    std::cin >> size;

    if (size <= 0) {
        std::cout << "Invalid integer\n";
        return 1;
    }

    int* arr = new int[size];

    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }

    printArray(arr, size, 0);
    std::cout << "\n";

    delete[] arr;

    return 0;
}
```
