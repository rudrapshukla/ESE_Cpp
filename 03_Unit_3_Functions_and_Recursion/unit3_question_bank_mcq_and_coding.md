---
title: "Unit 3: Functions & Recursion — Question Bank (MCQs & Coding)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 3"
category: "question_bank"
language: "cpp"
source_file: "26IT101ESB__Unit_3_Question_Bank_MCQ_and Coding.pdf"
pages: 78
extraction_method: "native_pypdf"
topics:
  - functions
  - call-by-value
  - call-by-reference
  - recursion
  - function-overloading
---

# Unit 3: Functions & Recursion — Question Bank (MCQs & Coding)

> **Source:** `26IT101ESB__Unit_3_Question_Bank_MCQ_and Coding.pdf` | **Pages:** 78

Programming for Problem Solving(26IT101ESB)
QUESTION BANK
UNIT 3

TOTAL 100 Questions

## SECTION A — 40 MCQs
Choose the correct option. Output-based questions contain properly spaced multiline C++ code.
### Q1. What is the output of the following program?
```cpp
int add(int a,int b) {
    return a+b;
}
int main() {
    cout << add(4,6);
}
```

A) 8 B) 10
C) 12 D) 14
**Answer:** B)
Explanation: add(4,6) returns 4 + 6 = 10, which main prints.
### Q2. What is the output of the following program?
```cpp
void change(int x) {
    x=20;
}
int main() {

int n=10;
    change(n);
    cout<<n;
}
```

A) 10 B) 20
C) 0 D) Error
**Answer:** A)
Explanation: change(int x) receives a copy of n (call by value). Setting x=20 changes only the copy, so n is
still 10.
### Q3. What is the output of the following program?
```cpp
void change(int &x) {
    x=20;
}
int main() {
    int n=10;
    change(n);
    cout<<n;
}
```

A) 10 B) 20
C) 30 D) Error
**Answer:** B)
Explanation: int &x is a reference (alias) to n, so x=20 changes n itself. n becomes 20.
### Q4. What is the output of the following program?
```cpp
int square(int n) {
    return n*n;
}
int main() {
    cout<<square(5);
}
```

A) 10 B) 15
C) 25 D) 30
**Answer:** C)
Explanation: square(5) returns 5 * 5 = 25.
### Q5. What is the output of the following program?
void show() {
```cpp
    cout<<"Hi ";
}
int main() {
    show();
    show();
}
```

A) Hi B) Hi Hi
C) HiHiHi D) Error
**Answer:** B)
Explanation: show() prints "Hi " every time it is called. It is called twice, so the output is Hi Hi.
### Q6. What is the output of the following program?
int f() {
```cpp
    int x=7;
    return x;
}
int main() {
    cout<<f()+3;
}
```

A) 7 B) 10
C) 3 D) 21
**Answer:** B)
Explanation: f() returns 7, and the expression f()+3 evaluates to 7 + 3 = 10.

### Q7. What is the output of the following program?
```cpp
int main() {
    int x=5;
    {
        int x=10;
        cout<<x<<" ";
    }
    cout<<x;
}
```

A) 5 10 B) 10 5
C) 10 10 D) 5 5
**Answer:** B)
Explanation: The inner x=10 hides (shadows) the outer x=5 only inside the braces. The inner block prints
10; after it ends, the outer x (5) is printed.
### Q8. What is the output of the following program?
void show() {
```cpp
    int x=15;
    cout<<x<<" ";
}
int main() {
    show();
    show();
}
```

A) 15 B) 15 15
C) 30 D) Error
**Answer:** B)
Explanation: x is an ordinary local variable. It is created and initialised to 15 on every call, so both calls
print 15.

### Q9. What is the output of the following program?
```cpp
int x=10;
void show() {
    cout<<x;
}
int main() {
    show();
}
```

A) 0 B) 10
C) Error D) 20
**Answer:** B)
Explanation: show() has no local x, so it uses the global x, which is 10.
### Q10. What is the output of the following program?
```cpp
int x=10;
void show() {
    int x=20;
    cout<<x;
}
int main() {
    show();
}
```

A) 10 B) 20
C) 30 D) Error
**Answer:** B)
Explanation: The local x=20 hides the global x=10 inside show(), so 20 is printed.
### Q11. What is the output of the following program?
void count() {
```cpp
    static int x=1;
    cout<<x<<" ";
    x++;

}
int main() {
    count();
    count();
    count();
}
```

A) 1 1 1 B) 1 2 3
C) 2 3 4 D) 3 3 3
**Answer:** B)
Explanation: A static local variable is initialised only once and keeps its value between calls. The calls print
1, then 2, then 3.
### Q12. What is the output of the following program?
void count() {
```cpp
    int x=1;
    cout<<x<<" ";
    x++;
}
int main() {
    count();
    count();
    count();
}
```

A) 1 1 1 B) 1 2 3
C) 2 2 2 D) 0 0 0
**Answer:** A)
Explanation: An ordinary local x is recreated and set to 1 on every call, so x++ is lost when the function
ends. Each call prints 1.
### Q13. What is the output of the following program?
```cpp
int sum(int a,int b) {
    return a+b;

}
int main() {
    cout<<sum(2,3)*2;
}
```

A) 5 B) 6
C) 10 D) 12
**Answer:** C)
Explanation: sum(2,3) returns 5, then 5*2 = 10.
### Q14. What is the output of the following program?
```cpp
void swapV(int a,int b) {
    int t=a;
    a=b;
    b=t;
}
int main() {
    int x=3,y=7;
    swapV(x,y);
    cout<<x<<" "<<y;
}
```

A) 7 3 B) 3 7
C) 10 10 D) 7 7
**Answer:** B)
Explanation: swapV uses call by value, so it swaps only its own copies a and b. The original x and y stay 3
and 7.
### Q15. What is the output of the following program?
```cpp
void swapR(int &a,int &b) {
    int t=a;
    a=b;
    b=t;
}

int main() {
    int x=3,y=7;
    swapR(x,y);
    cout<<x<<" "<<y;
}
```

A) 7 3 B) 3 7
C) 10 10 D) Error
**Answer:** A)
Explanation: swapR takes references, so swapping a and b swaps the original x and y. The output is 7 3.
### Q16. What is the output of the following program?
```cpp
int total(int a[],int n) {
    int s=0;
    for (int i=0;i<n;i++)
    {
        s+=a[i];
    }
    return s;
}
int main() {
    int a[]= {
```
        2,4,6
    }
