---
title: "MSE 1 Question Paper (Sep 2026) — PPS using C++ (26IT101B)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 1 (Units 1-2)"
category: "exam"
language: "cpp"
source_file: "MSE_1_-_Programming_for_Problem_Solving_using_C___-_26IT101B[#8916].pdf"
pages: 11
extraction_method: "ocr_tesseract_5"
topics:
  - mse-1
  - unit-1
  - unit-2
  - exam-paper
---

# MSE 1 Question Paper (Sep 2026) — PPS using C++ (26IT101B)

> **Source:** `MSE_1_-_Programming_for_Problem_Solving_using_C___-_26IT101B[#8916].pdf` | **Pages:** 11 | **Extraction:** OCR (Tesseract 5)

## Page 1

@ KIET ..
» ROP ./¢ GROUP OF INSTITUTIONS
MSE 1 - Programming for Problem Solving using C++ - 26IT101B
Date of 26-09-2026 Total No.of 20
Examination Questions
Time 2 hours Max. Marks 50
Instructions To Candidates
Read the instructions provided for every question properly before attempting the answer.
Section - 1 (Unit 1 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s)..
Section - 2 (Unit 2 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s).
Section - 3 (Unit 1 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 5 mark(s).You can answer any 2 questions out of 3.
Section - 4 (Unit 2 Debugging/Coding) : contain(s) 3 debugging/Coding question(s) and each question
carries 5 mark(s).You can answer any 2 questions out of 3.
Section - 5 (Unit 1 Coding) : contain(s) 2 programming question(s) and each question
carries 10 mark(s). You can answer any 1 question out of 2.
Section - 6 (Unit 2 Coding) : contain(s) 2 programming question(s) and each question
carries 10 mark(s). You can answer any 1 question out of 2.
Click Finish only after completion of the Exam.
Section - I
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
01. What is the value of p in the following C++ code? 1
```cpp
#include <iostream>
using namespace std;
int main()
{
int q;
bool x = true;
bool y = false;
int r = 25;
int s = 10;
```
q = ((x | y) + (r + s))3
```cpp
cout << q;
return 0;
}
```
21 © 36
26 24

## Page 2

02. What does the following statement mean? 1
variable a is of type void ais an object of type void
declares a variable with value a ® flags an error
03. Which of the following bitwise operators performs the left shift operation? 1
@ << >>
& nN
04. Which of the following is a unary operator? 1
& |
Onl ==
05. What does the bitwise AND operator (&) do in C++? 1
It performs logical AND on two ®It compares corresponding bits of
boolean values. two numbers and returns 1 if
both bits are 1.
It performs addition of two It shifts the bits of a number to
numbers. the left.
Section - II
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
06. What does the following pseudocode do? 1 1
Declare an array “arr”
Declare a variable "max" and initialize it to arr[@]
For i = 1 to length of arr - 1
If arr[i] < max then
Set max to arr[i]
End for
Print max
® Finds the minimum element in Finds the average of the array
the array elements
Finds the maximum element in Prints the array in reverse order
the array
07. Given the following array: 1 1
arr = [10, 20, 30, 40, 50]
Print arr[2]
What will be the output?
10 20
® 30 40
Page 2of 11

## Page 3

08. Given the following array: 1 1
arr = [1, 3, 5, 7, 9]
arr[2] = 10
Print arr[2]
What will be the output?
1 35,
5 ® 10
09. What are the advantages of arrays? 1
Objects of mixed data types can Elements in an array cannot be
be stored sorted
Index of first element of an array ® Easier to store elements of same
is 1 data type
10. What does the following pseudocode do? 1 1
Declare an array “arr™
Declare a variable "count" and initialize it to @
For each element in arr
If element > 5 then
Increment count by 1
End for
Print count
® Counts how many elements are Counts the number of negative
greater than 5 elements
Counts the number of elements Finds the total sum of elements
equal to 5 greater than 5
Section - IIL
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL

## Page 4

11. Write a program to calculate the grade of a student based on the marks 5 1

obtained in 5 subjects.
Calculate the average of the 5 subjects and determine the student's grade
based on the following standard criteria:Average

->90A

+ 80 < Average < 90 > B

+70 < Average < 80 >C

+60 < Average < 70 >D

+40 < Average < 60 > E

+ Average < 40 > F
Input Format:

+A single line containing 5 space-separated integers representing

the marks obtained in the 5 subjects.

Output Format:

+ Print a single character representing the grade of the student.
Constraints:

+0 < marks < 100

12. Check for syntax errors / logical errors / missing code, and correct 5 1

the error or complete the missing code to get the desired output.
Write a C++ program that accepts an upper limit from the user and prints
all prime numbers between 1 and the given limit. A prime number is a
positive integer greater than 1 that has exactly two factors: 1 and itself.
Input Format:

+ Asingle integer n representing the upper limit is provided as input.
Output Format:

+ If nis greater than 100, print:

+ If there are no prime numbers between 1 and n, print:

+ Otherwise, print all prime numbers between 1 and n on a single

line, separated by spaces.

Constraints:

*l<n< 100

## Page 5

13. Check for syntax errors / logical errors / missing code, and correct 5 1

the error or complete the missing code to get the desired output.
A math teacher wants a program to calculate the sum of the squares of
each digit in a positive integer entered by the student. For proper
calculation, the system only accepts positive integers. If the student
enters a non-positive integer, the system must show an error message.
You are given an incomplete C++ program. Your task is to fill in the
missing code to correctly calculate and display the sum of squares of
digits.
Input Format:

+ Asingle positive integer n representing the number.
Output Format:

+ Print a single integer representing the sum of the squares of each

digit in n.

Example:
Input:
Output:
Explanation:

+ For n = 123, the digits are 1, 2, and 3. The sum of squares is

calculated as 17+ 27+ 3°=1+4+4+9=14
Section - IV
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL
Page Sof 11

## Page 6

14. Check for syntax errors / logical errors / missing code, and correct 5 1
the error or complete the missing code to get the desired output.
Aarya is fascinated by numbers and recently came up with the concept of
the "weight of an array". She defines the weight of an array as the
absolute difference between the maximum and minimum elements in the
array.

Now, she wants to split a given array A into two non-empty contiguous
parts, say Arrl and Arr2, such that the sum of their weights is
maximized.
Your task is to help Aarya determine the maximum possible total weight
by choosing the best point to split the array.
Input Format
+ The first line contains an integer N — the number of elements in
the array.
+The second line contains N space-separated integers — the
elements of the array A.
Output Format
+ Print a single integer - the maximum possible sum of weights of
the two subarrays formed by splitting the array.
Constraints
*2<.N< 10°
+1 < Afi] < 10°

