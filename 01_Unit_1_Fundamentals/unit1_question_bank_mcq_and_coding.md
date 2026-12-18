---
title: "Unit 1: C++ Fundamentals — Question Bank (MCQs & Coding)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 1"
category: "question_bank"
language: "cpp"
source_file: "26IT101ESB__Unit_1_Question_Bank_MCQ_and Coding-1.pdf"
pages: 80
extraction_method: "native_pypdf"
deduplicated_questions_removed: 3
topics:
  - cpp-basics
  - iostream
  - data-types
  - operators
  - conditionals
  - loops
---

# Unit 1: C++ Fundamentals — Question Bank (MCQs & Coding)

> **Source:** `26IT101ESB__Unit_1_Question_Bank_MCQ_and Coding-1.pdf` | **Pages:** 80

Programming for Problem Solving(26IT101ESB)
QUESTION BANK
UNIT 1

TOTAL 100 Questions

## SECTION A — 40 MCQs
Choose the correct option. Output-based questions contain properly spaced multiline C++ code.
### Q1. Which header file is used for cin and cout?
A) <stdio.h> B) <iostream>
C) <math.h> D) <string.h>
**Answer:** B) <iostream>

**Explanation:** The <iostream> header provides the standard input and output stream
objects, including cin for input and cout for output.

### Q2. Which is the correct main function?
A) main() B) int main()
C) void int main() D) start()
**Answer:** B) int main()

**Explanation:** The main function is the starting point of a C++ program. The standard form
returns an int value to the operating system.

### Q3. Which operator is used with cout?
A) >> B) <<
C) == D) =

**Answer:** B) <<

**Explanation:** The insertion operator << sends data to an output stream such as cout.

### Q4. Which operator is used with cin?
A) >> B) <<
C) && D) %
**Answer:** A) >>

**Explanation:** The extraction operator >> reads data from an input stream such as cin.

### Q5. Which is a valid integer declaration?
A) integer n; B) int n;
C) number n; D) num n;
**Answer:** B) int n;

**Explanation:** int is the built-in C++ data type used to declare an integer variable.

### Q6. What is 17 % 5?
A) 2 B) 3
C) 4 D) 5
**Answer:** A) 2

**Explanation:** The % operator gives the remainder. Dividing 17 by 5 gives quotient 3 and remainder
2.

### Q7. Which operator is used for equality comparison?
A) = B) ==
C) != D) <=
**Answer:** B) ==

**Explanation:** The == operator compares two values for equality. The = operator is used for
assignment.

### Q8. What is the value of x after executing the following statements?
A) 2 B) 5
C) 8 D) 15
**Answer:** C) 8

**Explanation:** Initially x is 5. The statement x += 3 is equivalent to x = x + 3, so x becomes 8.

### Q9. Which data type stores one character?
A) char B) string
C) text D) character
**Answer:** A) char

**Explanation:** The char data type is used to store a single character, such as A, b, or 7.

### Q10. Which is a relational operator?
A) && B) ++
C) <= D) +=
**Answer:** C) <=

**Explanation:** <= is a relational operator because it compares two values and produces a
Boolean result.

### Q11. What does && represent?
A) OR B) AND
C) NOT D) assignment
**Answer:** B) AND

**Explanation:** The logical AND operator && is true only when both conditions are true.

### Q12. Which statement is used for two-way selection?
A) for B) if-else
C) while D) switch
**Answer:** B) if-else

**Explanation:** An if-else statement provides two alternatives: one block executes when the
condition is true and the other when it is false.

### Q13. Which keyword exits a loop immediately?
A) continue B) break
C) skip D) return only
**Answer:** B) break

**Explanation:** break immediately terminates the nearest loop or switch statement and
transfers control to the statement after it.

### Q14. Which keyword skips the current loop iteration?
A) break B) continue
C) stop D) skiploop
**Answer:** B) continue

**Explanation:** continue skips the remaining statements of the current loop iteration and
starts the next iteration.

### Q15. Which loop executes at least once?
A) for B) while
C) do-while D) nested for
**Answer:** C) do-while

**Explanation:** A do-while loop executes its body first and checks the condition afterward,
so the body runs at least once.

### Q16. How many times will the body of the following loop execute?
```cpp
for (int i = 1; i <= 5; i++) {
    cout << i << " ";
}
```
A) 4 B) 5
C) 6 D) Infinite
**Answer:** B) 5

**Explanation:** The loop starts at i = 1 and runs for i = 1, 2, 3, 4, and 5. Therefore, the body executes
5 times.

### Q17. What is the final value of i after executing the following loop?
```cpp
for (int i = 0; i < 5; i++) {
    cout << i << " ";
}
```
A) 4 B) 5
C) 6 D) 0
**Answer:** B) 5

**Explanation:** The loop runs with i = 0, 1, 2, 3, and 4. After the last increment, i becomes 5 and the
condition i < 5 becomes false.

### Q18. What is the output of the following code?
```cpp
int x = 5;
cout << x + 2 * 3;
```
A) 21 B) 11
C) 15 D) 7
**Answer:** B) 11

**Explanation:** Multiplication has higher precedence than addition. First 2 * 3 = 6, then 5 + 6 = 11.

### Q19. What is the output of the following code?
```cpp
int a = 10;

if (a > 5)
{
    cout << "Yes";
}
else
{
    cout << "No";
}
```
A) Yes B) No
C) 10 D) Error
**Answer:** A) Yes

**Explanation:** a is 10, and 10 > 5 is true, so the if block executes and prints Yes.