```cpp
    ;
    cout<<total(a,3);
}
```

A) 6 B) 10
C) 12 D) 14
**Answer:** C)
Explanation: total() adds all 3 elements: 2 + 4 + 6 = 12.

### Q17. What is the output of the following program?
```cpp
void change(int a[]) {
    a[1]=50;
}
int main() {
    int a[]= {
```
        10,20,30
    }
```cpp
    ;
    change(a);
    cout<<a[0]<<" "<<a[1]<<" "<<a[2];
}
```

A) 10 20 30 B) 50 20 30
C) 10 50 30 D) 10 20 50
**Answer:** C)
Explanation: An array parameter receives the address of the first element, so the function works on the
original array. a[1] becomes 50, giving 10 50 30.
### Q18. What is the output of the following program?
```cpp
void inc(int &x) {
    x=x+5;
}
int main() {
    int n=10;
    inc(n);
    inc(n);
    cout<<n;
}
```

A) 10 B) 15
C) 20 D) 25
**Answer:** C)
Explanation: inc() uses a reference, so each call adds 5 to the original n. Two calls: 10 + 5 + 5 = 20.

### Q19. What is the output of the following program?
```cpp
int f(int n) {
    n=n+10;
    return n;
}
int main() {
    int n=5;
    cout<<f(n)<<" "<<n;
}
```

A) 15 15 B) 15 5
C) 5 15 D) 5 5
**Answer:** B)
Explanation: f(int n) works on a copy. It returns 5 + 10 = 15, but the original n in main remains 5. Output:
15 5.
### Q20. What is the output of the following program?
```cpp
int first(int a[]) {
    return a[0];
}
int main() {
    int a[]= {
```
        8,3,5
    }
```cpp
    ;
    cout<<first(a);
}
```

A) 3 B) 5
C) 8 D) 16
**Answer:** C)
Explanation: first() returns a[0], which is 8.

### Q21. What is the output of the following program?
```cpp
int fun(int x) {
    return x*2;
}
int main() {
    cout<<fun(3)+fun(4);
}
```

A) 7 B) 10
C) 12 D) 14
**Answer:** D)
Explanation: fun(3) = 6 and fun(4) = 8, so the result is 6 + 8 = 14.
### Q22. What is the output of the following program?
```cpp
int x=5;
void show() {
    int x=10;
    cout<<x;
}
int main() {
    show();
    cout<<" "<<x;
}
```

A) 5 10 B) 10 5
C) 10 10 D) 5 5
**Answer:** B)
Explanation: show() prints its own local x (10). Then main prints the global x (5) after a space. Output: 10
5.
### Q23. What is the output of the following program?
void test() {
```cpp
    int x=20;
    {

int x=30;
        cout<<x<<" ";
    }
    cout<<x;
}
int main() {
    test();
}
```

A) 20 30 B) 30 20
C) 30 30 D) 20 20
**Answer:** B)
Explanation: The inner block prints its own x (30) followed by a space. After the block ends, the function's
x (20) is printed. Output: 30 20.
### Q24. What is the output of the following program?
```cpp
void addOne(int &x) {
    x++;
}
int main() {
    int a=4;
    addOne(a);
    cout<<a;
}
```

A) 3 B) 4
C) 5 D) 6
**Answer:** C)
Explanation: addOne(int &x) does x++ on the original variable through the reference, so 4 becomes 5.
### Q25. What is the output of the following program?
```cpp
void set(int &a,int &b) {
    a=100;
    b=200;

}
int main() {
    int x=1,y=2;
    set(x,y);
    cout<<x<<" "<<y;
}
```

A) 1 2 B) 100 200
C) 200 100 D) 3 300
**Answer:** B)
Explanation: Both parameters are references, so set() changes the originals: x becomes 100 and y becomes
200.
### Q26. What is the output of the following program?
```cpp
int calc(int a,int b=5) {
    return a+b;
}
int main() {
    cout<<calc(10);
}
```

A) 5 B) 10
C) 15 D) Error
**Answer:** C)
Explanation: b has the default value 5. calc(10) uses it, so the result is 10 + 5 = 15.
### Q27. What is the output of the following program?
```cpp
int main() {
    int a=10;
    {
        a=20;
        int b=30;
        cout<<a<<" "<<b;
    }

cout<<" "<<a;
}
```

A) 10 30 10 B) 20 30 20
C) 20 30 10 D) 30 20 20
**Answer:** B)
Explanation: The inner block does not declare a new a; it modifies the outer a to 20. Inside the block it
prints 20 30, and after the block a is still 20. Output: 20 30 20.
### Q28. What is the output of the following program?
void show() {
```cpp
    static int x=2;
    x*=2;
    cout<<x<<" ";
}
int main() {
    show();
    show();
    show();
}
```

A) 2 2 2 B) 4 8 16
C) 2 4 8 D) 4 4 4
**Answer:** B)
Explanation: A static x starts at 2 and keeps its value between calls. It doubles each time: 4, 8, 16.
### Q29. What is the output of the following program?
```cpp
int arraySum(int a[],int n) {
    return a[0]+a[n-1];
}
int main() {
    int a[]= {
```
        5,10,15,20
    }

```cpp
;
    cout<<arraySum(a,4);
}
```

A) 20 B) 25
C) 30 D) 40
**Answer:** B)
Explanation: arraySum returns a[0] + a[n-1] = 5 + 20 = 25. (Correct option is B.)
### Q30. What is the output of the following program?
```cpp
void display(int a[],int n) {
    for (int i=0;i<n;i++)
    {
        cout<<a[i]<<" ";
    }
}
int main() {
    int a[]= {
```
        1,2,3
    }
```cpp
    ;
    display(a,3);
}
```

A) 1 2 B) 1 2 3
C) 0 1 2 D) 3 2 1
**Answer:** B)
Explanation: display() loops from index 0 to n-1 and prints every element: 1 2 3.
### Q31. Which statement best describes modular programming?
A) Writing one very long main function B) Dividing a program into smaller reusable functions
C) Avoiding functions D) Using only global variables
**Answer:** B)

