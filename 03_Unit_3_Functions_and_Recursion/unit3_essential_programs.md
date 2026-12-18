---
title: "Unit 3: Functions & Recursion — Essential C++ Programs"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 3"
category: "programs"
language: "cpp"
source_file: "Function_and_Recursion(Essential Programs).pdf"
pages: 13
extraction_method: "native_pypdf"
topics:
  - functions
  - recursion
  - essential-programs
---

# Unit 3: Functions & Recursion — Essential C++ Programs

> **Source:** `Function_and_Recursion(Essential Programs).pdf` | **Pages:** 13

## Contents

- [1. Basic Arithmetic Operations Using User-Defined Functions](#1-basic-arithmetic-operations-using-user-defined-functions)
- [2. Check Whether a Number is Prime Using a User-Defined Function](#2-check-whether-a-number-is-prime-using-a-user-defined-function)
- [3. Calculate the Average Marks Using a User-Defined Function](#3-calculate-the-average-marks-using-a-user-defined-function)
- [4. Count the Number of Digits Using a User-Defined Function](#4-count-the-number-of-digits-using-a-user-defined-function)
- [5. Fibonacci Series Using Recursion](#5-fibonacci-series-using-recursion)
- [6. Greatest Common Divisor (GCD) Using Recursion](#6-greatest-common-divisor-gcd-using-recursion)
- [7. Binomial Coefficient (nCr) Using Recursion](#7-binomial-coefficient-ncr-using-recursion)
- [8. Sum of a Series Using Recursion](#8-sum-of-a-series-using-recursion)
- [9. Factorial of a Number Using a Function](#9-factorial-of-a-number-using-a-function)
- [10. Power of a Number Using Recursion](#10-power-of-a-number-using-recursion)
- [11. Prime Numbers in a Given Range Using Functions](#11-prime-numbers-in-a-given-range-using-functions)
- [12. Palindrome Numbers Between Two Given Intervals](#12-palindrome-numbers-between-two-given-intervals)
- [13. Binary and Hexadecimal Equivalents of a Decimal Number](#13-binary-and-hexadecimal-equivalents-of-a-decimal-number)

Functions and Recursion
## 1. Basic Arithmetic Operations Using User-Defined Functions
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// Each function performs one arithmetic operation.
float add(float a, float b) {
    return a + b;
}

float subtract(float a, float b) {
    return a - b;
}

float multiply(float a, float b) {
    return a * b;
}

float divide(float a, float b) {
    if (b == 0) {
        cout << "Cannot divide by zero" << endl;
        return 0.0;  // The driver prints this as 0.00 on the next line.
    }
    return a / b;
}

int main() {
    float a, b;
    char op;

    cin >> a >> b;
    cin >> op;

    cout << fixed << setprecision(2);

    switch (op) {
```
        case '+':
```cpp
            cout << add(a, b);
            break;
```

        case '-':
```cpp
            cout << subtract(a, b);
            break;
```

        case '*':
```cpp
            cout << multiply(a, b);
            break;
```

        case '/':
```cpp
            cout << divide(a, b);
            break;
```

        default:
```cpp
            cout << "Error: Invalid operator";
    }

    return 0;
}
```

## 2. Check Whether a Number is Prime Using a User-Defined Function
```cpp
#include <iostream>
using namespace std;

bool isPrime(int n) {

    // Prime numbers are greater than 1.
    if (n <= 1)
        return false;

    // It is sufficient to check divisors up to sqrt(n).
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0)
            return false;
    }

    return true;
}

int main() {
    int n;
    cin >> n;

    if (isPrime(n))
        cout << n << " is a prime number";
    else
        cout << n << " is not a prime number";

    return 0;
}
```

## 3. Calculate the Average Marks Using a User-Defined Function
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

double calculateAverage(int marks[], int n) {
    int sum = 0;

    // Add the marks of all subjects.
    for (int i = 0; i < n; i++) {
        sum += marks[i];
    }

    // Convert sum to double to avoid integer division.
    return static_cast<double>(sum) / n;
}

int main() {
    int N;
    cin >> N;

    int marks[100];

    for (int i = 0; i < N; i++)
        cin >> marks[i];

    cout << fixed << setprecision(2);
    cout << calculateAverage(marks, N);

    return 0;
}
```

## 4. Count the Number of Digits Using a User-Defined Function
```cpp
#include <iostream>
using namespace std;

int countDigits(int n) {

    // Treat zero as a one-digit number.
    if (n == 0)
        return 1;

    int count = 0;

    // Remove the sign for negative numbers.
    // Using a wider type also safely handles the minimum int value.
    long long number = n;
    if (number < 0)
        number = -number;

    while (number > 0) {
        count++;
        number /= 10;
    }

    return count;
}

int main() {
    int N;
    cin >> N;

    cout << countDigits(N);

    return 0;
}
```

## 5. Fibonacci Series Using Recursion
```cpp
#include <iostream>
using namespace std;

long long fibonacci(int n) {

    // Base cases: first two Fibonacci terms.
    if (n == 0)
        return 0;
    if (n == 1)
        return 1;

    // Each term is the sum of the previous two terms.
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int N;
    cin >> N;

    for (int i = 0; i < N; i++) {
        cout << fibonacci(i);
        if (i != N - 1)
            cout << " ";
    }

    return 0;
}
```

## 6. Greatest Common Divisor (GCD) Using Recursion
```cpp
#include <iostream>
using namespace std;

int gcd(int a, int b) {

    // Make both values non-negative.
    if (a < 0) a = -a;
    if (b < 0) b = -b;

    // Base case: gcd(a, 0) = a.
    if (b == 0)
        return a;

    // Euclid's recursive algorithm.
    return gcd(b, a % b);
}

int main() {
    int num1, num2;
    cin >> num1 >> num2;

    cout << gcd(num1, num2);

    return 0;
}
```

## 7. Binomial Coefficient (nCr) Using Recursion
```cpp
#include <iostream>
using namespace std;

long long factorial(int n) {

    // Base case: 0! and 1! are both 1.
    if (n <= 1)
        return 1;

    return n * factorial(n - 1);
}

int main() {
    int n, r;
    cin >> n >> r;

    // nCr = n! / (r! * (n-r)!).
    // The usual valid input condition is 0 <= r <= n.
    long long ncr = factorial(n) /
                    (factorial(r) * factorial(n - r));

    cout << ncr;

    return 0;
}
```

## 8. Sum of a Series Using Recursion
Series: 1 + 1/2 + 1/3 + ... + 1/n  (the nth harmonic sum)
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

double calculateSeriesSum(int n) {

    // Base case: the sum of the first zero terms is zero.
    if (n == 0)
        return 0.0;

    // H(n) = H(n-1) + 1/n.
    return calculateSeriesSum(n - 1) + 1.0 / n;
}

int main() {
    int n;
    cin >> n;

    // The series is defined for positive n.
    if (n <= 0) {
        cout << "Invalid";
        return 0;
    }

    cout << fixed << setprecision(2);
    cout << calculateSeriesSum(n);

    return 0;
}
```

## 9. Factorial of a Number Using a Function
```cpp
#include <iostream>
using namespace std;

unsigned long long factorial(int n) {

    // Base case: 0! = 1.
    if (n <= 1)
        return 1;

    // Multiply n by the factorial of the previous number.
    return static_cast<unsigned long long>(n) * factorial(n - 1);
}

int main() {
    int N;
    cin >> N;

    cout << factorial(N);

    return 0;
}
```

## 10. Power of a Number Using Recursion
```cpp
#include <iostream>
using namespace std;

long long power(int a, int n) {

    // Any non-zero number raised to power 0 is 1.
    if (n == 0)
        return 1;

    // Recursive case: a^n = a * a^(n-1).
    return static_cast<long long>(a) * power(a, n - 1);
}

int main() {
    int a, n;
    cin >> a >> n;

    cout << power(a, n);

    return 0;
}
```

## 11. Prime Numbers in a Given Range Using Functions
```cpp
#include <iostream>
using namespace std;

bool isPrime(int n) {
    if (n <= 1)
        return false;

    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0)
            return false;
    }

    return true;
}

int main() {
    int start, end;
    cin >> start >> end;

    for (int i = start; i <= end; i++) {
        if (isPrime(i))
            cout << i << " ";
    }

    return 0;
}
```

## 12. Palindrome Numbers Between Two Given Intervals
```cpp
#include <iostream>
using namespace std;

bool isPalindrome(int n) {
    int original = n;
    int reversed = 0;

    // Reverse the digits of the number.
    while (n > 0) {
        int digit = n % 10;
        reversed = reversed * 10 + digit;
        n /= 10;
    }

    // A single digit (including zero) is a palindrome.
    return original == reversed;
}

int main() {
    int lower, upper;
    cin >> lower >> upper;

    bool first = true;

    for (int i = lower; i <= upper; i++) {
        if (isPalindrome(i)) {
```
            if (!first)
```cpp
                cout << " ";
            cout << i;
            first = false;
        }
    }

    return 0;
}
```

## 13. Binary and Hexadecimal Equivalents of a Decimal Number
```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

void decimalToBinary(int n) {
    if (n == 0) {
        cout << 0;
        return;
    }

    string binary = "";

    // Repeatedly divide by 2; remainders form the binary digits.
    while (n > 0) {
        int remainder = n % 2;
        binary += char('0' + remainder);
        n /= 2;
    }

    // Digits were collected in reverse order.
    reverse(binary.begin(), binary.end());
    cout << binary;
}

void decimalToHex(int n) {
    if (n == 0) {
        cout << 0;
        return;
    }

    string hexadecimal = "";
    const char digits[] = "0123456789ABCDEF";

    // Repeatedly divide by 16 to obtain hexadecimal digits.
    while (n > 0) {
        int remainder = n % 16;
        hexadecimal += digits[remainder];
        n /= 16;
    }

    reverse(hexadecimal.begin(), hexadecimal.end());
    cout << hexadecimal;
}

int main() {
    int N;
    cin >> N;

    cout << "Binary number: ";
    decimalToBinary(N);
    cout << endl;

    cout << "Hex number: ";
    decimalToHex(N);

    return 0;
}
```