### Q20. What is the output of the following code?
```cpp
int n = 8;

if (n % 2 == 0)
{
    cout << "Even";
}
else
{
    cout << "Odd";
}
```

A) Odd B) Even
C) 8 D) Error
**Answer:** B) Even

**Explanation:** 8 % 2 is 0, so the condition n % 2 == 0 is true and the program prints Even.

### Q21. What is the output of the following code?
```cpp
int x = 3;

while (x <= 5)
{
    cout << x << " "
```
    x++
}
A) 3 4 5 B) 3 4
C) 4 5 6 D) 5 4 3
**Answer:** A) 3 4 5

**Explanation:** x starts at 3. The loop prints 3, increments to 4, prints 4, increments to 5, prints
5, then stops when x becomes 6.

### Q22. What is the output of the following code?
```cpp
for (int i = 1; i <= 3; i++) {
    cout << i * i << " ";
}
```
A) 1 2 3 B) 1 4 9
C) 2 4 6 D) 1 3 5
**Answer:** B) 1 4 9

**Explanation:** The loop prints i*i for i = 1, 2, and 3. The values are 1, 4, and 9.

### Q23. What is the output of the following code?
```cpp
int n = 10;

for (int i = 2; i <= n; i += 2)
{
    cout << i << " ";

}
```
A) 1 3 5 7 9 B) 2 4 6 8 10
C) 2 6 10 D) 10 8 6 4 2
**Answer:** B) 2 4 6 8 10

**Explanation:** The loop starts at 2 and increases i by 2 each time, so it prints all even
numbers from 2 through 10.

### Q24. What is the output of the following code?
```cpp
int n = 5, sum = 0;

for (int i = 1; i <= n; i++)
{
    sum += i;
}

cout << sum;
```
A) 10 B) 15
C) 20 D) 5
**Answer:** B) 15

**Explanation:** sum starts at 0 and adds 1 + 2 + 3 + 4 + 5. The total is 15.

### Q25. What is the output of the following code?
```cpp
int n = 123, sum = 0;

while (n != 0)
{
```
    sum += n % 10
    n /= 10
}

```cpp
cout << sum;
```
A) 5 B) 6
C) 123 D) 3
**Answer:** B) 6

**Explanation:** The digits of 123 are 3, 2, and 1. Their sum is 3 + 2 + 1 = 6.

### Q26. What is the output of the following code?
```cpp
int n = 1234, reverse = 0;

while (n != 0)
{
    reverse = reverse * 10 + n % 10
```
    n /= 10
}

```cpp
cout << reverse;
```
A) 1234 B) 4321
C) 4312 D) 1243
**Answer:** B) 4321

**Explanation:** The loop extracts digits from right to left and builds the reverse number.
Therefore, 1234 becomes 4321.

### Q27. What is the output of the following code?
```cpp
int n = 7;
bool prime = true;

for (int i = 2; i < n; i++) {
    if (n % i == 0)
        prime = false;
}

cout << (prime ? "Prime" : "Not Prime");
```
A) Prime B) Not Prime
C) 7 D) Error
**Answer:** A) Prime

**Explanation:** For n = 7, none of the integers 2 through 6 divides 7 exactly. Therefore, the
number is prime.

### Q28. Which loop is generally preferred when the number of iterations is known?
A) for B) while

C) do-while D) switch
**Answer:** A) for

**Explanation:** A for loop is generally convenient when the number of iterations is known because
initialization, condition, and update are written together.

### Q29. Which statement is used to choose among multiple fixed cases?
A) if B) switch
C) while D) continue
**Answer:** B) switch

**Explanation:** A switch statement selects one of several fixed cases based on the value of
an expression.

### Q30. Which operator gives the remainder of integer division?
A) / B) %
C) // D) *
**Answer:** B) %

**Explanation:** The modulus operator % returns the remainder after integer division.

### Q31. What is the value of 5/2 when both operands are int?
A) 2 B) 2.5
C) 3 D) 1
**Answer:** A) 2

**Explanation:** Both operands are int, so integer division is performed. The fractional part of 5/2 is
discarded, giving 2.

### Q32. Which operator means logical OR?
A) && B) ||
C) ! D) ==
**Answer:** B) ||

**Explanation:** The logical OR operator || is true when at least one of its conditions is true.

### Q33. Which statement immediately terminates the current loop or switch case?
A) continue B) break

C) goto D) case
**Answer:** B) break

**Explanation:** break immediately exits the nearest loop or switch statement.

### Q34. Which part of a for loop changes the loop variable after each iteration?
A) initialization B) condition
C) update D) body only
**Answer:** C) update

**Explanation:** The update part of a for loop changes the loop variable after each iteration,
such as i++.

### Q35. What is printed by the following code?
A) true B) false
C) 1 D) 10
**Answer:** C) 1

**Explanation:** The comparison 10 > 5 is true. When a Boolean value is printed with cout, true is
displayed as 1 by default.

### Q36. Which data type is suitable for storing decimal values such as 12.75?
```cpp
cout << (10 > 5);
```
A) int B) char
C) double D) bool
**Answer:** C) double

**Explanation:** double is a floating-point data type suitable for storing decimal values such
as 12.75.

### Q37. Which keyword is used to define a constant variable?
A) constant B) const
C) fixed D) static
**Answer:** B) const

**Explanation:** The const keyword makes a variable read-only after its initialization.

### Q38. What is the value of 2*3+4?

A) 14 B) 10
C) 24 D) 9
**Answer:** B) 10

**Explanation:** Multiplication is performed before addition, so 2 * 3 + 4 becomes 6 + 4 = 10.