Explanation: Modular programming means dividing a large program into smaller, reusable functions.
### Q32. Which is a correct function prototype?
A) int add(int, int); B) add int(int,int);
C) function add(int,int); D) int add(int,int)
**Answer:** A)
Explanation: A prototype gives the return type, name and parameter types and ends with a semicolon: int
add(int, int); Option D is missing the semicolon.
### Q33. Which technique allows a function to modify the original variable using a reference variable?
A) Call by value B) Call by reference
C) Call by name D) Call by constant
**Answer:** B)
Explanation: In call by reference the function receives an alias of the original variable, so it can modify it.
### Q34. Which scope is limited to the block enclosed by braces?
A) Global scope B) Block scope
C) File scope only D) Program scope
**Answer:** B)
Explanation: Block scope: a variable declared inside { } is visible only within that block.
### Q35. A variable declared outside all functions generally has which scope?
A) Block scope B) Global scope
C) Loop scope D) Parameter scope
**Answer:** B)
Explanation: A variable declared outside all functions has global scope and is visible to the functions after
it.
### Q36. Which storage class allows a local variable to retain its value between function calls?
A) auto B) register
C) static D) extern
**Answer:** C)
Explanation: The static storage class makes a local variable keep its value between function calls.

### Q37. Which storage class refers to a variable defined elsewhere?
A) extern B) static
C) auto D) register
**Answer:** A)
Explanation: extern declares a variable that is defined elsewhere (another place in the file or another file).
### Q38. What is the main purpose of a base case in recursion?
A) To start a loop B) To stop recursive calls
C) To create a global variable D) To pass an array
**Answer:** B)
Explanation: The base case stops the recursion. Without it the function would keep calling itself forever
and cause a stack overflow.
### Q39. When an array is passed to a function, the function normally receives what?
A) A complete copied array B) Access to the array elements through the array parameter
C) Only the first element D) Only the array size
**Answer:** B)
Explanation: An array is not copied when passed. The function receives the address of the first element
and accesses the original elements through it.
### Q40. What is the main purpose of a function prototype?
A) To execute the function B) To tell the compiler the function name, return type and parameters before use
C) To create an array D) To make a variable static
**Answer:** B)
Explanation: A function prototype tells the compiler the function's name, return type and parameters
before the function is used.
MCQ Answer Key
### Q1. B 2. A 3. B 4. C 5. B
### Q6. B 7. B 8. B 9. B 10. B
### Q11. B 12. A 13. C 14. B 15. A
### Q16. C 17. C 18. C 19. B 20. C

### Q21. D 22. B 23. B 24. C 25. B
### Q26. C 27. B 28. B 29. B 30. B
### Q31. B 32. A 33. B 34. B 35. B
### Q36. C 37. A 38. B 39. B 40. B

## SECTION B — 60 PROGRAMMING QUESTIONS WITH SOLUTIONS
Each question has a proper problem statement, input format, output format, sample test case and
complete multiline C++ solution. No user-defined functions are used.
### Q1. Display a welcome message using a function
Problem Statement
Write a function display() that prints a welcome message. Call it from main().
INPUT FORMAT OUTPUT FORMAT
No input. Print the welcome message.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Welcome to C++ Functions

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void display()  {
    cout << "Welcome to C++ Functions";
}
int main()  {
    display();
    return 0;
}
```

### Q2. Add two integers using a function
Problem Statement
Write a function add() that receives two integers and returns their sum.
INPUT FORMAT OUTPUT FORMAT
Two integers a and b. Print the sum.
SAMPLE INPUT
Enter two numbers : 12 8

SAMPLE OUTPUT
Sum = 20

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int add(int a, int b)  {
    return a + b;
}
int main()  {
    int a, b;
    cout << "Enter two numbers : ";
    cin >> a >> b;
    cout << "Sum = " << add(a, b);
    return 0;
}
```

### Q3. Find the square of a number
Problem Statement
Write a function square() that returns the square of an integer.
INPUT FORMAT OUTPUT FORMAT
One integer. Print its square.
SAMPLE INPUT
Enter a number : 7

SAMPLE OUTPUT
Square = 49

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int square(int n)  {
    return n * n;
}
int main()  {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    cout << "Square = " << square(n);

return 0;
}
```

### Q4. Find the larger of two numbers using a function
Problem Statement
Write a function largest() that returns the larger of two integers.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print the larger value.
SAMPLE INPUT
Enter two numbers : 18 25

SAMPLE OUTPUT
Largest = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int largest(int a, int b)  {
    if (a > b)
    {
        return a;
    }
    return b;
}
int main()  {
    int a, b;
    cout << "Enter two numbers : ";
    cin >> a >> b;
    cout << "Largest = " << largest(a, b);
    return 0;
}
```

### Q5. Check even or odd using a function
Problem Statement
Write a function isEven() that returns true when a number is even.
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
bool isEven(int n)  {
    return n % 2 == 0;
}
int main()  {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    if (isEven(n)
    {
        ) cout << "Even";
    }
    else cout << "Odd";
    return 0;
}
```

### Q6. Find the cube using a function
Problem Statement
Write a function cube() that returns the cube of a number.
INPUT FORMAT OUTPUT FORMAT
One integer. Print the cube.
SAMPLE INPUT
Enter a number : 4

SAMPLE OUTPUT
Cube = 64

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int cube(int n)  {
    return n * n * n;
}
int main()  {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    cout << "Cube = " << cube(n);
    return 0;
}
```

### Q7. Calculate simple interest using a function
Problem Statement
Write a function simpleInterest() to calculate SI = PRT/100.
INPUT FORMAT OUTPUT FORMAT
Principal, rate and time. Print simple interest.
SAMPLE INPUT
Enter P, R and T : 10000 5 2

SAMPLE OUTPUT
Simple Interest = 1000

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
double simpleInterest(double p, double r, double t)  {
    return (p * r * t) / 100;
}
int main()  {
    double p, r, t;
    cout << "Enter P, R and T : ";
    cin >> p >> r >> t;
    cout << "Simple Interest = " << simpleInterest(p, r, t);
    return 0;
}
```

### Q8. Find the area of a circle using a function
Problem Statement
Write a function area() to calculate the area of a circle. Use pi = 3.14.
INPUT FORMAT OUTPUT FORMAT
Radius. Print area.
SAMPLE INPUT
Enter radius : 5

SAMPLE OUTPUT
Area = 78.5

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
double area(double r)  {
    return 3.14 * r * r;
}
int main()  {
    double r;
    cout << "Enter radius : ";
    cin >> r;
    cout << "Area = " << area(r);
    return 0;
}
```