## Page 7

15. Check for syntax errors / logical errors / missing code, and correct 5 1
the error or complete the missing code to get the desired output.
In a lively city, Sara, a software developer with a knack for efficient
algorithms, crafted a C++ program to calculate the squares of a series of
numbers. This program takes a user-defined array of integers and
transforms each element into its square.
Write a C++ program that Sara used to craft this tool. The program should
first prompt the user for the number of elements in the array. Then, it
should take the elements of the array as input. Finally, it should calculate
and display the squared values of these elements.
Input Format:

+ The first line reads an integer representing the number of elements
the user wants to enter.

+ The second line reads the space-separated integer elements of the
array.

Output Format:

+ lf the number of elements provided is a positive integer, the
program should output a line labelled "Squared Array:" followed
by the space-separated squares of the input elements.

+ If the number of elements is zero or negative, the program should
output the string "Invalid elements".

Note:

+ Print a newline character after every output statement.

## Page 8

16. A data processing application receives a sequence of integers where 5 1
negative values indicate errors and non-negative values indicate valid
readings.
To analyze the data efficiently, the application must rearrange the array
such that all negative numbers appear on the left side, followed by the
non-negative numbers, without changing their original order of
appearance.
Complete the given C++ program to perform this rearrangement.
Input Format:
+ The first line contains an integer n, representing the number of
elements in the array.
+ The second line contains n space-separated integers, representing
the elements of the array.
Output Format:
+ Print the rearranged array where:
+ Negative elements appear first (in order)
+ Non-negative elements appear next (in order)
+ Add a newline character \n at the end of the output.
Section - V
Answer any 1 Questions (1 x 10 Marks) *M - Marks
Q.No Question *M CO BL
17. A teacher wants to print the multiplication table for a specific number to 10 1
help students with their multiplication skills. Write a C++ program that
prints the multiplication table of a given number up to 10 in the following
format:
Input Format:
+The input is an integer representing the number for which the
multiplication table is to be printed.
Output Format:
+ The output should display the multiplication table of the specified
number from 1 to 10, in the format: num * i = result, where
num is the given number, i is the multiplier (ranging from 1 to 10),
and result is the product of the two.

## Page 9

18. Write a C++ program to calculate the sales commission of a salesperson 10 1
based on the following rules:
+ If sales amount is less than or equal to 5000, commission is 5% of
sales.
+ If sales amount is greater than 5000 and less than or equal to
10000, commission is 10% of sales.
+ If sales amount is greater than 10000, commission is 15% of sales.
Input Format:
+ Asingle double value representing the sales amount.
Output Format:
+ First line: The entered sales amount (double)
+ Second line: The calculated commission (double)
Section - VI
Answer any 1 Questions (1 x 10 Marks) *M - Marks
Q.No Question *M CO BL

## Page 10

19. In acity, Jaya, a data analyst with a penchant for discovery, embarked on 10 1
a quest to unravel the secrets within her array of n elements. Inspired by
the transformative power of cubing, she crafted a tool that would calculate
the cubes of each element in her array.
Write the C++ program that Jaya used to craft the tool that calculates the
cube of each element in an array.
Input Format:
+ First line contains an integer n representing the number of
elements in the array in the below format.
+ Second line contains n space-separated integers representing the
elements of the array in the below format.
Output Format:
+ If nis invalid, print:
+ Otherwise, print the cubes of the elements in a single line,
separated by spaces in the below format.
Constraints:
+0 < $n$ < 50
Note:
+ Print a newline character after the output statement.

## Page 11

20. Given a sorted array of distinct integers and a target value, write a 10 1
program to:
+ Print the index if the target is found.
+ lf the target is not found, return the index where it would be
inserted to maintain the sorted order.
Input Format:
+ The first line contains an integer n, representing the number of
elements in the array.
+ The second line contains n space-separated integers, representing
the sorted distinct integers in the array (given in ascending order).
+ The third line contains an integer target, which is the target value
you want to search.
Output Format:
Print a single integer representing:
+ the index of the target if it exists in the array, or
+ the index where it should be inserted to maintain the sorted order.
Constraints:
+1<n< 1000
+1 <arr(i] < 10°
+ The array contains distinct integers and is already sorted.
Note:
+ Index positions start from 0.
BL-Bloom's Taxonomy Levels - (1.Remembering, 2.Understanding, 3.Applying,
4.Analysing, 5.Evaluating, 6.Creating)
eee