### Q39. Which loop checks its condition before executing the body?
A) while B) do-while
C) switch D) if only
**Answer:** A) while

**Explanation:** A while loop checks its condition before executing the body. If the condition is
initially false, the body may execute zero times.

### Q40. Which statement skips the remaining statements of the current loop iteration?
A) break B) continue
C) return D) switch
**Answer:** B) continue

**Explanation:** continue skips the remaining statements in the current iteration and
proceeds to the next iteration of the loop.

MCQ Answer Key
### Q1. B 2. B 3. B 4. A 5. B
### Q6. A 7. B 8. C 9. A 10. C
### Q11. B 12. B 13. B 14. B 15. C
### Q16. B 17. B 18. B 19. A 20. B
### Q21. A 22. B 23. B 24. B 25. B
### Q26. B 27. A 28. A 29. B 30. B
### Q31. B 32. B 33. B 34. C 35. C
### Q36. B 37. B 38. A 39. A 40. B

## SECTION B — 60 PROGRAMMING QUESTIONS WITH SOLUTIONS
Each question has a proper problem statement, input format, output format, sample test case and complete
multiline C++ solution. No user-defined functions are used.
### Q1. Perform five arithmetic operations on two integers.
Problem Statement
Write a C++ program to read two integers and perform addition, subtraction, multiplication, division, and
modulo on them. Print the result of each operation.
Input Format
Enter two integers a and b.
Output Format
Print the addition, subtraction, multiplication, division, and modulo results.
**Sample Input:**
Enter two numbers : 17 5
**Sample Output:**
Addition = 22 Subtraction = 12 Multiplication = 85 Division = 3 Modulo = 2
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
 int main()
{     int a, b;
   cout << "Enter two numbers : ";
   cin >> a >> b;
   cout << "Addition = " << a + b << endl;
   cout << "Subtraction = " << a - b << endl;
  cout << "Multiplication = " << a * b << endl;
   cout << "Division = " << a / b << endl;

cout << "Modulo = " << a % b << endl;
   return 0;
 }
```
────────────────────────────────────────────────────────────────────────
### Q2. Find the area of a rectangle.
Problem Statement
Find the area of a rectangle.
INPUT FORMAT OUTPUT FORMAT
Length and breadth of a rectangle. Print the area.

SAMPLE INPUT
Enter length and breadth : 8 5

SAMPLE OUTPUT
Area = 40

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int length, breadth;
    cout << "Enter length and breadth : ";
    cin >> length >> breadth;

    cout << "Area = " << length * breadth;

    return 0;
}
```

────────────────────────────────────────────────────────────────────────
### Q3. Convert Celsius to Fahrenheit.
Problem Statement
Convert Celsius to Fahrenheit.
INPUT FORMAT OUTPUT FORMAT
Temperature in Celsius. Print the equivalent Fahrenheit temperature.

SAMPLE INPUT
Enter temperature in Celsius : 25

SAMPLE OUTPUT
Fahrenheit = 77

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    double celsius;
    cout << "Enter temperature in Celsius : ";
    cin >> celsius;

    double fahrenheit = (celsius * 9.0 / 5.0) + 32;
    cout << "Fahrenheit = " << fahrenheit;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q4. Calculate simple interest.
Problem Statement

Calculate simple interest.
INPUT FORMAT OUTPUT FORMAT
Principal, rate and time. Print simple interest.

SAMPLE INPUT
Enter principal, rate and time : 10000 5 2

SAMPLE OUTPUT
Simple Interest = 1000

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    double p, r, t;
    cout << "Enter principal, rate and time : ";
    cin >> p >> r >> t;

    double si = (p * r * t) / 100;
    cout << "Simple Interest = " << si;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q5. Check whether a number is even or odd.
Problem Statement
Check whether a number is even or odd.
INPUT FORMAT OUTPUT FORMAT

One integer. Print Even or Odd.

SAMPLE INPUT
Enter a number : 24