### Q9. Create a calculator using separate functions
Problem Statement
Write separate functions for addition, subtraction, multiplication and division.
INPUT FORMAT OUTPUT FORMAT
Two numbers and an operator. Print the selected result.

SAMPLE INPUT
Enter two numbers : 12 8
Enter operator : *

SAMPLE OUTPUT
Result = 96

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int add(int a, int b)
{
    return a + b;
}

int sub(int a, int b)
{
    return a - b;
}

int mul(int a, int b)
{
    return a * b;
}

double divi(int a, int b)
{
    return (double)a / b;
}

int main()
{
    int a, b;
    char op;

cout << "Enter two numbers : ";
    cin >> a >> b;

    cout << "Enter operator : ";
    cin >> op;

    switch (op)
    {
```
        case '+':
```cpp
            cout << "Result = " << add(a, b);
            break;
```

        case '-':
```cpp
            cout << "Result = " << sub(a, b);
            break;
```

        case '*':
```cpp
            cout << "Result = " << mul(a, b);
            break;
```

        case '/':
```cpp
            if (b == 0)
            {
                cout << "Division by zero is not allowed";
            }
            else
            {
                cout << "Result = " << divi(a, b);
            }
            break;
```

        default:
```cpp
            cout << "Invalid operator";
    }

return 0;
}
```

### Q10. Find the maximum of three numbers using a function
Problem Statement
Write a function max3() that returns the largest of three integers.
INPUT FORMAT OUTPUT FORMAT
Three integers. Print the maximum.
SAMPLE INPUT
Enter three numbers : 12 35 20

SAMPLE OUTPUT
Maximum = 35

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int max3(int a,int b,int c) {
    int m=a;
    if (b>m)
    {
        m=b;
    }
    if (c>m)
    {
        m=c;
    }
    return m;
}
int main() {
    int a,b,c;
    cout << "Enter three numbers : ";
    cin >> a >> b >> c;

cout << "Maximum = " << max3(a,b,c);
    return 0;
}
```

### Q11. Find factorial using recursion
Problem Statement
Write a recursive function factorial() to calculate n!.
INPUT FORMAT OUTPUT FORMAT
One non-negative integer n. Print factorial.
SAMPLE INPUT
Enter a number : 5

SAMPLE OUTPUT
Factorial = 120

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
long long factorial(int n) {
    if (n==0)
    {
        return 1;
    }
    return n*factorial(n-1);
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"Factorial = "<<factorial(n);
    return 0;
}
```

### Q12. Find sum from 1 to n using recursion
Problem Statement
Write a recursive function sum() to calculate 1+2+...+n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print sum.
SAMPLE INPUT
Enter n : 5

SAMPLE OUTPUT
Sum = 15

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int sum(int n) {
    if (n==0)
    {
        return 0;
    }
    return n+sum(n-1);
}
int main() {
    int n;
    cout<<"Enter n : ";
    cin>>n;
    cout<<"Sum = "<<sum(n);
    return 0;
}
```

### Q13. Calculate power using recursion
Problem Statement

Write a recursive function power() to calculate x raised to a non-negative exponent n.
INPUT FORMAT OUTPUT FORMAT
Base x and exponent n. Print power.
SAMPLE INPUT
Enter base and exponent : 2 5

SAMPLE OUTPUT
Power = 32

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
long long power(int x,int n) {
    if (n==0)
    {
        return 1;
    }
    return x*power(x,n-1);
}
int main() {
    int x,n;
    cout<<"Enter base and exponent : ";
    cin>>x>>n;
    cout<<"Power = "<<power(x,n);
    return 0;
}
```

### Q14. Find the nth Fibonacci term using recursion
Problem Statement
Write a recursive function fibonacci() that returns the nth Fibonacci term, using F(0)=0 and F(1)=1.
INPUT FORMAT OUTPUT FORMAT

One integer n. Print nth term.
SAMPLE INPUT
Enter n : 7

SAMPLE OUTPUT
Fibonacci = 13

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int fibonacci(int n) {
    if (n<=1)
    {
        return n;
    }
    return fibonacci(n-1)+fibonacci(n-2);
}
int main() {
    int n;
    cout<<"Enter n : ";
    cin>>n;
    cout<<"Fibonacci = "<<fibonacci(n);
    return 0;
}
```

### Q15. Find sum of digits using recursion
Problem Statement
Write a recursive function digitSum() to find the sum of digits of a positive integer.
INPUT FORMAT OUTPUT FORMAT
One integer. Print digit sum.

SAMPLE INPUT
Enter a number : 1234

SAMPLE OUTPUT
Sum of digits = 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int digitSum(int n) {
    if (n==0)
    {
        return 0;
    }
    return n%10+digitSum(n/10);
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"Sum of digits = "<<digitSum(n);
    return 0;
}
```

### Q16. Print numbers from 1 to n using recursion
Problem Statement
Write a recursive function printNumbers() that prints numbers from 1 to n.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print 1 through n.
SAMPLE INPUT
Enter n : 5

SAMPLE OUTPUT
1 2 3 4 5

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void printNumbers(int n) {
    if (n==0)
    {
        return;
    }
    printNumbers(n-1);
    cout<<n<<" ";
}
int main() {
    int n;
    cout<<"Enter n : ";
    cin>>n;
    printNumbers(n);
    return 0;
}
```

### Q17. Find GCD using recursion
Problem Statement
Write a recursive function gcd() using the Euclidean algorithm.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print GCD.
SAMPLE INPUT
Enter two numbers : 24 18

