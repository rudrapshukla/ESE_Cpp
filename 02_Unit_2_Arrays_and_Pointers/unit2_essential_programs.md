---
title: "Unit 2: Arrays & Pointers — Essential C++ Programs"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 2"
category: "programs"
language: "cpp"
source_file: "Unit_2_Array_and_Pointers(Essentials).pdf"
pages: 11
extraction_method: "native_pypdf"
topics:
  - arrays
  - matrices
  - pointers
  - essential-programs
---

# Unit 2: Arrays & Pointers — Essential C++ Programs

> **Source:** `Unit_2_Array_and_Pointers(Essentials).pdf` | **Pages:** 11

## Contents

- [01. Frequency of Even Numbers in a Matrix](#01-frequency-of-even-numbers-in-a-matrix)
- [02. Check Whether a Matrix is a Diagonal Matrix](#02-check-whether-a-matrix-is-a-diagonal-matrix)
- [03. Frequency of Prime Numbers in a Matrix](#03-frequency-of-prime-numbers-in-a-matrix)
- [04. Position of an Element in an Array Using Pointers](#04-position-of-an-element-in-an-array-using-pointers)
- [05. Elements at Even Positions of an Array Using Pointers](#05-elements-at-even-positions-of-an-array-using-pointers)
- [06. Interchange Two Columns of a Matrix](#06-interchange-two-columns-of-a-matrix)
- [07. Check Whether Two Matrices are Equal](#07-check-whether-two-matrices-are-equal)
- [08. Check Whether a Matrix is an Identity Matrix](#08-check-whether-a-matrix-is-an-identity-matrix)
- [09. Count Occurrences of an Element in an Array](#09-count-occurrences-of-an-element-in-an-array)
- [10. Add Two Arrays Using Pointers](#10-add-two-arrays-using-pointers)
- [11. Sum, Mean, and Standard Deviation of an Array Using Pointers](#11-sum-mean-and-standard-deviation-of-an-array-using-pointers)
- [12. Swap Two Numbers Using Pointers](#12-swap-two-numbers-using-pointers)
- [13. Count Positive, Negative, and Zero Elements in an Array](#13-count-positive-negative-and-zero-elements-in-an-array)
- [14. Second Largest Element in an Array Using Pointers](#14-second-largest-element-in-an-array-using-pointers)

## 01. Frequency of Even Numbers in a Matrix
```cpp
#include <iostream>

using namespace std;

int main() {

    int rows, cols;

    cin >> rows >> cols;

    // Store the matrix and initialize the even-number counter.
    static int matrix[1000][1000];

    int evenCount = 0;

    // Visit every cell row by row.
    for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            cin >> matrix[i][j];

            // Zero and negative even numbers also satisfy value % 2 == 0.
            if (matrix[i][j] % 2 == 0) {

                evenCount++;

            }

        }

    }

    cout << evenCount;

    return 0;

}
```

## 02. Check Whether a Matrix is a Diagonal Matrix
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

static int matrix[1000][1000];

    // Assume diagonal until an invalid off-diagonal element is found.
    bool isDiagonal = true;

    for (int i = 0; i < n; i++) {

        for (int j = 0; j < n; j++) {

            cin >> matrix[i][j];

            // Every element outside the main diagonal must be zero.

            // i != j means this element is outside the main diagonal.
            if (i != j && matrix[i][j] != 0) {

                isDiagonal = false;

            }

        }

    }

    if (isDiagonal) cout << "Diagonal Matrix";

    else cout << "Not a Diagonal Matrix";

    return 0;

}
```

## 03. Frequency of Prime Numbers in a Matrix
```cpp
#include <iostream>

using namespace std;

// Helper: a prime number is greater than 1 and has no other divisors.
bool isPrime(int number) {

    if (number <= 1) return false;

    // Check possible divisors only up to sqrt(number).
    for (int divisor = 2; divisor <= number / divisor; divisor++) {

        if (number % divisor == 0) return false;

    }

    return true;

}

int main() {

    int rows, cols;

    cin >> rows >> cols;

    // Count prime elements while reading the matrix.
    int primeCount = 0;

for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            int value;

            cin >> value;

            if (isPrime(value)) primeCount++;

        }

    }

    cout << primeCount;

    return 0;

}
```

## 04. Position of an Element in an Array Using Pointers
```cpp
#include <iostream>

using namespace std;

int main() {

    int N;

    cin >> N;

    int arr[1000];

    for (int i = 0; i < N; i++) cin >> arr[i];

    int key;

    cin >> key;

    // arr points to its first element; ptr + i moves to index i.
    int *ptr = arr;

    for (int i = 0; i < N; i++) {
```

        // Dereference the pointer to compare the current element.
        if (*(ptr + i) == key) {

```cpp
            cout << i + 1;  // 1-based position

            return 0;

        }

    }

    cout << "Element Not Found";

    return 0;

}
```

## 05. Elements at Even Positions of an Array Using Pointers
```cpp
#include <iostream>

using namespace std;

int main() {

    int N;

    cin >> N;

    int arr[1000];

    for (int i = 0; i < N; i++) cin >> arr[i];
```

    // Positions 2, 4, 6... correspond to indices 1, 3, 5...
    int *ptr = arr;

    // Track whether a separator is needed before printing.
    bool first = true;

    // Positions 2, 4, 6, ... have indices 1, 3, 5, ...

```cpp
    for (int i = 1; i < N; i += 2) {

        if (!first) cout << " ";

        cout << *(ptr + i);

        first = false;

    }

    return 0;

}
```

## 06. Interchange Two Columns of a Matrix
```cpp
#include <iostream>

using namespace std;

int main() {

    int rows, cols;

    cin >> rows >> cols;

    static int matrix[1000][1000];

    for (int i = 0; i < rows; i++) {

        // Print each row with single spaces between elements.
        for (int j = 0; j < cols; j++) {

            cin >> matrix[i][j];

        }

}

    // Column numbers in the input are 1-based.
    int c1, c2;

    cin >> c1 >> c2;
```

    c1--;  // Convert column numbers to zero-based indices.

```cpp
    c2--;

    for (int i = 0; i < rows; i++) {

        // Swap the two selected cells in every row.
        int temp = matrix[i][c1];

        matrix[i][c1] = matrix[i][c2];

        matrix[i][c2] = temp;

    }

    for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            if (j > 0) cout << " ";

            cout << matrix[i][j];

        }

        cout << "\n";

    }

    return 0;

}
```

## 07. Check Whether Two Matrices are Equal
```cpp
#include <iostream>

using namespace std;

int main() {

    int rows, cols;

    cin >> rows >> cols;

    static int first[1000][1000];

    for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            cin >> first[i][j];

        }

    }

// Compare the second matrix against the first while reading it.
    bool equal = true;

    for (int i = 0; i < rows; i++) {

        for (int j = 0; j < cols; j++) {

            int value;

            cin >> value;

            // One mismatch is enough to make the matrices unequal.
            if (first[i][j] != value) equal = false;

        }

    }

    cout << (equal ? "Equal" : "Not Equal");

    return 0;

}
```

## 08. Check Whether a Matrix is an Identity Matrix
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

    static int matrix[1000][1000];

    // Diagonal entries must be 1; all other entries must be 0.
    bool isIdentity = true;

    for (int i = 0; i < n; i++) {

        for (int j = 0; j < n; j++) {

            cin >> matrix[i][j];
```

            // Check diagonal cells (i == j).
            if (i == j && matrix[i][j] != 1) isIdentity = false;

            // Check off-diagonal cells (i != j).
```cpp
            if (i != j && matrix[i][j] != 0) isIdentity = false;

        }

    }

    if (isIdentity) cout << "Identity Matrix";

    else cout << "Not Identity Matrix";

    return 0;

}
```

## 09. Count Occurrences of an Element in an Array
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

    int arr[1000];

    for (int i = 0; i < n; i++) cin >> arr[i];

    int key;

    cin >> key;

    // Count every matching element, not only the first match.
    int count = 0;

    for (int i = 0; i < n; i++) {

        // Increment when the current element equals the search key.
        if (arr[i] == key) count++;

    }

    cout << count;

    return 0;

}
```

## 10. Add Two Arrays Using Pointers
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

    int a[1000], b[1000];

    for (int i = 0; i < n; i++) cin >> a[i];

    for (int i = 0; i < n; i++) cin >> b[i];

    // p and q point to the first elements of the two arrays.
    int *p = a;

    int *q = b;

for (int i = 0; i < n; i++) {

        if (i > 0) cout << " ";

        // *(p + i) and *(q + i) access the ith elements.
        cout << *(p + i) + *(q + i);

    }

    return 0;

}
```

## 11. Sum, Mean, and Standard Deviation of an Array Using Pointers
```cpp
#include <iostream>

#include <cmath>

#include <iomanip>

using namespace std;

int main() {

    int N;

    cin >> N;

    double arr[1000];

    // Access all elements through ptr using pointer arithmetic.
    double *ptr = arr;

    double sum = 0.0;

    for (int i = 0; i < N; i++) {

        cin >> *(ptr + i);

        sum += *(ptr + i);

    }
```

    // Population mean = sum of elements / number of elements.
    double mean = sum / N;

    // Add the squared distance of each value from the mean.
```cpp
    double squaredDifferences = 0.0;

    for (int i = 0; i < N; i++) {

        double difference = *(ptr + i) - mean;

        squaredDifferences += difference * difference;

    }
```

    // Population SD = square root of squaredDifferences / n.
    double standardDeviation = sqrt(squaredDifferences / N);

    // Print every numeric result with exactly two decimal places.

```cpp
cout << fixed << setprecision(2);

    cout << "Sum = " << sum << "\n";

    cout << "Mean = " << mean << "\n";

    cout << "Standard Deviation = " << standardDeviation;

    return 0;

}
```

## 12. Swap Two Numbers Using Pointers
```cpp
#include <iostream>

using namespace std;

int main() {

    int a, b;

    cin >> a >> b;

    // p stores the address of a; q stores the address of b.
    int *p = &a;

    int *q = &b;

    // Swap values through dereferencing, without swapping addresses.
    int temp = *p;

    *p = *q;

    *q = temp;

    cout << a << " " << b;

    return 0;

}
```

## 13. Count Positive, Negative, and Zero Elements in an Array
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

    int arr[1000];

    // Keep separate counters for positive, negative and zero values.
    int positive = 0, negative = 0, zero = 0;

for (int i = 0; i < n; i++) {

        cin >> arr[i];

        // Each number belongs to exactly one category.
        if (arr[i] > 0) positive++;

        else if (arr[i] < 0) negative++;

        else zero++;

    }

    cout << "Positive: " << positive << "\n";

    cout << "Negative: " << negative << "\n";

    cout << "Zero: " << zero;

    return 0;

}
```

## 14. Second Largest Element in an Array Using Pointers
```cpp
#include <iostream>

using namespace std;

int main() {

    int n;

    cin >> n;

    int arr[1000];

    for (int i = 0; i < n; i++) cin >> arr[i];
```

    // Scan values through the pointer instead of arr[i].
    int *ptr = arr;

    // Flags distinguish missing values from valid values such as 0.
```cpp
    int largest = 0, secondLargest = 0;

    bool hasLargest = false, hasSecond = false;

    for (int i = 0; i < n; i++) {

        int value = *(ptr + i);
```

        // A new maximum pushes the old maximum to second largest.
        if (!hasLargest || value > largest) {

```cpp
            if (hasLargest) {

                secondLargest = largest;

                hasSecond = true;

            }

            largest = value;

hasLargest = true;
```

        // Ignore duplicates of the largest; track a distinct runner-up.
        } else if (value < largest &&

                   (!hasSecond || value > secondLargest)) {

```cpp
            secondLargest = value;

            hasSecond = true;

        }

    }

    if (hasSecond) cout << "Second Largest: " << secondLargest;

    else cout << "does not exist";

    return 0;

}
```