SAMPLE OUTPUT
Even

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    if (n % 2 == 0)
{
    cout << "Even";
}
else
{
    cout << "Odd";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q6. Check whether a number is positive, negative, or zero.
Problem Statement
Check whether a number is positive, negative, or zero.

INPUT FORMAT OUTPUT FORMAT
One integer. Print Positive, Negative, or Zero.

SAMPLE INPUT
Enter a number : -8

SAMPLE OUTPUT
Negative

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    if (n > 0)
        cout << "Positive";
    else if (n < 0)
{
    cout << "Negative";
}
else
{
    cout << "Zero";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q7. Find the larger of two numbers.

Problem Statement
Find the larger of two numbers.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print the larger number.

SAMPLE INPUT
Enter a number : 18 25

SAMPLE OUTPUT
Largest = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cout << "Enter two numbers : ";
    cin >> a >> b;

    if (a > b)
{
    cout << "Largest = " << a;
}
else
{
    cout << "Largest = " << b;
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────

### Q8. What is the value of x after executing the following statements?
Problem Statement
Find the largest of three numbers.
INPUT FORMAT OUTPUT FORMAT
Three integers. Print the largest number.

SAMPLE INPUT
Enter a number : 12 35 20

SAMPLE OUTPUT
Largest = 35

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b, c;
    cout << "Enter three numbers : ";
    cin >> a >> b >> c;

    if (a >= b && a >= c)
        cout << "Largest = " << a;
    else if (b >= a && b >= c)
{
    cout << "Largest = " << b;
}
else
{
    cout << "Largest = " << c;
}

    return 0;

}
```
────────────────────────────────────────────────────────────────────────
### Q9. Check whether a year is a leap year.
Problem Statement
Check whether a year is a leap year.
INPUT FORMAT OUTPUT FORMAT
One year. Print Leap Year or Not a Leap Year.

SAMPLE INPUT
Enter a year : 2024

SAMPLE OUTPUT
Leap Year

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int year;
    cout << "Enter a year : ";
    cin >> year;
```

    if ((year % 400 == 0) ||
        (year % 4 == 0 && year % 100 != 0))
```cpp
        cout << "Leap Year";
    else
        cout << "Not a Leap Year";

    return 0;
}
```

────────────────────────────────────────────────────────────────────────
### Q10. Check whether a character is a vowel or consonant.
Problem Statement
Check whether a character is a vowel or consonant.
INPUT FORMAT OUTPUT FORMAT
One character. Print Vowel or Consonant.

SAMPLE INPUT
Enter a character : E

SAMPLE OUTPUT
Vowel

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Enter a character : ";
    cin >> ch;

    if (ch == 'a' || ch == 'e' || ch == 'i' ||
```
        ch == 'o' || ch == 'u' ||
        ch == 'A' || ch == 'E' || ch == 'I' ||
        ch == 'O' || ch == 'U')
{
```cpp
    cout << "Vowel";
}
else
{
    cout << "Consonant";

}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q11. Create a calculator using switch.
Problem Statement
Create a calculator using switch.
INPUT FORMAT OUTPUT FORMAT
Two integers and an operator (+, -, *, /). Print the arithmetic result or Invalid operator.

SAMPLE INPUT
Enter two numbers : 12 8
Enter operator (+, -, *, /) : +

SAMPLE OUTPUT
20

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    char op;

    cout << "Enter two numbers : ";
    cin >> a >> b;
    cout << "Enter operator (+, -, *, /) : ";
    cin >> op;

switch (op) {
```
        case '+':
```cpp
            cout << a + b;
            break;
```
        case '-':
```cpp
            cout << a - b;
            break;
```
        case '*':
```cpp
            cout << a * b;
            break;
```
        case '/':
```cpp
            cout << a / b;
            break;
```
        default:
```cpp
            cout << "Invalid operator";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q12. Print numbers from 1 to n.
Problem Statement
Read n and print every integer from 1 through n using a loop.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print numbers from 1 to n.

SAMPLE INPUT
Enter the value of n : 5

SAMPLE OUTPUT
1 2 3 4 5

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        cout << i << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q13. Print numbers from n to 1.
Problem Statement
Read n and print every integer from n down to 1 using a loop.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print numbers from n to 1.

SAMPLE INPUT
Enter the value of n : 5

SAMPLE OUTPUT
5 4 3 2 1

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int i = n; i >= 1; i--) {
        cout << i << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q14. Print even numbers from 1 to n.
Problem Statement
Read n and print all even integers between 1 and n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print even numbers from 1 to n.

SAMPLE INPUT
Enter the value of n : 10

SAMPLE OUTPUT
2 4 6 8 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;

cout << "Enter the value of n : ";
    cin >> n;

    for (int i = 2; i <= n; i += 2) {
        cout << i << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q15. Find the sum from 1 to n.
Problem Statement
Read n and calculate 1 + 2 + 3 + ... + n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print the sum from 1 to n.

SAMPLE INPUT
Enter the value of n : 5

SAMPLE OUTPUT
Sum = 15

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

int sum = 0;

    for (int i = 1; i <= n; i++) {
        sum += i;
    }

    cout << "Sum = " << sum;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q16. How many times will the body of the following loop execute?
Problem Statement
Read n and calculate n! = 1 × 2 × 3 × ... × n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print n factorial.

SAMPLE INPUT
Enter a number : 5

SAMPLE OUTPUT
Factorial = 120

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

long long fact = 1;

    for (int i = 1; i <= n; i++) {
        fact *= i;
    }

    cout << "Factorial = " << fact;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q17. What is the final value of i after executing the following loop?
Problem Statement
Read a number and print its multiplication table from 1 to 10.
INPUT FORMAT OUTPUT FORMAT
One integer. Print its multiplication table from 1 to 10.

SAMPLE INPUT
Enter a number : 5

SAMPLE OUTPUT
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    for (int i = 1; i <= 10; i++) {
        cout << n << " x " << i << " = "
             << n * i << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q18. What is the output of the following code?
Problem Statement
Read an integer and count how many decimal digits it contains.
INPUT FORMAT OUTPUT FORMAT
One integer. Print the number of digits.

SAMPLE INPUT
Enter a number : 5072

SAMPLE OUTPUT
Digits = 4

#### C++ Solution
```cpp
#include <iostream>

using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    if (n < 0)
        n = -n;

    int count = 0;

    if (n == 0) {
        count = 1;
    } else {
        while (n != 0)
{
    count++
```
    n = n / 10
}
    }

```cpp
    cout << "Digits = " << count;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q19. What is the output of the following code?
Problem Statement
Read an integer and add all of its decimal digits.
INPUT FORMAT OUTPUT FORMAT
One integer. Print the sum of its digits.

SAMPLE INPUT
Enter a number : 5072

SAMPLE OUTPUT
Sum of digits = 14

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    if (n < 0)
        n = -n;

    int sum = 0;

    while (n != 0)
{
```
    sum += n % 10
    n = n / 10
}

```cpp
    cout << "Sum of digits = " << sum;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q20. What is the output of the following code?
Problem Statement
Read an integer and form its reverse by taking its digits from right to left.
INPUT FORMAT OUTPUT FORMAT

One integer. Print the reversed integer.

SAMPLE INPUT
Enter a number : 1234

SAMPLE OUTPUT
Reverse = 4321

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    int reverse = 0;

    while (n != 0)
{
```
    int digit = n % 10
    reverse = reverse * 10 + digit
    n = n / 10
}

```cpp
    cout << "Reverse = " << reverse;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q21. Check whether a number is palindrome.
Problem Statement

Check whether a number is palindrome.
Concept / Definition
DEFINITION
A palindrome number reads the same from left to right and from right to left. Example: 1221 is a palindrome
because its reverse is also 1221.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Palindrome or Not Palindrome.

SAMPLE INPUT
Enter a number : 1221

SAMPLE OUTPUT
Palindrome

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    int original = n;
    int reverse = 0;

    while (n != 0)
{
```
    int digit = n % 10
    reverse = reverse * 10 + digit
    n = n / 10
}