SAMPLE OUTPUT
GCD = 6

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int gcd(int a,int b) {
    if (b==0)
    {
        return a;
    }
    return gcd(b,a%b);
}
int main() {
    int a,b;
    cout<<"Enter two numbers : ";
    cin>>a>>b;
    cout<<"GCD = "<<gcd(a,b);
    return 0;
}
```

### Q18. Reverse a number using recursion
Problem Statement
Write a recursive function reverseNumber() using an accumulator parameter to reverse a positive integer.
INPUT FORMAT OUTPUT FORMAT
One integer. Print reversed number.
SAMPLE INPUT
Enter a number : 1234

SAMPLE OUTPUT
Reverse = 4321

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int reverseNumber(int n,int rev=0) {
    if (n==0)
    {
        return rev;
    }
    return reverseNumber(n/10,rev*10+n%10);
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"Reverse = "<<reverseNumber(n);
    return 0;
}
```

### Q19. Use a function prototype before main()
Problem Statement
Declare a function prototype before main() and define the function after main() to find the double of a
number.
INPUT FORMAT OUTPUT FORMAT
One integer. Print double.
SAMPLE INPUT
Enter a number : 9

SAMPLE OUTPUT
Double = 18

#### C++ Solution
```cpp
#include <iostream>
using namespace std;

int twice(int);
int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    cout << "Double = " << twice(n);
    return 0;
}
int twice(int n) {
    return 2*n;
}
```

### Q20. Find absolute value using a function
Problem Statement
Write a function absoluteValue() that returns the absolute value of an integer.
INPUT FORMAT OUTPUT FORMAT
One integer. Print absolute value.
SAMPLE INPUT
Enter a number : -15

SAMPLE OUTPUT
Absolute = 15

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int absoluteValue(int n) {
    if (n<0)
    {
        return -n;
    }
    return n;

}
int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    cout << "Absolute = " << absoluteValue(n);
    return 0;
}
```

### Q21. Check positive, negative or zero using a function
Problem Statement
Write a function sign() that prints whether a number is Positive, Negative or Zero.
INPUT FORMAT OUTPUT FORMAT
One integer. Print its sign.
SAMPLE INPUT
Enter a number : -8

SAMPLE OUTPUT
Negative

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void sign(int n) {
    if (n>0)
    {
        cout << "Positive";
    }
    else if (n<0)
    {
        cout << "Negative";
    }

else cout << "Zero";
}
int main() {
    int n;
    cout << "Enter a number : ";
    cin >> n;
    sign(n);
    return 0;
}
```

### Q22. Find the larger value by returning from a function
Problem Statement
Write a function larger() that returns the larger of two decimal values.
INPUT FORMAT OUTPUT FORMAT
Two double values. Print larger value.
SAMPLE INPUT
Enter two values : 4.5 7.2

SAMPLE OUTPUT
Larger = 7.2

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
double larger(double a,double b) {
    return a>b?a:b;
}
int main() {
    double a,b;
    cout<<"Enter two values : ";
    cin>>a>>b;
    cout<<"Larger = "<<larger(a,b);

return 0;
}
```

### Q23. Pass an argument and return a result
Problem Statement
Write a function multiplyByFive() that receives an integer and returns five times the value.
INPUT FORMAT OUTPUT FORMAT
One integer. Print the returned result.
SAMPLE INPUT
Enter a number : 6

SAMPLE OUTPUT
Result = 30

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int multiplyByFive(int n) {
    return n*5;
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"Result = "<<multiplyByFive(n);
    return 0;
}
```

### Q24. Call the same function multiple times
Problem Statement

Write a function square() and call it for three input values.
INPUT FORMAT OUTPUT FORMAT
Three integers. Print each square.
SAMPLE INPUT
Enter three numbers : 2 4 6

SAMPLE OUTPUT
4 16 36

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int square(int n) {
    return n*n;
}
int main() {
    int a,b,c;
    cout<<"Enter three numbers : ";
    cin>>a>>b>>c;
    cout<<square(a)<<" "<<square(b)<<" "<<square(c);
    return 0;
}
```

### Q25. Demonstrate call by value
Problem Statement
Write a function that changes its parameter to 100. Show that the original variable is unchanged.
INPUT FORMAT OUTPUT FORMAT
One integer. Print original value after the function call.
SAMPLE INPUT
Enter a number : 25

SAMPLE OUTPUT
Original = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void change(int x) {
    x=100;
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    change(n);
    cout<<"Original = "<<n;
    return 0;
}
```

### Q26. Demonstrate call by value with two variables
Problem Statement
Write a function that attempts to swap two integers using call by value.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print values after the function call.
SAMPLE INPUT
Enter two numbers : 3 7

SAMPLE OUTPUT
After call = 3 7

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void swapValue(int a,int b) {
    int t=a;
    a=b;
    b=t;
}
int main() {
    int x,y;
    cout<<"Enter two numbers : ";
    cin>>x>>y;
    swapValue(x,y);
    cout<<"After call = "<<x<<" "<<y;
    return 0;
}
```

### Q27. Swap two variables using call by reference
Problem Statement
Write a function swapValue() using reference parameters to swap two integers.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print swapped values.
SAMPLE INPUT
Enter two numbers : 3 7

SAMPLE OUTPUT
After swap = 7 3

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void swapValue(int &a,int &b) {
    int t=a;

a=b;
    b=t;
}
int main() {
    int x,y;
    cout<<"Enter two numbers : ";
    cin>>x>>y;
    swapValue(x,y);
    cout<<"After swap = "<<x<<" "<<y;
    return 0;
}
```

### Q28. Increment a number using call by reference
Problem Statement
Write a function increment() that increases the original variable by 1.
INPUT FORMAT OUTPUT FORMAT
One integer. Print updated value.
SAMPLE INPUT
Enter a number : 9

SAMPLE OUTPUT
Updated = 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void increment(int &n) {
    n++;
}
int main() {
    int n;
    cout<<"Enter a number : ";

cin>>n;
    increment(n);
    cout<<"Updated = "<<n;
    return 0;
}
```

### Q29. Return quotient and remainder using reference parameters
Problem Statement
Write a function divide() that returns quotient and remainder through reference parameters.
INPUT FORMAT OUTPUT FORMAT
Dividend and divisor. Print quotient and remainder.
SAMPLE INPUT
Enter dividend and divisor : 17 5

SAMPLE OUTPUT
Quotient = 3
Remainder = 2

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void divide(int a,int b,int &q,int &r) {
    q=a/b;
    r=a%b;
}
int main() {
    int a,b,q,r;
    cout<<"Enter dividend and divisor : ";
    cin>>a>>b;
    divide(a,b,q,r);
    cout<<"Quotient = "<<q<<endl;
    cout<<"Remainder = "<<r;

return 0;
}
```

