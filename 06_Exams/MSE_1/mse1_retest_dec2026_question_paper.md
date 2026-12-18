---
title: "MSE 1 Retest / Makeup Question Paper (Dec 2026) — Unit 1 & Unit 2"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "MSE 1 (Units 1-2)"
category: "exam"
language: "cpp"
source_file: "123[#9835].pdf"
pages: 10
extraction_method: "ocr_tesseract_5"
topics:
  - mse-1
  - retest
  - unit-1
  - unit-2
  - exam-paper
---

# MSE 1 Retest / Makeup Question Paper (Dec 2026) — Unit 1 & Unit 2

> **Source:** `123[#9835].pdf` | **Pages:** 10 | **Extraction:** OCR (Tesseract 5)

## Page 1

KIET ... 7
ya: GROUP OF INSTITUTIONS
123
Date of 04-12-2026 Total No. of 20
Examination Questions
Time 2 hours Max. Marks 50
Instructions To Candidates
Read the instructions provided for every question properly before attempting the answer.
Section - 1 (Unit 1 MCQ's) : contain(s) 5 meq question(s) and each question carries 1 mark(s).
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
01. Which of the following is a correct identifier in C++? 1
© 7var_name © 7VARNAME
® VAR_1234 © $var_name
02. Which of the following is an entry-controlled loop? 1
© for © while
© do-while © both while and for
03. The value 132.54 can be stored without losing its decimal part using 1 1
which data type?
® double © void
© int © bool
04. On most modern systems, which is correct with respect to the size of the 1 1
data types?
© char > int < float © int < char > float
© char < int < float © char < int < double

## Page 2

05. What is the name of | operator? 1 1
sizeof ® bitwise OR
and modulus
Section - I
Answer all Questions (5 x 1 Marks) *M- Marks
Q.No Question *M CO BL
06. What will be the output of the following C++ code? 1
```cpp
#include <stdio.h>
#include <iostream>
using namespace std;
int main()
{
int arr[] = {10, 20, 30, 40, 50};
cout << -4[arr];
return 0;
}
```
15 © -50
compile time error garbage value
07. Which of the following accesses the seventh element stored in array? 1 1
```cpp
® array[6]; array[7];
array(7); array;
```
08. What is the correct syntax to declare a one-dimensional integer array with 1
5 elements in C++?
```cpp
® int array[5); int array(5);
int array5; int array[5]0);
```

## Page 3

09. What will be the output of the following C++ code? 1
```cpp
#include <stdio.h>
#include<iostream>
using namespace std;
int main ()
{
int array[] = {8,5,2,9,7,6,3};
int n, result = 0;
for (n = 0; n < 73 n++)
{
result += array[n];
```
t
```cpp
cout << result;
return 0;
}
```
30 48
® 40 None of the mentioned
10. What is the correct definition of an array? 1
®An array is a series of elements An array is a series of element
of the same type in contiguous
memory locations
‘An array is a series of elements An array is an element of the
of the same type placed in non- different type
contiguous memory locations
Section - HII
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL

## Page 4

11. A shopkeeper wants to calculate the total price of two items and apply a 5 1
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
12. A programmer wants to check whether a given year is a leap year using 5 1
conditional and logical operators in a single expression.
Fill the missing code that allows the user to enter a year and prints
whether it is a leap year or not.
Input Format:
+ Single line contains an integer Year.
Output Format:
+ "Leap Year" if it is a leap year
+ "Not Leap Year" otherwise
Note: This question doesn't contain partial weightages, all test cases
must be passed.

## Page 5

13. Write a program to calculate the grade of a student based on the marks 5 1

obtained in 5 subjects.
Calculate the average of the 5 subjects and determine the student's grade
based on the following standard criteria:Average

*>90—-A

+ 80 < Average < 90 > B

+70 < Average < 80->C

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

Section - IV
Answer any 2 Questions (2 x 5 Marks) *M - Marks
Q.No Question *M CO BL

## Page 6

14. A data processing application receives a sequence of integers where 5 1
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

15. A fitness app wants to calculate the average number of steps taken by a 5 1
user over n days. The steps can be recorded as floating-point values. The
program should only accept a positive number of days.

You are given an incomplete C++ program. Your task is to fill in the
missing code to correctly calculate and display the average number of
steps using an array.
Input Format:
+ The first line contains an integer n representing the number of
elements in the array.
+The second line contains n numbers (integers or floating-point
values) separated by spaces, representing the elements of the
array.
Output Format:
+ Print a single floating-point number representing the average of the
input numbers up to 2 decimal places.

## Page 7

16. A data analyst wants to reverse a sequence of numbers entered by the 5 1
user. For efficiency, the system must reverse the array in place. Only
positive numbers of elements are allowed.
You are given an incomplete C++ program. Your task is to fill the missing
parts so that the program correctly reverses the array in place.
Input Format:
+ The first line contains an integer m — the number of elements in
the array.
+ The second line contains n space-separated integers representing
the elements of the array.
Output Format:
+ Print the reversed array elements in a single line, space-separated.
Section - V
Answer any 1 Questions (1 x 10 Marks) *M - Marks
Q.No Question *M CO BL
17. You need to write a C++ program that reads a single character from the 10 1
user. This character represents a digit ('0' to '9'). Your task is to convert
this character to its corresponding integer value using type conversion
and print the result. Also, print the multiplication of this number by 2. If the
character is not a digit, handle it appropriately by printing a message
indicating invalid input.
Input Format:
* The input is a single character, which should be a digit ('0' to '9").
Output Format:
+ Print the integer value corresponding to the digit character and its
multiplication by 2 in separate lines.
+ If the character is not a digit, print "Invalid input".

## Page 8

18. A bank determines loan eligibility based on the applicant's credit score 10 1
and income. Use a conditional operator to check eligibility:
+ Credit score 700 or above and income above $50,000: Eligible
+ Credit score below 700 or income below $50,000: Not eligible
Write a C++ program that takes the credit score and income as input and
determines if the applicant is eligible for the loan.
Input Format:
+ The first line is an integer representing the credit score.
+The second line is a floating-point number representing the
income.
Output Format:
+A string stating whether the applicant is Eligible for loan or Not
eligible for loan.
Note: This question does not have partial weightages for test cases. All
the test cases must be passed.
Section - VI
Answer any 1 Questions (1 x 10 Marks) *M - Marks
Q.No Question *M CO BL

## Page 9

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

## Page 10

20. You are developing a simple calculator that needs to compute the sum of 10 1
a list of numbers. Write a C++ program that:
+ Reads an array of integers.
* Calculates and prints the sum of all the elements in the array.
Input Format:
+ Number of elements: Read the number of elements from the user
inn
+ Elements: Read n space-separated integers in arr
Output Format:
+ Sum of elements: Print the sum of all the elements in the arr
BL-Bloom's Taxonomy Levels - (1.Remembering, 2.Understanding, 3.Applying,
4.Analysing, 5.Evaluating, 6.Creating)
eee
