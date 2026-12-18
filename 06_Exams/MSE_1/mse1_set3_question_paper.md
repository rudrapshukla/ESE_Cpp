---
title: "MSE 1 Question Paper (Set 3) — PPS using C++ (26IT101B)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 1 (Units 1-2)"
category: "exam"
language: "cpp"
source_file: "MSE_1_-_Programming_for_Problem_Solving_using_C___-_26IT101B_-_Set_3[#9262].pdf"
pages: 9
extraction_method: "ocr_tesseract_5"
topics:
  - mse-1
  - unit-1
  - unit-2
  - exam-paper
---

# MSE 1 Question Paper (Set 3) — PPS using C++ (26IT101B)

> **Source:** `MSE_1_-_Programming_for_Problem_Solving_using_C___-_26IT101B_-_Set_3[#9262].pdf` | **Pages:** 9 | **Extraction:** OCR (Tesseract 5)

## Page 1

KIET .... 7
ya: GROUP OF INSTITUTIONS
MSE 1 - Programming for Problem Solving using C++ - 261T101B - Set 3
Date of 30-09-2026 TotalNo. of 20
Examination Questions
Time 2 hours Max. Marks 50
Instructions To Candidates
Read the instructions provided for every question properly before attempting the answer.
Section - 1 (Unit 1 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s)..
Section - 2 (Unit 2 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s)..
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
01. Which of the following is the correct syntax for a while loop in C++? 1
® while(condition) { statement; } © while(condition) { statement; else
statement; }
© while condition statement; © while { statement; }
02. Which loop in C++ is guaranteed to execute at least once? 1 1
© while loop © for loop
® do-while loop © None of the mentioned
03. Which of the following is a correct identifier in C++? 1
© 7var_name © 7VARNAME
® VAR_1234 © $var_name
Page 10f9

## Page 2

04. What will be the output of the following code? 1 1
```cpp
#include <iostream>
using namespace std;
int main() {
int i = 0;
```
do
{
```cpp
cout << i <c' 5
i;
}
while (i < 3);
return Q;
}
```
©0012 123
0123 No output
05. Which of the following operators has the highest precedence? 1 1
*(Multiplication) + (Addition)
= (Assignment) ® ++ (Increment)
Section - II
Answer all Questions (5 x 1 Marks) *M - Marks
Q.No Question *M CO BL
06. Which of the following accesses the seventh element stored in array? 1 1
```cpp
® array([6]; array[7];
array(7); array;
```
07. What is the correct syntax to declare a one-dimensional integer array with 1
5 elements in C++?
```cpp
® int array[5]; int array(5);
int array5; int array[5]Q);
```

## Page 3

08. What is the output of the following C++ code snippet? 1
```cpp
int main() {
int arr[4];
arr[0] = 1;
arr[1] = 2;
arr[2] = arr[0] + arr[1];
arr[3] = arr[2] * 2;
cout << arr[3];
return 0;
}
```
8 2
4 °6
09. What is the index number of the last element of an array with 9 elements? 1
9 28
10) Programmer-defined
10. What will be the output of the following C++ code? 1
```cpp
#include <stdio.h>
#include<iostream>
using namespace std;
int main ()
{
int array[] = {8,5,2,9,7,6,3};
int n, result = 0;
for (n = 0; n < 7; n++)
{
result += array[n];
```
oy
```cpp
cout << result;
return Q;
```
30 48
® 40 None of the mentioned
Section - III
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL

## Page 4

11. Adigital library system verifies user inputs when searching for book titles. 5 1
When the user types the first character of a book title, the system must
determine whether the character is a vowel or a consonant so it can apply
the correct search filter.
You are provided with an incomplete C++ program that checks whether a
given character is a vowel or a consonant. Your task is to fill in the
missing condition in the if statement to correctly identify vowels.
Input Format:
+ Asingle character ch.
Output Format:
+ Print "Vowel" if ch is one of the vowels (a, e, i, 0, u or their
uppercase forms).
+ Otherwise, print "Consonant".
Note: This question doesn't contain partial weightages, all test cases
must be passed.
12. A teacher wants a program that helps students list all natural numbers in 5 1
reverse order starting from a given number. Your task is to complete the
system so that it correctly prints numbers from n down to 1 using a while
loop.
You are given an incomplete C++ program, and your task is to fill the
missing parts so that the system prints numbers in reverse order correctly.
Input Format:
+The program should prompt the user for input in the following
format:
Output Format:
+ The program should print the numbers in reverse order from n to 1
in a single line, separated by a space.