### Q30. Arrange two numbers in ascending order using references
Problem Statement
Write a function arrange() that places the smaller value in the first reference and larger in the second.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print arranged values.
SAMPLE INPUT
Enter two numbers : 25 10

SAMPLE OUTPUT
Ascending = 10 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void arrange(int &a,int &b) {
    if(a>b) {
        int t=a;
        a=b;
        b=t;
    }
}
int main() {
    int a,b;
    cout<<"Enter two numbers : ";
    cin>>a>>b;
    arrange(a,b);
    cout<<"Ascending = "<<a<<" "<<b;
    return 0;
}
```

### Q31. Find sum and average using reference parameters
Problem Statement
Write a function calculate() that returns sum and average through reference variables.
INPUT FORMAT OUTPUT FORMAT
Three integers. Print sum and average.
SAMPLE INPUT
Enter three numbers : 10 20 30

SAMPLE OUTPUT
Sum = 60
Average = 20

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void calculate(int a,int b,int c,int &sum,double &avg) {
    sum=a+b+c;
    avg=sum/3.0;
}
int main() {
    int a,b,c,sum;
    double avg;
    cout<<"Enter three numbers : ";
    cin>>a>>b>>c;
    calculate(a,b,c,sum,avg);
    cout<<"Sum = "<<sum<<endl;
    cout<<"Average = "<<avg;
    return 0;
}
```

### Q32. Count even and odd using reference parameters
Problem Statement
Write a function countEO() that counts even and odd values from 1 to n using reference parameters.
INPUT FORMAT OUTPUT FORMAT
One integer n. Print even and odd counts.
SAMPLE INPUT
Enter n : 7

SAMPLE OUTPUT
Even = 3
Odd = 4

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void countEO(int n,int &even,int &odd) {
    even=odd=0;
    for(int i=1;i<=n;i++) {
        if (i%2==0)
        {
            even++;
        }
        else odd++;
    }
}
int main() {
    int n,e,o;
    cout<<"Enter n : ";
    cin>>n;
    countEO(n,e,o);
    cout<<"Even = "<<e<<endl<<"Odd = "<<o;
    return 0;
}
```

### Q33. Find minimum and maximum using reference parameters
Problem Statement
Write a function minMax() that returns both minimum and maximum through reference parameters.
INPUT FORMAT OUTPUT FORMAT
Three integers. Print minimum and maximum.
SAMPLE INPUT
Enter three numbers : 8 3 12

SAMPLE OUTPUT
Minimum = 3
Maximum = 12

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void minMax(int a,int b,int c,int &mn,int &mx) {
    mn=mx=a;
    if (b<mn)
    {
        mn=b;
    }
    if (c<mn)
    {
        mn=c;
    }
    if (b>mx)
    {
        mx=b;
    }
    if (c>mx)
    {
        mx=c;

}
}
int main() {
    int a,b,c,mn,mx;
    cout<<"Enter three numbers : ";
    cin>>a>>b>>c;
    minMax(a,b,c,mn,mx);
    cout<<"Minimum = "<<mn<<endl<<"Maximum = "<<mx;
    return 0;
}
```

### Q34. Use a function with a character parameter
Problem Statement
Write a function isVowel() that checks whether a character is a vowel.
INPUT FORMAT OUTPUT FORMAT
One character. Print Vowel or Not Vowel.
SAMPLE INPUT
Enter a character : E

SAMPLE OUTPUT
Vowel

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
bool isVowel(char ch) {
    return ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u'||ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U';
}
int main() {
    char ch;
    cout<<"Enter a character : ";
    cin>>ch;

cout<<(isVowel(ch)?"Vowel":"Not Vowel");
    return 0;
}
```

### Q35. Demonstrate a function with no return value
Problem Statement
Write a void function that prints the multiplication table of a number.
INPUT FORMAT OUTPUT FORMAT
One integer. Print table from 1 to 5.
SAMPLE INPUT
Enter a number : 4

SAMPLE OUTPUT
4 x 1 = 4
4 x 2 = 8
4 x 3 = 12
4 x 4 = 16
4 x 5 = 20

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void table(int n) {
    for (int i=1;i<=5;i++)
    {
        cout<<n<<" x "<<i<<" = "<<n*i<<endl;
    }
}
int main() {
    int n;
    cout<<"Enter a number : ";
    cin>>n;

table(n);
    return 0;
}
```

### Q36. Use a function to validate a range
Problem Statement
Write a function validMarks() that checks whether marks are between 0 and 100.
INPUT FORMAT OUTPUT FORMAT
One integer. Print Valid or Invalid.
SAMPLE INPUT
Enter marks : 85

SAMPLE OUTPUT
Valid

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
bool validMarks(int m) {
    return m>=0 && m<=100;
}
int main() {
    int m;
    cout<<"Enter marks : ";
    cin>>m;
    cout<<(validMarks(m)?"Valid":"Invalid");
    return 0;
}
```

### Q37. Find the sum of two values returned by functions
Problem Statement

Write functions first() and second() that return fixed values and print their sum.
INPUT FORMAT OUTPUT FORMAT
No input. Print the sum.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Sum = 30

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int first() {
    return 10;
}
int second() {
    return 20;
}
int main() {
    cout<<"Sum = "<<first()+second();
    return 0;
}
```

### Q38. Pass an expression as a function argument
Problem Statement
Write a function doubleValue() and call it with an arithmetic expression.
INPUT FORMAT OUTPUT FORMAT
Two integers. Print twice the sum.
SAMPLE INPUT
Enter two numbers : 4 6

SAMPLE OUTPUT
Result = 20

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int doubleValue(int n) {
    return 2*n;
}
int main() {
    int a,b;
    cout<<"Enter two numbers : ";
    cin>>a>>b;
    cout<<"Result = "<<doubleValue(a+b);
    return 0;
}
```

### Q39. Read and display an array using a function
Problem Statement
Write a function display() that receives an array and its size and prints all elements.
INPUT FORMAT OUTPUT FORMAT
Size n followed by n integers. Print the array.
SAMPLE INPUT
Enter size : 5
Enter elements : 2 4 6 8 10

SAMPLE OUTPUT
Array = 2 4 6 8 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void display(int a[],int n) {
    for (int i=0;i<n;i++)
    {
        cout<<a[i]<<" ";
    }
}
int main() {
    int n;
    cout<<"Enter size : ";
    cin>>n;
    int a[100];
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Array = ";
    display(a,n);
    return 0;
}
```