```cpp
if (original == reverse)
{
    cout << "Palindrome";
}
else
{
    cout << "Not Palindrome";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q22. What is the output of the following code?
Problem Statement
Check whether a number is prime.
Concept / Definition
DEFINITION
A prime number is a positive integer greater than 1 that has exactly two positive factors: 1 and the number
itself. Example: 17 is prime.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Prime or Not Prime.

SAMPLE INPUT
Enter a number : 17

SAMPLE OUTPUT
Prime

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    bool prime = true;

    if (n < 2)
        prime = false;

    for (int i = 2; i < n; i++) {
        if (n % i == 0) {
            prime = false;
            break;
        }
    }

    if (prime)
{
    cout << "Prime";
}
else
{
    cout << "Not Prime";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q23. What is the output of the following code?
Problem Statement
Read n and print every prime number from 1 through n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print all prime numbers from 1 to n.

SAMPLE INPUT
Enter the value of n : 10

SAMPLE OUTPUT
2 3 5 7

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int num = 2; num <= n; num++) {
        bool prime = true;

        for (int i = 2; i < num; i++) {
            if (num % i == 0) {
                prime = false;
                break;
            }
        }

        if (prime)
            cout << num << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q24. What is the output of the following code?

Problem Statement
Find GCD of two numbers.
Concept / Definition
DEFINITION
The GCD (Greatest Common Divisor) is the largest positive integer that divides both given numbers exactly.
Example: GCD(24, 18) = 6.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print their GCD.

SAMPLE INPUT
Enter two numbers : 24 18

SAMPLE OUTPUT
GCD = 6

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cout << "Enter two numbers : ";
    cin >> a >> b;

    while (b != 0)
{
```
    int r = a % b
    a = b
    b = r
}

```cpp
cout << "GCD = " << a;

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q25. What is the output of the following code?
Problem Statement
Read the number of rows and print a right-angled triangle of stars.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print a star triangle.

SAMPLE INPUT
Enter the number of rows : 4

SAMPLE OUTPUT
*
* *
* * *
* * * *

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {

cout << "* ";
        }
        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q26. What is the output of the following code?
Problem Statement
Read the number of rows and print a triangle containing increasing integers in each row.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print a number triangle.

SAMPLE INPUT
Enter the number of rows : 4

SAMPLE OUTPUT
1
1 2
1 2 3
1 2 3 4

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            cout << j << " ";
        }
        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q27. What is the output of the following code?
Problem Statement
Print odd numbers from 1 to n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print all odd numbers from 1 to n.

SAMPLE INPUT
5

SAMPLE OUTPUT
1 3 5

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

for (int i = 1; i <= n; i += 2)
{
    cout << i << " ";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q28. Find the sum of even numbers from 1 to n.
Problem Statement
Find the sum of even numbers from 1 to n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print the sum of all even numbers from 1 to n.

SAMPLE INPUT
10

SAMPLE OUTPUT
Sum = 30

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int i = 2; i <= n; i += 2)

{
    sum += i;
}

    cout << "Sum = " << sum;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q29. Find the sum of odd numbers from 1 to n.
Problem Statement
Find the sum of odd numbers from 1 to n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print the sum of all odd numbers from 1 to n.

SAMPLE INPUT
9

SAMPLE OUTPUT
Sum = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int i = 1; i <= n; i += 2)
{

sum += i;
}

    cout << "Sum = " << sum;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q30. Count even and odd numbers from 1 to n.
Problem Statement
Count even and odd numbers from 1 to n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print the counts of even and odd numbers from 1 to n.

SAMPLE INPUT
7

SAMPLE OUTPUT
Even = 3
Odd = 4

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, even = 0, odd = 0;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {

if (i % 2 == 0)
{
    even++;
}
else
{
    odd++;
}
    }

    cout << "Even = " << even << endl;
    cout << "Odd = " << odd;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q31. Calculate x raised to the power y using a loop.
Problem Statement
Calculate x raised to the power y using a loop.
INPUT FORMAT OUTPUT FORMAT
Two integers x and y, where y is non-negative. Print x raised to the power y.

SAMPLE INPUT
2 5

SAMPLE OUTPUT
Power = 32

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int x, y;
    long long result = 1;

    cout << "Enter base and exponent : ";
    cin >> x >> y;

    for (int i = 1; i <= y; i++)
{
    result *= x;
}

    cout << "Power = " << result;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q32. Print the Fibonacci series up to n terms.
Problem Statement
Print the Fibonacci series up to n terms.
Concept / Definition
DEFINITION
The Fibonacci sequence starts with 0 and 1. Each next term is the sum of the previous two terms: 0, 1, 1, 2,
3, 5, 8, ...
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of terms. Print the first n Fibonacci terms.

SAMPLE INPUT
7

SAMPLE OUTPUT
0 1 1 2 3 5 8

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    long long a = 0, b = 1;

    cout << "Enter the number of terms : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        cout << a << " ";
        long long c = a + b;
        a = b;
        b = c;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q33. Check whether a number is an Armstrong number.
Problem Statement
Check whether a number is an Armstrong number.
Concept / Definition
DEFINITION
An Armstrong number is equal to the sum of its digits, where each digit is raised to the power equal to the
total number of digits. Example: 153 = 1³ + 5³ + 3³ = 153.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Armstrong Number or Not Armstrong Number.

SAMPLE INPUT
153

SAMPLE OUTPUT
Armstrong Number

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, temp, digits = 0, sum = 0;
    cout << "Enter a number : ";
    cin >> n;

    temp = n;
    if (temp == 0)
        digits = 1;
    else {
        while (temp != 0)
{
```
    digits++
    temp /= 10
}
    }

