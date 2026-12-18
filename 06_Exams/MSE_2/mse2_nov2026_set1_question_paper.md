---
title: "MSE 2 Question Paper (Nov 2026, Set 1) — PPS using C++ (26IT101ESB)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 2 (Units 2-4)"
category: "exam"
language: "cpp"
source_file: "MSE_2_-_PPS_-_26IT101ESB_-_Nov_2026_-_Set_1[#9662].pdf"
pages: 13
extraction_method: "ocr_tesseract_5"
topics:
  - mse-2
  - unit-2
  - unit-3
  - unit-4
  - exam-paper
---

# MSE 2 Question Paper (Nov 2026, Set 1) — PPS using C++ (26IT101ESB)

> **Source:** `MSE_2_-_PPS_-_26IT101ESB_-_Nov_2026_-_Set_1[#9662].pdf` | **Pages:** 13 | **Extraction:** OCR (Tesseract 5)

## Page 1

@ KIET ..
» ROP ./¢ GROUP OF INSTITUTIONS
MSE 2 - PPS - 261T101ESB - Nov 2026 - Set 1
Date of 18-11-2026 Total No.of 25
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
01. What is the output of the following C++ code snippet? 1
```cpp
int main() {
int arr[3][3] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}5
cout << arr[1][1] + arr[2][0];
return 0;
}
```
7 5
9 @ 12

## Page 2

02. How do you access an element in a two-dimensional array in C++? 1 1
> arr(2, 3) ® arr[2][3]
arr[2, 3] arr{2}{3}
03. What is the correct syntax to declare a two-dimensional integer array with 1 1
3 rows and 4 columns in C++?
```cpp
int array[3,4]; ® int array[3][4];
int array(3,4); int array{3,4};
```
Section - II
Answer any 2 Questions (2 x 3 Marks) *M - Marks
Q.No Question *M CO BL
04. Fill in the missing C++ program that reads an RxC' matrix and calculates 3 1
the sum of all its elements.
Input Format:
+ The first line has two space-separated integers R and C.
+ The next R lines each have C' space-separated integers.
Output Format:
+ Prints the sum of all elements as an integer.
05. Fill in the missing C++ program that reads an NxN matrix and 3 1
calculates the sum of its main diagonal elements.
Input Format:
+ The first line has an integer NV.
* The next NV lines each have N space-separated integers.
Output Format:
+ Prints the diagonal sum as an integer.
06. Fill in the missing C++ program that reads an RxC' matrix and prints its 3 1
transpose (rows become columns and columns become rows).
Input Format:
+ The first line has two space-separated integers R and C.
+ The next R lines each have C' space-separated integers.
Output Format:
+ Prints the transposed matrix with C’ lines, each with R space-
separated integers.
Section - TIT
Answer any 1 Questions (1 x 6 Marks) *M - Marks

## Page 3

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
08. Write a C++ program to count the number of prime and composite 6 1
numbers in an array. The program should dynamically allocate memory
for the array using pointers, read the array elements, determine whether
each element is prime or composite, and display their respective counts.
Input Format:
* The first line contains an integer N, representing the number of
elements in the array.
*The second line contains N  space-separated integers,
representing the elements of the array.
Output Format:
Print the following two lines:
Prime Numbers = <count>
Constraints:
*1<N< 1000
+0 <Array Element < 1000
Note:
+ Aprime number is a positive integer greater than 1 that has exactly
two distinct positive divisors: 1 and itself.
+A composite number is a positive integer greater than 1 that has
more than two positive divisors.
+0 and 1 are neither prime nor composite and should not be
counted.
+ Dynamically allocate memory for the array using pointers.
Section - IV
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
09. Which of the following is important in a function? 1 1
Return type only Function name only
® Both return type and function The return type, function name
name and parameter list

## Page 6

10. What is the output of the following code? 1 1
```cpp
#include <iostream>
using namespace std;
int recursiveSum(int n) {
if (n == 0) return 0;
return n + recursiveSum(n - 1);
}
int main() {
cout << recursiveSum(5);
return 0;
}
```
i} 5
© 15 10
11. Which of the following is true about a recursive function in C++? 1 1
® It must have a termination It does not require a termination
condition to prevent infinite condition.
recursion.
It is always faster than an It cannot use function
iterative solution. arguments.
12. From which function the execution of a C++ program starts? 1
start() function ® main() function
new() function end() function
13. What is the base case in a recursive function? 1 1
® The condition that stops the The part of the code that calls
recursion. the recursive function
The function's input values. The final return statement.
Seetion - V
Answer any 2 Questions (2 x 4 Marks) *M - Marks
Q.No Question *M CO BL
14. Fill in the missing C++ function calculate() that finds both the sum and 4 1
the product of two integers. The results must be returned to main through
reference parameters.
Input Format:
+ Asingle line with two space-separated integers.
Output Format:
+ Prints the sum and the product, separated by a space.