### Q40. Find the sum of array elements using a function
Problem Statement
Write a function arraySum() to return the sum of all elements.
INPUT FORMAT OUTPUT FORMAT
Size n and n integers. Print sum.
SAMPLE INPUT
Enter size : 4
Enter elements : 5 10 15 20

SAMPLE OUTPUT
Sum = 50

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int arraySum(int a[],int n) {
    int s=0;
    for (int i=0;i<n;i++)
    {
        s+=a[i];
    }
    return s;
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Sum = "<<arraySum(a,n);
    return 0;
}
```

### Q41. Find the average of array elements using a function
Problem Statement
Write a function average() that returns the average of array elements.
INPUT FORMAT OUTPUT FORMAT
Size n and n integers. Print average.

SAMPLE INPUT
Enter size : 4
Enter elements : 10 20 30 40

SAMPLE OUTPUT
Average = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
double average(int a[],int n) {
    int s=0;
    for (int i=0;i<n;i++)
    {
        s+=a[i];
    }
    return (double)s/n;
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Average = "<<average(a,n);
    return 0;
}
```

### Q42. Find the largest array element using a function
Problem Statement

Write a function largest() to return the largest element of an array.
INPUT FORMAT OUTPUT FORMAT
Size n and n integers. Print largest.
SAMPLE INPUT
Enter size : 5
Enter elements : 8 3 12 6 9

SAMPLE OUTPUT
Largest = 12

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int largest(int a[],int n) {
    int m=a[0];
    for (int i=1;i<n;i++)
    {
        if(a[i]>m)m=a[i];
    }
    return m;
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Largest = "<<largest(a,n);
    return 0;
}
```

### Q43. Find the smallest array element using a function
Problem Statement
Write a function smallest() to return the smallest element.
INPUT FORMAT OUTPUT FORMAT
Size n and n integers. Print smallest.
SAMPLE INPUT
Enter size : 5
Enter elements : 8 3 12 6 9

SAMPLE OUTPUT
Smallest = 3

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int smallest(int a[],int n) {
    int m=a[0];
    for (int i=1;i<n;i++)
    {
        if(a[i]<m)m=a[i];
    }
    return m;
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }

cout<<"Smallest = "<<smallest(a,n);
    return 0;
}
```

### Q44. Linear search using a function
Problem Statement
Write a function search() to find the position of a key in an array.
INPUT FORMAT OUTPUT FORMAT
Size, array elements and key. Print position or Not Found.
SAMPLE INPUT
Enter size : 5
Enter elements : 4 7 2 9 5
Enter key : 9

SAMPLE OUTPUT
Position = 3

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int search(int a[],int n,int key) {
    for (int i=0;i<n;i++)
    {
        if(a[i]==key)return i;
    }
    return -1;
}
int main() {
    int n,a[100],key;
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";

for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Enter key : ";
    cin>>key;
    int p=search(a,n,key);
    if (p==-1)
    {
        cout<<"Not Found";
    }
    else cout<<"Position = "<<p+1;
    return 0;
}
```

### Q45. Count even and odd array elements using a function
Problem Statement
Write a function countEO() to count even and odd elements of an array using reference parameters.
INPUT FORMAT OUTPUT FORMAT
Size and array elements. Print counts.
SAMPLE INPUT
Enter size : 6
Enter elements : 2 5 8 9 10 13

SAMPLE OUTPUT
Even = 3
Odd = 3

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void countEO(int a[],int n,int &e,int &o) {

e=o=0;
    for(int i=0;i<n;i++) {
        if (a[i]%2==0)
        {
            e++;
        }
        else o++;
    }
}
int main() {
    int n,a[100],e,o;
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    countEO(a,n,e,o);
    cout<<"Even = "<<e<<endl<<"Odd = "<<o;
    return 0;
}
```

### Q46. Reverse an array using a function
Problem Statement
Write a function reverseArray() to reverse the elements of an array.
INPUT FORMAT OUTPUT FORMAT
Size and array elements. Print reversed array.
SAMPLE INPUT
Enter size : 5
Enter elements : 1 2 3 4 5

SAMPLE OUTPUT
Reverse = 5 4 3 2 1

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void reverseArray(int a[],int n) {
    for(int i=0,j=n-1;i<j;i++,j--) {
        int t=a[i];
        a[i]=a[j];
        a[j]=t;
    }
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    reverseArray(a,n);
    cout<<"Reverse = ";
    for (int i=0;i<n;i++)
    {
        cout<<a[i]<<" ";
    }
    return 0;
}
```

### Q47. Bubble sort using a function
Problem Statement
Write a function bubbleSort() to sort an array in ascending order.

INPUT FORMAT OUTPUT FORMAT
Size and array elements. Print sorted array.
SAMPLE INPUT
Enter size : 5
Enter elements : 5 2 8 1 4

SAMPLE OUTPUT
Sorted = 1 2 4 5 8

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void bubbleSort(int a[],int n) {
    for(int i=0;i<n-1;i++) for(int j=0;j<n-1-i;j++) if(a[j]>a[j+1]) {
        int t=a[j];
        a[j]=a[j+1];
        a[j+1]=t;
    }
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    bubbleSort(a,n);
    cout<<"Sorted = ";
    for (int i=0;i<n;i++)
    {
        cout<<a[i]<<" ";
    }

return 0;
}
```

### Q48. Update an array element using a function
Problem Statement
Write a function update() that changes an element at a given position.
INPUT FORMAT OUTPUT FORMAT
Size, array elements, position and new value. Print updated array.
SAMPLE INPUT
Enter size : 4
Enter elements : 10 20 30 40
Enter position and value : 2 99

