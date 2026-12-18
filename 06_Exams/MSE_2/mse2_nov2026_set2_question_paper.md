---
title: "MSE 2 Question Paper (Nov 2026, Set 2) — PPS using C++ (26IT101ESB)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 2 (Units 2-4)"
category: "exam"
language: "cpp"
source_file: "MSE_2_-_PPS_-_26IT101ESB_-_Nov_2026_-_Set_2[#9663].pdf"
pages: 13
extraction_method: "ocr_tesseract_5"
topics:
  - mse-2
  - unit-2
  - unit-3
  - unit-4
  - exam-paper
---

# MSE 2 Question Paper (Nov 2026, Set 2) — PPS using C++ (26IT101ESB)

> **Source:** `MSE_2_-_PPS_-_26IT101ESB_-_Nov_2026_-_Set_2[#9663].pdf` | **Pages:** 13 | **Extraction:** OCR (Tesseract 5)

## Page 1

KIET .... 4
ya: GROUP OF INSTITUTIONS
MSE 2 - PPS - 26IT101ESB - Nov 2026 - Set 2
Date of 18-11-2026 Total No. of 25
Examination Questions
Time 2 hours Max. Marks 50
Instructions To Candidates
Read the instructions provided for every question properly before attempting the answer.
Section - 1 (Unit 2 MCQ's) : contain(s) 3 meq question(s) and each question carries 1 mark(s)..
Section - 2 (Unit 2 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 3 mark(s).You can answer any 2 questions out of 3.
Section - 3 (Unit 2 Coding) : contain(s) 2 programming question(s) and each question
carries 6 mark(s).You can answer any 1 question out of 2.
Section - 4 (Unit 3 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s).
Section - 5 (Unit 3 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 4 mark(s).You can answer any 2 questions out of 3.
Section - 6 (Unit 3 Coding) : contain(s) 2 programming question(s) and each question
carries 7 mark(s).You can answer any 1 question out of 2.
Section - 7 (Unit 4 MCQ's) : contain(s) 2 meq question(s) and each question carries 1 mark(s)..
Section - 8 (Unit 4 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 3 mark(s).You can answer any 2 questions out of 3.
Section - 9 (Unit 4 Coding) : contain(s) 2 programming question(s) and each question
carries 7 mark(s).You can answer any 1 question out of 2.
Click Finish only after completion of the Exam.
Section - I
Answer all Questions (3 « 1 Marks) *M - Marks
Q.No Question *M CO BL
01. Which of the following statements is TRUE about a null pointer? 1 1
© It points to an arbitrary memory _—© It always points to address 1
location
® It points to nothing © It always causes memory leak
02. Which of the following is a good practice while using pointers? 1 1
© Dereferencing an uninitialized ® Initializing pointer variables to
pointer NULL
© Assigning random addresses to © Avoiding NULL checks
pointers

## Page 2

03. What is the correct way to dynamically allocate and initialize an integer 1 1
with value 50?
```cpp
int *p = new int; ® int *p = new int(50);
> int p = new int(50); © int *p = int(50);
```
Section - IT
Answer any 2 Questions (2 x 3 Marks) *M - Marks
Q.No Question *M CO BL

## Page 3

04. Imagine you are working on a program for a seating arrangement at a
theater. Each row in the theater represents a different category of tickets,
and each column represents an individual seat.
Write a C++ program that prompts the user to enter the number of rows
and columns for the theater's seating arrangement matrix. After obtaining
this information, print the matrix to visualize the layout of the theater
seats.

Input Format:
+ The first line contains an integer numRows, representing the
number of rows in the theater.
+ The second line contains an integer numCols, representing the
number of columns in the theater.
+ The program displays "Rows: " and "Columns: " before reading the
respective inputs.
Output Format:
+ If either numRows or numCols is less than or equal to 0, print
"Invalid dimensions".
+ Otherwise, print "Seating Arrangement Matrix:" on a new line.
+ Print a matrix containing numRows rows and numCols columns,
where each element is formatted as "RiCj" (where i represents the
row number starting from 1, and j represents the column number
starting from 1).
+ Each element must be followed by a space, including the last
element of each row.
+ Each row must end with a newline.
Constraints:
- 0<numRows < 15
+ 0<numCols < 15
Example:
Input:
Rows: 3
Output:

## Page 4

Seating Arrangement Matrix: 3 1
R1C1 R1C2 R1C3 R1C4
R2C1 R2C2 R2C3 R2C4
R3C1 R3C2 R3C3 R3C4
Note:
+The print statements for the output are already present in the
editor. Your task is to implement the logic in the specified sections
of the code.
+ Refer to the visible test cases to strictly match the input/output
layout
05. Write a C++ program to perform matrix multiplication. If Multiplication 3 1
cannot be done for the given matrices, then print "Not Possible".
Multiplication is not possible if the number of columns of the first matrix is
not equal to the number of rows of the second matrix.
Input Format:
+ The first line of input contains two space-separated integers, the
number of rows (r1) and columns (c1) of matrix 1.
+ The next rl lines contain cl no of elements of matrix 1, separated
by a space.
+ The next line of input contains two space-separated integers, the
number of rows (r2) and columns (c2) of matrix 2.
+» Next r2 lines contain c2 number of elements of matrix 2, separated
by a space.
Output Format:
+ Print the result after multiplying the two matrices; if multiplication is
not possible, print "Not Possible".
Constraints:
*1<=rl,cl,r2,c2 <= 10
+0 <= matria1 [i], matrix2{i] <= 100.

## Page 5

06. Fill in the missing C++ code to read elements into a two-dimensional 3 1
array and find the largest(maximum) number among them.
Input Format:
+The first line contains two space-separated integers r and c,
representing the number of rows and columns.
+ The next r lines contain c space-separated integers representing
the elements of the 2D array.
Output Format:
+ Print the maximum element of the 2D array.
Section - II
Answer any 1 Questions (1 x 6 Marks) *M - Marks
Q.No Question *M CO BL
07. Write a C++ program to print the elements present at the even positions 6 1
of an array using pointers. The program should read the array elements
and display the elements at positions 2, 4, 6, ... (using 1-based indexing).
Input Format:
* The first line contains an integer N, representing the number of
elements in the array.
*The second line contains N  space-separated integers,
representing the array elements.
Output Format:
+ Print the elements present at the even positions of the array,
separated by a single space with no space after the last element.
Constraints: 1 <= N <= 1000
Note: If the array contains only one element, no output will be produced.

## Page 6

08. Write a C++ program to display all Armstrong numbers within a given 6 1

interval. The program should read the lower and upper limits of the
interval and print all Armstrong numbers that lie within the specified range
(inclusive).
An Armstrong number is a number that is equal to the sum of its digits,
where each digit is raised to the power of the total number of digits in the
number.
Input Format:

+The input consists of two space-separated integers L and U,

representing the lower and upper limits of the interval.

Output Format:

+Print all Armstrong numbers between L and U (inclusive),

separated by a single space with no space after last element.

+ If no Armstrong number exists in the given interval, print:
Constraints: 0 < L < U < 1000000
Note: 0 and all single-digit numbers are Armstrong numbers.

Section - IV
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
09. By default how the value are passed in c++? 1
® call by value call by reference
call by pointer call by object

## Page 7

10. What is the output of the following C++ program? 1 1
```cpp
#include <iostream>
using namespace std;
int power2(int n) {
if (n == 0)
return 1;
return 2 * power2(n - 1);
```
a
```cpp
int main() {
cout << power2(3);
return 0;
}
```
3 6
°8 9
11. For a recursive function that reduces n by 1 on each call, what is essential 1
to ensure that the recursion eventually stops for nonnegative n?
® Areachable base case Aglobal array
A pointer parameter A for loop in main()
12. What is the output of the following C++ program? 1 1
```cpp
#include <iostream>
using namespace std;
int next() {
static int n = 2;
n += 3;
return n;
}
int main() {
cout << next() << """ << next();
return 0;
}
```
55 25
258 88
13. Which declaration makes a local counter retain its value between 1
successive calls to the same function?
```cpp
int counter = 0; ® static int counter = 0;
extern int counter; const int counter = 0;
```
Section - V
Answer any 2 Questions (2 x 4 Marks) *M - Marks
Q.No Question *M CO BL

## Page 8

14. Aretail store uses a computerized inventory management system to keep 4 1
track of the stock of each product. When new shipments arrive, the stock
count for that product needs to be updated. You are tasked with writing a
C++ program that helps the store manager automatically update the stock
quantity.
+ Defines a function void updateStock(int &stock, int added) that
modifies the stock using call by reference.
+ Reads the current stock and the quantity of new items to be added.
+ Updates the stock and prints the new stock value.
Input Format:
+ The first line contains two space-separated integers stock and
added, representing the current stock quantity and the number of
items to be added, respectively.
Output Format:
+ Print "Updated Stock: " followed by the updated stock quantity.
15. Fill in the missing C++ function arraySum that receives an array and its 4 1
size, and returns the sum of all its elements.
Input Format:
+ The first line has an integer n.
+ The second line has n space-separated integers.
Output Format:
+ Prints the sum of the elements as an integer.
16. Write a program to print the first m terms of the Fibonacci series using 4 1
recursion. The series starts with 0 and 1, and every following term is the
sum of the previous two terms.
Input Format:
+ A single line containing an integer n, representing the number of
terms to be printed.
Output Format:
+ Print the first n terms of the series on a single line, separated by a
space.
Constraints:
sl<n<25.
Section - VI

## Page 9

Answer any 1 Questions (1 x 7 Marks) *M - Marks
Q.No Question *M CO BL
17. Sarah is learning recursion and wants to write a C++ program to find the 7 1
Greatest Common Divisor (GCD) of two integers using a recursive
function ged(). Help her complete the program.
The Greatest Common Divisor (GCD) of two integers is the largest
positive integer that divides both numbers without leaving a remainder.
Input Format:
+ The input consists of a single line containing two space-separated
integers num1 and num2.
Output Format:
+ Print a single integer representing the GCD of the two numbers.
Constraints:
-0< numl,num2 < 10°
Note: If one of the numbers is 0, the GCD is the other number.
18. Write a C++ program to compute the binomial coefficient "C, using a 7 1
recursive function factorial() to calculate factorial.
The binomial coefficient is calculated using the formula:
nt
"Cr = FG
The recursive formula for factorial is:
nisnx(n-1)!, if n>@
O!=1
Input Format:
+ The input consists of two space-separated integers n and r.
Output Format:
+ Print the result of "C, as an integer.
Constraints:
“O0<r<n<20
Section - VIL
Answer all Questions (2 x 1 Marks) *M - Marks

## Page 10

Q.No Question *M CO BL
19. Which method do we use to append more than one character at a time? 1
append operator+=
data ® both append & operator+=
20. Which function is used to get the length of a string object? 1 1
str.length() str.size()
str.max_size() ® both size() and length() function
Section - VIII
Answer any 2 Questions (2 x 3 Marks) *M - Marks
Q.No Question *M CO BL
21. Fill in the missing C++ program to read a string from the keyboard and 3 1
extract a substring from it based on the given starting index and length of
the substring.
Input Format:
+ The first line consists of the original string (may contain uppercase
letters, lowercase letters, digits, spaces, and special characters).
+ The second line contains an integer representing the starting index
(0-based).
+The third line contains an integer representing the length of the
substring to extract.
Output Format:
+ If the starting index and length are valid, print:
+ If the starting index or length is invalid, print:
22. Write a C++ program that concatenates two strings entered by the user. 3 1
The program should read two strings and then combine them into a single
string. Finally, it should print the concatenated result.
Input Format:
+ The first line of the input is a string representing the first string.
* The second line of the input is a string representing the second
string.
Output Format:
+ The output is a string representing the result of the concatenation
of the two strings.

## Page 11

23. Write a program in C++ to delete character from the given string. 3 1
Input Format:
+ First line - The input is taken in the string format.
+ Second line - A character to be deleted from the string.
Output Format:
+ The modified string after deleting the specified character.
Constraints:
* The input string will contain only printable ASCII characters.
+ The character to delete will be a single printable ASCII character.
Note:
+ Refer to the sample test cases for clear understanding about input
and output format.
Section - IX
Answer any 1 Questions (1 x 7 Marks) *M - Marks
Q.No Question *M CO BL

## Page 12

24. A digital library assigns a unique book code to every newly added book.A 7 1
valid book code must satisfy two conditions:
+lt must contain at least one uppercase letter, at least one
lowercase letter, and at least one digit.
+No character should appear more than twice consecutively. For
example, AAbook12 is valid, but AAAbook12 is invalid because A
appears three times in a row.
Given multiple book codes, write a C++ program to determine whether
each code is VALID or INVALID.
Input Format:
+ The first line contains an integer T, representing the number of test
cases.
+ Each of the next T lines contains a string S representing a book
code.
Output Format:
For each test case, print:
+ VALID if the book code satisfies all the conditions.
+ INVALID otherwise.
Print each result on a separate line.
Constraints:
*1<T<100
+1 <Length of S < 1000
Note:
+ Uppercase and lowercase letters are treated as different
characters.
+ The consecutive-character condition applies to the exact character.
For example, Aa does not contain two consecutive occurrences of
the same character.

## Page 13

25. Write a C++ program to determine whether a given string can be 7 1
constructed by repeating one of its substrings multiple times.
Print true if the string is formed by repeating a substring at least twice;
otherwise, print false.
Input Format:
+The input consists of a single line containing a string s of
lowercase English letters.
Output Format:
Print:
+true if the string can be constructed by repeating one of its
substrings at least twice.
+ false otherwise.
Constraints:
+1 <Length of s < 104
BL-Bloom's Taxonomy Levels - (1.Remembering, 2.Understanding, 3.Applying,
4.Analysing, 5.Evaluating, 6.Creating)
ee
