---
title: "MSE 2 Question Paper (Nov 2026, SAP) — PPS using C++ (26IT101ESB)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 2 (Units 2-4)"
category: "exam"
language: "cpp"
source_file: "MSE_2_-_PPS_-_26IT101ESB_-_SAP_-_Nov_2026[#9810].pdf"
pages: 13
extraction_method: "ocr_tesseract_5"
topics:
  - mse-2
  - sap
  - unit-2
  - unit-3
  - unit-4
  - exam-paper
---

# MSE 2 Question Paper (Nov 2026, SAP) — PPS using C++ (26IT101ESB)

> **Source:** `MSE_2_-_PPS_-_26IT101ESB_-_SAP_-_Nov_2026[#9810].pdf` | **Pages:** 13 | **Extraction:** OCR (Tesseract 5)

## Page 1

KIET ... 4
» ROP ./¢ GROUP OF INSTITUTIONS
MSE 2 - PPS - 26IT101ESB - SAP - Nov 2026
Date of 27-11-2026 Total No.of 25
Examination Questions
Time 2 hours Max. Marks 50
Instructions To Candidates
Read the instructions provided for every question properly before attempting the answer.
Section - 1 (Unit 2 MCQ's) : contain(s) 3 meq question(s) and each question carries 1 mark(s)..
Section - 2 (Unit 2 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 3 mark(s).You can answer any 2 questions out of 3.
Section - 3 (Unit 2 Coding) : contain(s) 2 programming question(s) and each question
carries 6 mark(s).You can answer any 1 question out of 2.
Section - 4 (Unit 3 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s)..
Section - 5 (Unit 3 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 4 mark(s).You can answer any 2 questions out of 3.
Section - 6 (Unit 3 Coding) : contain(s) 2 programming question(s) and each question
carries 7 mark(s).You can answer any 1 question out of 2.
Section - 7 (Unit 4 MCQ's) : contain(s) 2 meq question(s) and each question carries 1 mark(s).
Section - 8 (Unit 4 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 3 mark(s).You can answer any 2 questions out of 3.
Section - 9 (Unit 4 Coding) : contain(s) 2 programming question(s) and each question
carries 7 mark(s). You can answer any 1 question out of 2.
Click Finish only after completion of the Exam.
Section - I
Answer all Questions (3 x 1 Marks) *M - Marks
Q.No Question *M CO BL
01. What is the output of the following C++ program? 1 1
```cpp
#include <iostream>
using namespace std;
int main() {
int a[2][2] = {{2, 4}, {6, 8}}5
cout << a[0][1] * a[1][0];
return 0;
}
```
12 © 24
48 8

## Page 2

02. Which of the following statements is TRUE about a null pointer? 1 1
> It points to an arbitrary memory > It always points to address 1
location
® It points to nothing © It always causes memory leak
03. What is the correct way to dynamically allocate and initialize an integer 1 1
with value 50?
```cpp
) int *p = new int; ® int *p = new int(50);
© int p = new int(50); © int *p = int(50);
```
Section - II
Answer any 2 Questions (2 x 3 Marks) *M - Marks
Q.No Question *M CO BL
04. Fill in the missing C++ program that reads an RxC' matrix and prints its 3 1
transpose (rows become columns and columns become rows).
Input Format:
+ The first line has two space-separated integers R and C.
* The next R lines each have C' space-separated integers.
Output Format:
+ Prints the transposed matrix with C’ lines, each with R space-
separated integers.
05. Fill in the missing C++ program that reads an NxN matrix and 3 1
calculates the sum of its main diagonal elements.
Input Format:
+ The first line has an integer NV.
* The next NV lines each have N space-separated integers.
Output Format:
+ Prints the diagonal sum as an integer.

## Page 3

06. Aschool stores the marks of r students in c subjects in a table (each row 3 1
is one student). The class teacher enters a student's roll number k (1 to r)
and wants that student's total marks.
Your task is to fill in the missing C++ program that reads the marks table
and the roll number k, and calculates the total marks of that student.
Input Format:
+ The first line contains two space-separated integers r and c, where
r represents the number of students and c represents the number
of subjects.
+The next r lines each contain c space-separated integers
representing the marks obtained by each student in the respective
subjects.
+ The last line contains an integer k, representing the roll number of
the student whose total marks need to be calculated.
Output Format:
+ Print a single integer representing the total marks obtained by the
k-th student.
Section - III
Answer any 1 Questions (1 * 6 Marks) *M - Marks
Q.No Question *M CO BL

## Page 4

07. Write a C++ program to determine whether a given square matrix is a
Diagonal Matrix. A diagonal matrix is a square matrix in which all the
elements except those on the main diagonal are 0. The elements on the
main diagonal can be any integer, including 0.
Input Format:

* The first line contains an integer N, representing the number of
rows and columns of the square matrix.
* The next N lines each contain N space-separated integers,
representing the elements of the matrix.
Output Format:
+ Print "Diagonal Matrix" if the given matrix is a diagonal matrix.
+ Otherwise, print "Not a Diagonal Matrix".
Constraints:
+ 1<=N<=10
+ —1000 <= Matrix Element <= 1000
Note:
+ The input matrix is always a square matrix.
+ The main diagonal consists of elements whose row and column
indices are equal.
Example 1:
Input:
5 ) e
e 8 e
8 ) 2
Output: Diagonal Matrix
Explanation: All non-diagonal elements are 0. Hence, it is a diagonal
matrix.
Example 2:
Input:
3
1 C) e
4 2 e
e C) 3
Output: Not a Diagonal Matrix

## Page 5

Explanation: Element 4 is outside the main diagonal and is non-zero. 6 1
Hence, it is not a diagonal matrix.
08. Write a C++ program to print the elements present at the even positions 6 1
of an array using pointers. The program should read the array elements
and display the elements at positions 2, 4, 6, ... (using 1-based indexing).
Input Format:
+ The first line contains an integer NV, representing the number of
elements in the array.
+The second line contains N  space-separated integers,
representing the array elements.
Output Format:
+ Print the elements present at the even positions of the array,
separated by a single space with no space after the last element.
Constraints: 1 <= N <= 1000
Note: If the array contains only one element, no output will be produced.
Section - IV
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
09. Which of the following is important in a function? 1 1
Return type only Function name only
® Both return type and function The return type, function name
name and parameter list
10. Which of the following correctly declares a function that accepts an 1
integer array as a parameter in C++?
```cpp
® void display(int arr[]); void display(int arr);
void display(array arr); void display(int);
```
11. From which function the execution of a C++ program starts? 1
> start() function ® main() function
new() function end() function

## Page 6

12. What is the output of the following C++ program? 1 1
```cpp
#include <iostream>
using namespace std;
void count() {
static int x = 0;
XH;
cout << x <<" "5
}
int main() {
count();
count();
return 0;
}
```
11 00
©12 22
13. What is the base case in a recursive function? 1 1
® The condition that stops the The part of the code that calls
recursion. the recursive function
The function’s input values. The final return statement.
Section - V
Answer any 2 Questions (2 x 4 Marks) *M - Marks
Q.No Question *M CO BL
14. Fill in the missing C++ function swapNumbers that swaps two integers 4 1
using reference variables. The program reads two integers, calls the
function and prints the swapped values.
Input Format:
+ Asingle line with two space-separated integers.
Output Format:
+ Prints the two integers after swapping, separated by a space.
15. Fill in the missing C++ function calculate() that finds both the sum and 4 1
the product of two integers. The results must be returned to main through
reference parameters.
Input Format:
+ Asingle line with two space-separated integers.
Output Format:
+ Prints the sum and the product, separated by a space.

## Page 7

16. Alice is practising functions in C++. He wants to write a function that 4 1
checks whether a number is a palindrome or not - meaning it reads the
same forwards and backwards.
You must help him by completing the function:
Fill in the missing code inside the function so that it returns true for
palindrome numbers and false otherwise.
Input Format
+ Asingle integer n.
Output Format
+ Print "Palindrome" if the number is a palindrome.
* Otherwise print "Not Palindrome".
Print a newline (\n) after output.
Note: This question doesn't contain partial weightages, all test cases
must be passed
Section - VI
Answer any 1 Questions (1 x 7 Marks) *M - Marks
Q.No Question *M CO BL

## Page 8

17. Write a C++ program to display all Armstrong numbers within a given 7 1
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

18. Professor Anderson has assigned his students the task of generating the 7 1
Fibonacci series using recursion. Help the students write a C++ program
that prints the Fibonacci series up to the Nt term using a user-defined
recursive function fibonacci().

The Fibonacci sequence starts with 0 and 1, and each subsequent term is
the sum of the previous two terms.
Input Format:
+ The input consists of a single integer NV, representing the number
of terms to be printed.
Output Format:
+ Print the Fibonacci series up to the N** term. The terms should be
separated by a single space.
Constraints:
-0<N< 100

## Page 9

Section - VIL
Answer all Questions (2 x 1 Marks) *M - Marks
Q.No Question *M CO BL
19. Which method do we use to append more than one character at a time? 1
append operatort+=
data ® both append & operator+=
20. What will happen if a string is empty? 1
It can’t be created Raises an error
® It can be used It cannot be used
Section - VIII
Answer any 2 Questions (2 3 Marks) *M - Marks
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

## Page 10

22. A bookstore wants to analyze the frequency of each character in book 3 1
titles to optimize indexing. Uppercase and lowercase letters are
considered distinct characters, and all other symbols are counted as well.
The output should be sorted in ASCII order.

You are given an incomplete C++ program. Fill the missing parts so that it
correctly counts each type of character.
Input Format:

+ Assingle line containing a string s with a maximum length of 100
characters. The string may contain both uppercase and lowercase
letters.

Output Format:

+ For each unique character in the string, print the character and its
frequency in the following format:

<character> occurs <frequency> times

*Consider uppercase and lowercase characters as unique
characters.

+ Order of lines - printed in ASCII order, not the order of appearance
in the input string.

Sample Input:
Sample Output:
C occurs 1 times
T occurs 1 times
a occurs 2 times
d occurs 1 times
e occurs 1 times
n occurs 1 times
© occurs 1 times
r occurs 1 times
t occurs 1 times

## Page 11

23. A data entry system receives user feedback in the form of a text string. 3 1
For quality analysis, the system needs to determine how many digits,
spaces, special characters, and alphabets are present in the feedback.
You are given an incomplete C++ program. Fill the missing parts so that it
correctly counts each type of character.
Input format:
+ Astring entered by the user.
Output format:
+ Print the counts of digits, spaces, special characters, and
alphabets in the string in the following format:
Digits: <digit_count>
Spaces: <space_count>
Special characters: <symbols_count>
Alphabets: <alphabet_count>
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