```cpp
    temp = n;
    while (temp != 0) {
        int digit = temp % 10;
        int power = 1;

        for (int i = 1; i <= digits; i++)
{
    power *= digit;
}

        sum += power;

temp /= 10;
    }

    if (sum == n)
{
    cout << "Armstrong Number";
}
else
{
    cout << "Not Armstrong Number";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q34. Print Armstrong numbers from 1 to n.
Problem Statement
Print Armstrong numbers from 1 to n.
Concept / Definition
DEFINITION
An Armstrong number is equal to the sum of its digits, where each digit is raised to the power equal to the
total number of digits. Example: 153 = 1³ + 5³ + 3³ = 153.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print all Armstrong numbers from 1 to n.

SAMPLE INPUT
500

SAMPLE OUTPUT
1 2 3 4 5 6 7 8 9 153 370 371 407

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int num = 1; num <= n; num++) {
        int temp = num, digits = 0, sum = 0;

        while (temp != 0)
{
```
    digits++
    temp /= 10
}

```cpp
        temp = num;
        while (temp != 0) {
            int digit = temp % 10;
            int power = 1;

            for (int i = 1; i <= digits; i++)
{
    power *= digit;
}

            sum += power;
            temp /= 10;
        }

        if (sum == num)
            cout << num << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q35. What is printed by the following code?

Problem Statement
Check whether a number is a perfect number.
Concept / Definition
DEFINITION
A perfect number is equal to the sum of its proper positive divisors, excluding the number itself. Example:
28 = 1 + 2 + 4 + 7 + 14, so 28 is perfect.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Perfect Number or Not Perfect Number.

SAMPLE INPUT
28

SAMPLE OUTPUT
Perfect Number

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    cout << "Enter a number : ";
    cin >> n;

    for (int i = 1; i < n; i++)
        if (n % i == 0)
            sum += i;

    if (sum == n)
{
    cout << "Perfect Number";

}
else
{
    cout << "Not Perfect Number";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q36. Print perfect numbers from 1 to n.
Problem Statement
Print perfect numbers from 1 to n.
Concept / Definition
DEFINITION
A perfect number is equal to the sum of its proper positive divisors. Examples: 6 = 1 + 2 + 3 and 28 = 1 + 2 + 4
+ 7 + 14.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print all perfect numbers from 1 to n.

SAMPLE INPUT
30

SAMPLE OUTPUT
6 28

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the value of n : ";
    cin >> n;

    for (int num = 1; num <= n; num++) {
        int sum = 0;

        for (int i = 1; i < num; i++)
            if (num % i == 0)
                sum += i;

        if (sum == num)
            cout << num << " ";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q37. Check whether a number is a strong number.
Problem Statement
Check whether a number is a strong number.
Concept / Definition
DEFINITION
A strong number is equal to the sum of the factorials of its digits. Example: 145 = 1! + 4! + 5! = 145.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Strong Number or Not Strong Number.

SAMPLE INPUT
145

SAMPLE OUTPUT
Strong Number

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, temp, sum = 0;
    cout << "Enter a number : ";
    cin >> n;

    temp = n;

    while (temp != 0) {
        int digit = temp % 10;
        int fact = 1;

        for (int i = 1; i <= digit; i++)
{
    fact *= i;
}

        sum += fact;
        temp /= 10;
    }

    if (sum == n)
{
    cout << "Strong Number";
}
else
{
    cout << "Not Strong Number";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────

### Q38. Print all factors of a number.
Problem Statement
Print all factors of a number.
INPUT FORMAT OUTPUT FORMAT
One integer. Print all factors of the number.

SAMPLE INPUT
24

SAMPLE OUTPUT
Factors = 1 2 3 4 6 8 12 24

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;

    cout << "Factors = ";
    for (int i = 1; i <= n; i++)
        if (n % i == 0)
            cout << i << " ";

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q39. Find the sum of factors of a number.
Problem Statement

Find the sum of factors of a number.
INPUT FORMAT OUTPUT FORMAT
One integer. Print the sum of all factors.

SAMPLE INPUT
12

SAMPLE OUTPUT
Sum of factors = 28

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    cout << "Enter a number : ";
    cin >> n;

    for (int i = 1; i <= n; i++)
        if (n % i == 0)
            sum += i;

    cout << "Sum of factors = " << sum;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q40. Check whether a number is automorphic.
Problem Statement
Check whether a number is automorphic.
Concept / Definition

DEFINITION
An automorphic number is a number whose square ends with the number itself. Example: 25² = 625, and
625 ends with 25.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Automorphic Number or Not Automorphic Number.

SAMPLE INPUT
25

SAMPLE OUTPUT
Automorphic Number

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, square, temp, divisor = 1;
    cout << "Enter a number : ";
    cin >> n;

    square = n * n;
    temp = n;

    while (temp != 0)
{
```
    divisor *= 10
    temp /= 10
}