SAMPLE OUTPUT
Updated = 10 99 30 40

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void update(int a[],int n,int pos,int value) {
    if (pos>=1&&pos<=n)
    {
        a[pos-1]=value;
    }
}
int main() {
    int n,a[100],pos,value;
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {

cin>>a[i];
    }
    cout<<"Enter position and value : ";
    cin>>pos>>value;
    update(a,n,pos,value);
    cout<<"Updated = ";
    for (int i=0;i<n;i++)
    {
        cout<<a[i]<<" ";
    }
    return 0;
}
```

### Q49. Count occurrences of a key using a function
Problem Statement
Write a function countKey() to count how many times a key occurs in an array.
INPUT FORMAT OUTPUT FORMAT
Size, array elements and key. Print occurrence count.
SAMPLE INPUT
Enter size : 6
Enter elements : 2 4 2 5 2 7
Enter key : 2

SAMPLE OUTPUT
Occurrences = 3

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int countKey(int a[],int n,int key) {
    int c=0;
    for (int i=0;i<n;i++)

{
        if(a[i]==key)c++;
    }
    return c;
}
int main() {
    int n,a[100],key;
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Enter key : ";
    cin>>key;
    cout<<"Occurrences = "<<countKey(a,n,key);
    return 0;
}
```

### Q50. Find the second largest element using a function
Problem Statement
Write a function secondLargest() that finds the second largest distinct element.
INPUT FORMAT OUTPUT FORMAT
Size and array elements. Print second largest.
SAMPLE INPUT
Enter size : 5
Enter elements : 10 25 18 25 12

SAMPLE OUTPUT
Second Largest = 18

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int secondLargest(int a[],int n) {
    int largest=a[0],second=-2147483648;
    for(int i=1;i<n;i++) {
        if(a[i]>largest) {
            second=largest;
            largest=a[i];
        }
        if (a[i]>second&&a[i]!=largest)
        {
            second=a[i];
        }
    }
    return second;
}
int main() {
    int n,a[100];
    cout<<"Enter size : ";
    cin>>n;
    cout<<"Enter elements : ";
    for (int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    cout<<"Second Largest = "<<secondLargest(a,n);
    return 0;
}
```

### Q51. Demonstrate block scope
Problem Statement
Write a program showing that a variable declared inside a block cannot be used outside it. Use valid code
that prints the inner and outer variables.
INPUT FORMAT OUTPUT FORMAT

No input. Print values from the two scopes.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Inner = 20
Outer = 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {
    int x=10;
    {
        int x=20;
        cout<<"Inner = "<<x<<endl;
    }
    cout<<"Outer = "<<x;
    return 0;
}
```

### Q52. Demonstrate local variable scope inside a function
Problem Statement
Write a function that declares a local variable and prints it.
INPUT FORMAT OUTPUT FORMAT
No input. Print the local variable.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Local = 50

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void show() {
    int x=50;
    cout<<"Local = "<<x;
}
int main() {
    show();
    return 0;
}
```

### Q53. Access a global variable from a function
Problem Statement
Declare a global variable and access it inside a function.
INPUT FORMAT OUTPUT FORMAT
No input. Print global variable.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Global = 100

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int x=100;
void show() {
    cout<<"Global = "<<x;
}

int main() {
    show();
    return 0;
}
```

### Q54. Demonstrate a local variable hiding a global variable
Problem Statement
Create a global variable and a local variable with the same name. Print the local value inside the function
and global value using ::.
INPUT FORMAT OUTPUT FORMAT
No input. Print both values.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Local = 20
Global = 10

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int x=10;
void show() {
    int x=20;
    cout<<"Local = "<<x<<endl;
    cout<<"Global = "<<::x;
}
int main() {
    show();
    return 0;
}
```

### Q55. Demonstrate variable lifetime of a local variable
Problem Statement
Call a function twice and show that its ordinary local variable is created again on each call.
INPUT FORMAT OUTPUT FORMAT
No input. Print the same initialized value on both calls.
SAMPLE INPUT
No input

SAMPLE OUTPUT
5 5

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void show() {
    int x=5;
    cout<<x<<" ";
    x++;
}
int main() {
    show();
    show();
    return 0;
}
```

### Q56. Demonstrate auto local storage
Problem Statement
Use an auto local variable and print its value.
INPUT FORMAT OUTPUT FORMAT
No input. Print the value.

SAMPLE INPUT
No input

SAMPLE OUTPUT
Auto = 25

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {
    auto x=25;
    cout<<"Auto = "<<x;
    return 0;
}
```

### Q57. Demonstrate register storage class
Problem Statement
Declare a register variable and use it in a loop.
INPUT FORMAT OUTPUT FORMAT
No input. Print the sum.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Sum = 15

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {

register int i;
    int sum=0;
    for (i=1;i<=5;i++)
    {
        sum+=i;
    }
    cout<<"Sum = "<<sum;
    return 0;
}
```

### Q58. Demonstrate extern storage class
Problem Statement
Use an extern declaration to access a global variable defined later in the same file.
INPUT FORMAT OUTPUT FORMAT
No input. Print the global value.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Value = 50

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
extern int value;
void show() {
    cout<<"Value = "<<value;
}
int value=50;
int main() {
    show();

return 0;
}
```

### Q59. Count function calls using a static variable
Problem Statement
Use a static local variable to count how many times a function has been called.
INPUT FORMAT OUTPUT FORMAT
Number of calls n. Print the count after each call.
SAMPLE INPUT
Enter number of calls : 4

SAMPLE OUTPUT
1 2 3 4

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void count() {
    static int c=0;
    c++;
    cout<<c<<" ";
}
int main() {
    int n;
    cout<<"Enter number of calls : ";
    cin>>n;
    for (int i=1;i<=n;i++)
    {
        count();
    }
    return 0;
}
```

### Q60. Compare ordinary and static local variables
Problem Statement
Write two functions, one with an ordinary local variable and one with a static local variable, and call each
twice.
INPUT FORMAT OUTPUT FORMAT
No input. Print both sequences.
SAMPLE INPUT
No input

SAMPLE OUTPUT
Auto: 1 1
Static: 1 2

#### C++ Solution
```cpp
#include <iostream>
using namespace std;
void autoVar() {
    int x=0;
    x++;
    cout<<x<<" ";
}
void staticVar() {
    static int x=0;
    x++;
    cout<<x<<" ";
}
int main() {
    cout<<"Auto: ";
    autoVar();
    autoVar();
    cout<<endl<<"Static: ";
    staticVar();

staticVar();
    return 0;
}
```