## Page 7

15. Alice is practising functions in C++. He wants to write a function that 4 1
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

16. Sara is willing to develop a calculator program in C++ for a basic math 4 1
utility. Her goal is to design a program that allows users to perform
arithmetic operations interactively by reading two float values and one
character value from the user. She needs your help to complete her goal.
Can you help her by writing a program with separate functions for
addition, subtraction, multiplication, and division?

Input Format:
+ The first line reads two float values from the user.
+The second line reads a character (+, -, *, / ) representing the
operation to be performed.
Output Format:
+ The output consists of a float value representing the result of the
specific operation.
Note:
+ The driver code is already present in the editor space, your task is
to write the respective functions to complete the program
Section - VI

## Page 8

Answer any 1 Questions (1 7 Marks) *M - Marks
Q.No Question *M CO BL
17. Professor Anderson has assigned his students the task of generating the 7 1
Fibonacci series using recursion. Help the students write a C++ program
that prints the Fibonacci series up to the N* term using a user-defined
recursive function fibonacci().
The Fibonacci sequence starts with 0 and 1, and each subsequent term is
the sum of the previous two terms.
Input Format:
+ The input consists of a single integer NV, representing the number
of terms to be printed.
Output Format:
+ Print the Fibonacci series up to the N* term. The terms should be
separated by a single space.
Constraints:
-0<N< 100
18. In a school named CodeTantra, the faculty assigned a task to the 7 1
students to count the number of digits in a given integer using a user-
defined function countDigits(). Help Swathi write a C++ program that
counts the number of digits in the given integer.
Input Format:
+ The input consists of a single integer NV.
Output Format:
+ Print the number of digits in the integer.
Constraints:
+-10°< N < 10°
Note: Negative numbers should be treated by ignoring the negative sign
().
Section - VII
Answer all Questions (2 x 1 Marks) *M - Marks
Q.No Question *M CO BL

## Page 9

19. Which is used to return the number of characters in the string? 1
length size
© both size & length name
20. What will be the output of the following C++ code? 1 1
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
string str1 = "Hello";
string str2 = "India";
string str3;
str3 = str1;
str = str1 + str3;
int len = str3.length();
cout << len << endl;
return 0;
}
```
10 15
11 5
Section - VIII
Answer any 2 Questions (2 x 3 Marks) *M - Marks
Q.No Question *M CO BL
Page 9of 13

## Page 10

21. A bookstore wants to analyze the frequency of each character in book 3 1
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

22. A data entry system receives user feedback in the form of a text string. 3 1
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
23. A text-processing program needs to reverse a given string without using 3 1
any in-built string functions. The string may contain spaces.
Complete the missing parts of the following C++ program to print the
reverse of the input string.
Input Format:
+ The first line consists of a string to be reversed.
Output Format:
+ Print the reverse of the input string on a single line.
Section - IX
Answer any 1 Questions (1 x 7 Marks) *M - Marks
Q.No Question *M CO BL

## Page 12

24. Naresh has a binary number D, made up of only 0's and 1's. He wants all 7 1
the digits in the number to be identical. To achieve this, he can change
exactly one digit — switching 0 to 1 or 1 to O. If it's possible to make all
digits the same (either all O's or all 1's) by flipping just one digit, print
"YES"; otherwise, print "NO".
Input Format:
- A single line that contains a binary string D consisting only of the
characters 0 and 1.
Output Format:
Print:
+ YES if all digits can be made identical by flipping exactly one digit.
+ NO otherwise.
Constraints:
+1 <Length of D < 10
Note:
+A string that is already made up of identical digits results in NO
because no flip is required.
+ For a string containing only one digit, flipping that digit still leaves
all digits identical, so the answer is YES.

## Page 13

25. Raju, a fan of the great mathematician Ramanujan, has designed an 7 1
encoding scheme for the first 16 lowercase English letters (a to p). Each
letter is represented using exactly 4 binary bits, where each bit indicates
whether the letter belongs to the first or second half of the current group
of letters. The 4-bit values range from 0000 to 1111, corresponding to a to
p respectively.
Given a binary encoded string, decode it by converting every group of 4
bits into its corresponding lowercase letter.
Input Format:
+ The first line contains an integer N, representing the length of the
encoded string.
* The second line contains a binary string S of length NV.
Output Format:
+ Print the decoded string without any spaces between the decoded
letters.
Constraints:
*4<N<10°
+ Nisa multiple of 4.
Note:
2000 represents a.
0001 represents b.
1111 represents p.
Each group of exactly 4 bits produces one lowercase letter.
BL-Bloom's Taxonomy Levels - (1.Remembering, 2.Understanding, 3.Applying,
4.Analysing, 5.Evaluating, 6.Creating)
eee