```cpp
    if (square % divisor == n)
{

cout << "Automorphic Number";
}
else
{
    cout << "Not Automorphic Number";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q41. Check whether a number is a neon number.
Problem Statement
Check whether a number is a neon number.
Concept / Definition
DEFINITION
A neon number is a number for which the sum of the digits of its square equals the original number.
Example: 9² = 81 and 8 + 1 = 9.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Neon Number or Not Neon Number.

SAMPLE INPUT
9

SAMPLE OUTPUT
Neon Number

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, square, sum = 0;
    cout << "Enter a number : ";
    cin >> n;

    square = n * n;

    while (square != 0)
{
```
    sum += square % 10
    square /= 10
}

```cpp
    if (sum == n)
{
    cout << "Neon Number";
}
else
{
    cout << "Not Neon Number";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q42. Convert a decimal number to binary.
Problem Statement
Convert a decimal number to binary.
INPUT FORMAT OUTPUT FORMAT
One non-negative decimal integer. Print its binary representation.

SAMPLE INPUT
10

SAMPLE OUTPUT
Binary = 1010

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, binary = 0, place = 1;
    cout << "Enter a decimal number : ";
    cin >> n;

    while (n > 0)
{
```
    int bit = n % 2
    binary += bit * place
    place *= 10
    n /= 2
}

```cpp
    cout << "Binary = " << binary;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q43. Convert a binary number to decimal.
Problem Statement
Convert a binary number to decimal.
INPUT FORMAT OUTPUT FORMAT
One binary integer. Print its decimal equivalent.

SAMPLE INPUT
1010

SAMPLE OUTPUT
Decimal = 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int binary, decimal = 0, power = 1;
    cout << "Enter a binary number : ";
    cin >> binary;

    while (binary != 0)
{
```
    int digit = binary % 10
    decimal += digit * power
    power *= 2
    binary /= 10
}

```cpp
    cout << "Decimal = " << decimal;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q44. Convert a decimal number to octal.
Problem Statement
Convert a decimal number to octal.
INPUT FORMAT OUTPUT FORMAT
One non-negative decimal integer. Print its octal representation.

SAMPLE INPUT

25

SAMPLE OUTPUT
Octal = 31

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, octal = 0, place = 1;
    cout << "Enter a decimal number : ";
    cin >> n;

    while (n > 0)
{
```
    int digit = n % 8
    octal += digit * place
    place *= 10
    n /= 8
}

```cpp
    cout << "Octal = " << octal;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q45. Swap two numbers without using a third variable.
Problem Statement
Swap two numbers without using a third variable.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print the values after swapping without using a third variable.

SAMPLE INPUT
10 20

SAMPLE OUTPUT
After swapping : 20 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cout << "Enter two numbers : ";
    cin >> a >> b;

    a = a + b;
    b = a - b;
    a = a - b;

    cout << "After swapping : " << a << " " << b;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q46. Print the day name for a day number using switch.
Problem Statement
Print the day name for a day number using switch.
INPUT FORMAT OUTPUT FORMAT
An integer from 1 to 7. Print the corresponding day name.

SAMPLE INPUT

3

SAMPLE OUTPUT
Wednesday

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int day;
    cout << "Enter day number (1-7) : ";
    cin >> day;

    switch (day) {
        case 1: cout << "Monday"; break;
        case 2: cout << "Tuesday"; break;
        case 3: cout << "Wednesday"; break;
        case 4: cout << "Thursday"; break;
        case 5: cout << "Friday"; break;
        case 6: cout << "Saturday"; break;
        case 7: cout << "Sunday"; break;
        default: cout << "Invalid day";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q47. Display grade using switch.
Problem Statement
Display grade using switch.
INPUT FORMAT OUTPUT FORMAT
Marks as an integer. Print the grade.

SAMPLE INPUT
85

SAMPLE OUTPUT
Grade B

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int marks;
    cout << "Enter marks : ";
    cin >> marks;

    switch (marks / 10) {
```
        case 10:
```cpp
        case 9: cout << "Grade A"; break;
        case 8: cout << "Grade B"; break;
        case 7: cout << "Grade C"; break;
        case 6: cout << "Grade D"; break;
```
        default:
```cpp
            if (marks >= 0)
{
    cout << "Grade F";
}
else
{
    cout << "Invalid marks";
}
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────

### Q48. Calculate area using a switch-based menu.
Problem Statement
Calculate area using a switch-based menu.
INPUT FORMAT OUTPUT FORMAT
A menu choice followed by the required dimensions. Print the selected shape's area.

SAMPLE INPUT
2
5

SAMPLE OUTPUT
Area = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int choice;
    double a, b;

    cout << "1. Rectangle" << endl;
    cout << "2. Square" << endl;
    cout << "3. Circle" << endl;
    cout << "Enter your choice : ";
    cin >> choice;

    switch (choice) {
```
        case 1:
```cpp
            cout << "Enter length and breadth : ";
            cin >> a >> b;
            cout << "Area = " << a * b;
            break;
```

case 2:
```cpp
            cout << "Enter side : ";
            cin >> a;
            cout << "Area = " << a * a;
            break;
```
        case 3:
```cpp
            cout << "Enter radius : ";
            cin >> a;
            cout << "Area = " << 3.14159 * a * a;
            break;
```
        default:
```cpp
            cout << "Invalid choice";
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q49. Check positive, negative or zero using switch.
Problem Statement
Check positive, negative or zero using switch.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Positive, Negative, or Zero.

SAMPLE INPUT
-7

SAMPLE OUTPUT
Negative

#### C++ Solution
```cpp
#include <iostream>

using namespace std;

int main() {
    int n, sign;
    cout << "Enter a number : ";
    cin >> n;

    sign = (n > 0) - (n < 0);

    switch (sign) {
        case 1: cout << "Positive"; break;
        case -1: cout << "Negative"; break;
        case 0: cout << "Zero"; break;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q50. Check whether a character is a digit, alphabet or special character.
Problem Statement
Check whether a character is a digit, alphabet or special character.
INPUT FORMAT OUTPUT FORMAT
One character. Print Alphabet, Digit, or Special Character.

SAMPLE INPUT
7

SAMPLE OUTPUT
Digit

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Enter a character : ";
    cin >> ch;
```

    if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z'))
```cpp
        cout << "Alphabet";
    else if (ch >= '0' && ch <= '9')
{
    cout << "Digit";
}
else
{
    cout << "Special Character";
}

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q51. Find the LCM of two numbers.
Problem Statement
Find the LCM of two numbers.
Concept / Definition
DEFINITION
The LCM (Least Common Multiple) is the smallest positive integer that is exactly divisible by both given
numbers. Example: LCM(12, 18) = 36.
INPUT FORMAT OUTPUT FORMAT
Two positive integers. Print their LCM.

SAMPLE INPUT

12 18

SAMPLE OUTPUT
LCM = 36

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b, maxValue;
    cout << "Enter two numbers : ";
    cin >> a >> b;

    maxValue = (a > b) ? a : b;

    while (true)
{
    if (maxValue % a == 0 && maxValue % b == 0)
```
            break
    maxValue++
}

```cpp
    cout << "LCM = " << maxValue;
    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q52. Find the nth Fibonacci number.
Problem Statement
Find the nth Fibonacci number.
Concept / Definition
DEFINITION

In the Fibonacci sequence, F(0) = 0 and F(1) = 1. Every later term is the sum of the previous two terms.
INPUT FORMAT OUTPUT FORMAT
A non-negative integer n. Print the nth Fibonacci number, with F(0)=0.

SAMPLE INPUT
7

SAMPLE OUTPUT
Fibonacci = 13

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    long long a = 0, b = 1;

    cout << "Enter the value of n : ";
    cin >> n;

    if (n == 0) {
        cout << "Fibonacci = 0";
        return 0;
    }

    for (int i = 1; i < n; i++) {
        long long c = a + b;
        a = b;
        b = c;
    }

    cout << "Fibonacci = " << b;
    return 0;

}
```
────────────────────────────────────────────────────────────────────────
### Q53. Print Pascal triangle.
Problem Statement
Print Pascal triangle.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print Pascal triangle.

SAMPLE INPUT
5

SAMPLE OUTPUT
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

    for (int i = 0; i < n; i++) {
        long long value = 1;

        for (int space = 0; space < n - i - 1; space++)

{
    cout << " ";
}

        for (int j = 0; j <= i; j++) {
            cout << value << " ";
            value = value * (i - j) / (j + 1);
        }

        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q54. Print an inverted star triangle.
Problem Statement
Print an inverted star triangle.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print an inverted star triangle.

SAMPLE INPUT
4

SAMPLE OUTPUT
* * * *
* * *
* *
*

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= i; j++)
{
    cout << "* ";
}
        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q55. Print a centered star pyramid.
Problem Statement
Print a centered star pyramid.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print a centered star pyramid.

SAMPLE INPUT
4

SAMPLE OUTPUT
   *
  ***
 *****
*******

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        for (int space = 1; space <= n - i; space++)
{
    cout << " ";
}

        for (int j = 1; j <= 2 * i - 1; j++)
{
    cout << "*";
}

        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────
### Q56. Print a number pyramid.
Problem Statement
Print a number pyramid.
INPUT FORMAT OUTPUT FORMAT
One integer n representing the number of rows. Print a number pyramid.

SAMPLE INPUT

4

SAMPLE OUTPUT
   1
  1 2
 1 2 3
1 2 3 4

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter the number of rows : ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        for (int space = 1; space <= n - i; space++)
{
    cout << " ";
}

        for (int j = 1; j <= i; j++)
{
    cout << j << " ";
}

        cout << endl;
    }

    return 0;
}
```
────────────────────────────────────────────────────────────────────────

> *(Duplicate of Coding Question 27 removed.)*

> *(Duplicate of Coding Question 28 removed.)*

> *(Duplicate of Coding Question 29 removed.)*

### Q60. Find the product of the first n natural numbers using a do-while loop.
Problem Statement
Read n and calculate 1 × 2 × 3 × ... × n using a do-while loop. For n = 0, the product is 1.

INPUT FORMAT OUTPUT FORMAT
One non-negative integer n. Print the product of the first n natural numbers.

SAMPLE INPUT
Enter the value of n : 5

SAMPLE OUTPUT
Product = 120

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int main() {
    int n, i = 1;
    long long product = 1;

    cout << "Enter the value of n : ";
    cin >> n;

    if (n == 0) {
        cout << "Product = 1";
        return 0;
    }
```

    do
{
```cpp
    product *= i;
    i++;
}
while (i <= n);

    cout << "Product = " << product;

    return 0;

}
```
