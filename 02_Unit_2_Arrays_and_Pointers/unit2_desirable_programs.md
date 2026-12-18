---
title: "Unit 2: Arrays & Pointers — Desirable C++ Programs"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 2"
category: "programs"
language: "cpp"
source_file: "Unit-2_Arrays_and_Pointers(Desirable).pdf"
pages: 7
extraction_method: "native_pypdf"
topics:
  - arrays
  - matrices
  - pointers
  - dynamic-memory-allocation
  - desirable-programs
---

# Unit 2: Arrays & Pointers — Desirable C++ Programs

> **Source:** `Unit-2_Arrays_and_Pointers(Desirable).pdf` | **Pages:** 7

## Contents

- [01. Check Whether a Matrix is a Uniform Matrix](#01-check-whether-a-matrix-is-a-uniform-matrix)
- [02. Count Prime and Composite Numbers in an Array Using DMA](#02-count-prime-and-composite-numbers-in-an-array-using-dma)
- [03. Swap the Largest and Smallest Elements of an Array Using Pointers](#03-swap-the-largest-and-smallest-elements-of-an-array-using-pointers)
- [04. Display Armstrong Numbers in a Given Interval](#04-display-armstrong-numbers-in-a-given-interval)
- [05. Common Elements of Two Arrays Using DMA](#05-common-elements-of-two-arrays-using-dma)
- [06. Check Whether a Matrix is a Symmetric Matrix](#06-check-whether-a-matrix-is-a-symmetric-matrix)
- [07. Insert an Element into a Sorted Array](#07-insert-an-element-into-a-sorted-array)
- [08. Find the Perfect Couple](#08-find-the-perfect-couple)
- [09. Determine the Type of a Square Matrix](#09-determine-the-type-of-a-square-matrix)
- [10. Interchange Two Rows of a Matrix](#10-interchange-two-rows-of-a-matrix)

## 01. Check Whether a Matrix is a Uniform Matrix
```cpp
#include <iostream>
using namespace std;

int main() {
    int rows, cols;
    cin >> rows >> cols;

    static int matrix[1000][1000];
    bool allEven = true, allOdd = true;

    // Read every element and check its parity.
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            cin >> matrix[i][j];

            if (matrix[i][j] % 2 == 0)
```
                allOdd = false;   // At least one even element.
            else
                allEven = false;  // At least one odd element.
        }
    }

    // Uniform means all even OR all odd. Use if-else if you want
```cpp
    cout << ((allEven || allOdd) ? "Uniform Matrix"
                                 : "Not Uniform Matrix");
    return 0;
}
```

## 02. Count Prime and Composite Numbers in an Array Using DMA
```cpp
#include <iostream>
using namespace std;

// A prime number has exactly two positive divisors.
bool isPrime(int number) {
    if (number <= 1) return false;

    // Checking divisors up to sqrt(number) is sufficient.
    for (int d = 2; d <= number / d; d++) {
        if (number % d == 0) return false;
    }
    return true;
}

int main() {
    int n;
    cin >> n;
```

    int* arr = new int[n];  // Allocate array at runtime.
```cpp
    for (int i = 0; i < n; i++)
        cin >> *(arr + i);

    int primes = 0, composites = 0;
    for (int i = 0; i < n; i++) {
        int value = *(arr + i);

        if (value <= 1) continue;   // 0, 1 and negatives: neither.
        if (isPrime(value)) primes++;

else composites++;
    }

    cout << "Prime Numbers = " << primes << '\n';
    cout << "Composite Numbers = " << composites << '\n';

    delete[] arr;  // Release dynamically allocated memory.
    return 0;
}
```

## 03. Swap the Largest and Smallest Elements of an Array Using Pointers
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    int* arr = new int[n];
    for (int i = 0; i < n; i++)
        cin >> *(arr + i);

    if (n > 0) {
        int* smallest = arr;
        int* largest = arr;

        // Use < and > (not <= or >=) to keep first occurrences.
        for (int* p = arr + 1; p < arr + n; p++) {
            if (*p < *smallest) smallest = p;
            if (*p > *largest) largest = p;
        }

        // Swap values at the selected memory locations.
        int temp = *smallest;
        *smallest = *largest;
        *largest = temp;
    }

    for (int i = 0; i < n; i++) {
        if (i > 0) cout << ' ';
        cout << *(arr + i);
    }

    delete[] arr;
    return 0;
}
```

## 04. Display Armstrong Numbers in a Given Interval
```cpp
#include <iostream>
using namespace std;

// Compute base^exponent using integer multiplication.
long long power(int base, int exponent) {
    long long result = 1;
    for (int i = 0; i < exponent; i++)
        result *= base;
    return result;
}

bool isArmstrong(int number) {
    if (number < 0) return false;

    int digits = 0;
    int temp = number;
    do {
        digits++;
        temp /= 10;
```
    } while (temp > 0);   // Handles 0 as a one-digit number.

```cpp
    long long sum = 0;
    temp = number;
    do {
        int digit = temp % 10;
        sum += power(digit, digits);
        temp /= 10;
    } while (temp > 0);

    return sum == number;
}

int main() {
    int lower, upper;
    cin >> lower >> upper;

    bool found = false;
    for (int value = lower; value <= upper; value++) {
        if (isArmstrong(value)) {
            if (found) cout << ' ';
            cout << value;
            found = true;
        }
    }

    if (!found) cout << "No Armstrong Number";
    return 0;
}
```

## 05. Common Elements of Two Arrays Using DMA
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, m;
    cin >> n;

    int* arr1 = new int[n];
    for (int i = 0; i < n; i++)
        cin >> *(arr1 + i);

    cin >> m;
    int* arr2 = new int[m];
    for (int j = 0; j < m; j++)
        cin >> *(arr2 + j);

    bool found = false;
    for (int i = 0; i < n; i++) {
        int value = *(arr1 + i);
        bool alreadyPrinted = false;
        bool inSecondArray = false;
```

        // Avoid printing an element twice.
        for (int k = 0; k < i; k++) {

if (*(arr1 + k) == value) {
```cpp
                alreadyPrinted = true;
                break;
            }
        }
        if (alreadyPrinted) continue;

        // Find the value in the second array.
        for (int j = 0; j < m; j++) {
            if (*(arr2 + j) == value) {
                inSecondArray = true;
                break;
            }
        }

        if (inSecondArray) {
            if (found) cout << ' ';
            cout << value;
            found = true;
        }
    }

    if (!found) cout << "No Common Elements";
    delete[] arr1;
    delete[] arr2;
    return 0;
}
```

## 06. Check Whether a Matrix is a Symmetric Matrix
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    static int matrix[1000][1000];
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++)
            cin >> matrix[i][j];
    }

    bool symmetric = true;

    // Symmetric condition: matrix[i][j] == matrix[j][i].
    for (int i = 0; i < n && symmetric; i++) {
        for (int j = i + 1; j < n; j++) {
            if (matrix[i][j] != matrix[j][i]) {
                symmetric = false;
                break;
            }
        }
    }

    cout << (symmetric ? "Symmetric Matrix"
                       : "Not a Symmetric Matrix");
    return 0;
}
```

## 07. Insert an Element into a Sorted Array
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;
```

    int* arr = new int[n + 1];  // One extra position for insertion.
```cpp
    for (int i = 0; i < n; i++)
        cin >> arr[i];

    int key;
    cin >> key;

    // Shift larger elements one position to the right.
    int i = n - 1;
    while (i >= 0 && arr[i] > key) {
        arr[i + 1] = arr[i];
        i--;
    }
    arr[i + 1] = key;

    for (int j = 0; j <= n; j++) {
        if (j > 0) cout << ' ';
        cout << arr[j];
    }

    delete[] arr;
    return 0;
}
```

## 08. Find the Perfect Couple
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    int* arr = new int[n];
    for (int i = 0; i < n; i++)
        cin >> arr[i];

    int target;
    cin >> target;
    bool found = false;

    // Nested loops ensure the FIRST matching pair is printed.
    for (int i = 0; i < n && !found; i++) {
        for (int j = i + 1; j < n; j++) {
            if (arr[i] + arr[j] == target) {
                cout << arr[i] << ' ' << arr[j];
                found = true;
                break;
            }
        }
    }

    if (!found) cout << "No Perfect Couple";
    delete[] arr;
    return 0;

}
```

## 09. Determine the Type of a Square Matrix
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    static int matrix[1000][1000];
    bool zero = true;
    bool lower = true;
    bool upper = true;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cin >> matrix[i][j];
            int value = matrix[i][j];

            if (value != 0) zero = false;
            if (i < j && value != 0) lower = false;
            if (i > j && value != 0) upper = false;
        }
    }

    // Check zero first: a zero matrix is also triangular.
    if (zero)
        cout << "Zero Matrix";
    else if (lower)
        cout << "Lower Triangular Matrix";
    else if (upper)
        cout << "Upper Triangular Matrix";
    else
        cout << "Just a Matrix";

    return 0;
}
```

## 10. Interchange Two Rows of a Matrix
```cpp
#include <iostream>
using namespace std;

int main() {
    int rows, cols;
    cin >> rows >> cols;

    static int matrix[1000][1000];
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++)
            cin >> matrix[i][j];
    }

    int row1, row2;
    cin >> row1 >> row2;  // Row indices are 0-based.

    // Exchange elements in each column of the selected rows.
    for (int j = 0; j < cols; j++) {

int temp = matrix[row1][j];
        matrix[row1][j] = matrix[row2][j];
        matrix[row2][j] = temp;
    }

    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (j > 0) cout << ' ';
            cout << matrix[i][j];
        }
        if (i < rows - 1) cout << '\n';
    }
    return 0;
}
```