## Page 5

13. A shopkeeper wants to calculate the total price of two items and apply a 5 1
10% discount on the total using arithmetic operators.
Fill the missing code that allows the user to enter the prices of two items,
calculate the total and discounted price, and display the results.
Input Format:
+ The first line contains an integer A — the price of the first item.
* The second line contains an integer B — the price of the second
item.
Output Format:
Display the total price and the discounted price in the following format:
Total Price = <value>
Discounted Price = <value>
Section - IV
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL
14. A statistician wants to analyze a n integers entered by the user to 5 1
determine how many numbers are prime and how many are not. The
system should only accept a positive number of elements.
You are given an incomplete C++ program. Your task is to fill the missing
parts so that the program correctly counts prime and non-prime numbers
in the array.
Input Format:
+The first line contains a positive integer mn — the number of
elements in the array.
+ The second line contains n space-separated integers.
Output Format:
* The first line displays the count of prime numbers in the array.
+ The second line displays the count of non-prime numbers in the
array.
Page Sof

## Page 6

15. A data processing application receives a sequence of integers where 5 1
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
16. A fitness app wants to calculate the average number of steps taken by a 5 1
user over n days. The steps can be recorded as floating-point values. The
program should only accept a positive number of days.
Your task is to write c++ code to calculate and display the average
number of steps using an array.
Input Format:
* The first line contains an integer n representing the number of
elements in the array.
+The second line contains n numbers (integers or floating-point
values) separated by spaces, representing the elements of the
array.
Output Format:
+ Print a single floating-point number representing the average of the
input numbers up to 2 decimal places.
Section - V
Answer any 1 Questions (1 < 10 Marks) *M - Marks
Q.No Question *M CO BL

## Page 7

17. You are developing a diagnostic tool for a simple number analysis 10 1
application. Your task is to write a C++ program that will:
+ Prompt the user to enter a single number.
+ Determine whether the number is positive, negative, or zero.
+ Print the appropriate result based on the number's value.
Input Format:
+ Asingle integer or floating-point number.
Output Format:
+ Print Positive if the number is greater than zero.
+ Print Negative if the number is less than zero.
+ Print Zero if the number is exactly zero.
18. Write a program to check whether a given positive integer is a perfect 10 1
number.
A perfect number is a positive integer that is equal to the sum of its proper
divisors, excluding the number itself.
Input Format:
+A single line containing an integer n, representing the given
number.
Output Format:
+ Print "Perfect" if the number is a perfect number, otherwise print
“Not Perfect".
Note:
* The output should end with a newline character.
+ This question does not have partial weightages for test cases. All
the test cases must be passed.
Section - VI
Answer any 1 Questions (1 x 10 Marks) *M - Marks
Q.No Question *M CO BL
Page 7 of

## Page 8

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

## Page 9

20. Write a C++ program to delete an element at a given position in an array. 10 1
Input Format:
+ The first line contains an integer, n, representing the number of
elements in the array.
+ The second line contains n space-separated integers representing
the elements of the array.
+ The third line contains an integer, pos, representing the position of
the element to delete (1-based indexing).
Output Format:
+ Print the modified array after deletion with space-separated
elements.
+ If the position of the element to delete exceeds the size of the
array, print "invalid position".
Example:
Input:
5
1@ 20 30 40 50
3
Output:
BL-Bloom's Taxonomy Levels - (1.Remembering, 2.Understanding, 3.Applying,
4.Analysing, 5.Evaluating, 6.Creating)
eee
