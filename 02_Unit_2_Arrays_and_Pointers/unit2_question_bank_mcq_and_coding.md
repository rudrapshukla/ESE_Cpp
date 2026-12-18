---
title: "Unit 2: Arrays & Pointers — Question Bank (MCQs & Coding)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 2"
category: "question_bank"
language: "cpp"
source_file: "26IT101ESB__Unit_2_Question_Bank_MCQ_and Coding.pdf"
pages: 74
extraction_method: "native_pypdf"
topics:
  - arrays
  - 2d-arrays
  - matrices
  - pointers
  - pointer-arithmetic
  - dynamic-memory-allocation
---

# Unit 2: Arrays & Pointers — Question Bank (MCQs & Coding)

> **Source:** `26IT101ESB__Unit_2_Question_Bank_MCQ_and Coding.pdf` | **Pages:** 74

Programming for Problem Solving(26IT101ESB)
QUESTION BANK
UNIT 2

TOTAL 153 Questions

## SECTION A — 84 MCQs
Choose the correct option. Output-based questions contain properly spaced multiline C++ code.
Topics covered: Arrays | Pointers | Pointers & Arrays | Dynamic Memory Allocation (DMA) | Types of Pointers
### Q1. Which of the following statements correctly declares and initializes an integer array of five elements?
A) int a[5] = {1, 2, 3, 4, 5}; B) int a(5) = {1, 2, 3, 4, 5};
C) array int a[5] = (1, 2, 3, 4, 5); D) int a[] (1, 2, 3, 4, 5);
**Answer:** A) int a[5] = {1, 2, 3, 4, 5};     Topic: Arrays
### Q2. What is the output of the following code?
```cpp
int a[5] = {10, 20, 30};
cout << a[3] + a[4];
```

A) 0 B) 50
C) A garbage value D) Compilation error
**Answer:** A) 0     Topic: Arrays
### Q3. For the declaration int marks[8]; the valid range of subscripts is
A) 1 to 8 B) 0 to 8
C) 1 to 7 D) 0 to 7
**Answer:** D) 0 to 7     Topic: Arrays

### Q4. What is the output of the following code?
```cpp
int a[] = {2, 4, 6, 8, 10};
cout << sizeof(a) / sizeof(a[0]);
```

A) 10 B) 20
C) 4 D) 5
**Answer:** D) 5     Topic: Arrays
### Q5. An array is declared as int a[10]; and the statement a[10] = 5; is executed. What is the result?
A) The compiler reports an out-of-range error
B) The value is stored in a[9]
C) Undefined behaviour, because the subscript is outside the array bounds
D) The array is automatically resized to eleven elements
**Answer:** C) Undefined behaviour, because the subscript is outside the array bounds     Topic: Arrays
### Q6. What is the output of the following code?
```cpp
int a[5] = {1, 2, 3, 4, 5};
int s = 0;
for (int i = 0; i < 5; i += 2)
    s += a[i];
cout << s;
```

A) 6 B) 12
C) 15 D) 9
**Answer:** D) 9     Topic: Arrays
### Q7. Inside the loop for (i = 0; i < n; i++), which statement correctly reads a value into the i-th element of the array
int a[10];?
A) cin >> a; B) cin >> a[i];
C) cin >> &a[i]; D) cin >> *a[i];
**Answer:** B) cin >> a[i];     Topic: Arrays
### Q8. The declaration int m[3][4]; reserves memory for how many integer elements?
A) 7 B) 24
C) 34 D) 12

**Answer:** D) 12     Topic: Arrays
### Q9. What is the output of the following code?
```cpp
int m[3][3] = {{1,2,3},{4,5,6},{7,8,9}};
int s = 0;
for (int i = 0; i < 3; i++)
    s += m[i][i];
cout << s;
```

A) 6 B) 12
C) 15 D) 45
**Answer:** C) 15     Topic: Arrays
### Q10. Which of the following correctly declares a two-dimensional array of three rows and three columns?
A) int a[3,3]; B) int a[3][3];
C) int a[3](3); D) int [3][3] a;
**Answer:** B) int a[3][3];     Topic: Arrays
### Q11. What is printed by the following code?
```cpp
int a[5] = {1, 2, 3, 4, 5};
for (int i = 0; i < 5 / 2; i++) {
    int t = a[i]; a[i] = a[4-i]; a[4-i] = t;
}
for (int i = 0; i < 5; i++) cout << a[i] << " ";
```

A) 1 2 3 4 5 B) 5 4 3 4 5
C) 5 2 3 4 1 D) 5 4 3 2 1
**Answer:** D) 5 4 3 2 1     Topic: Arrays
### Q12. While searching an unsorted array of n elements by linear search, the maximum number of comparisons
required is
A) n B) n / 2
C) log2 n D) n - 1
**Answer:** A) n     Topic: Arrays
### Q13. To arrange n elements in ascending order using bubble sort, the maximum number of passes required is
A) n B) n - 1
C) n + 1 D) n * n

**Answer:** B) n - 1     Topic: Arrays
### Q14. A new element is to be inserted at the first position of an array that already holds n elements. How many
existing elements must be shifted?
A) 1 B) n - 1
C) n D) No shifting is required
**Answer:** C) n     Topic: Arrays
### Q15. After deleting the element stored at index 0 of an array of n elements, how many elements are moved one
position to the left?
A) n B) Only one
C) n / 2 D) n - 1
**Answer:** D) n - 1     Topic: Arrays
### Q16. What is the output of the following code?
```cpp
int a[4] = {1, 2, 3, 4};
for (int i = 0; i < 4; i++)
    a[i] = a[i] * i;
for (int i = 0; i < 4; i++) cout << a[i] << " ";
```

A) 1 2 3 4 B) 0 2 6 12
C) 0 1 2 3 D) 1 4 9 16
**Answer:** B) 0 2 6 12     Topic: Arrays
### Q17. Which of the following statements about arrays in C++ is TRUE?
A) Array elements are stored in contiguous memory locations
B) An array can store elements of different data types
C) The size of a statically declared array can be changed during execution
D) Array subscripts always begin from 1
**Answer:** A) Array elements are stored in contiguous memory locations     Topic: Arrays
### Q18. What is the output of the following code?
```cpp
char str[] = "KIET";
cout << sizeof(str);
```

A) 4 B) 1

C) 8 D) 5
**Answer:** D) 5     Topic: Arrays
### Q19. What is the output of the following code?
```cpp
int a[3][2] = {1, 2, 3, 4, 5, 6};
cout << a[1][1];
```

A) 2 B) 3
C) 4 D) 5
**Answer:** C) 4     Topic: Arrays
### Q20. What is the output of the following code?
```cpp
int a[5] = {5, 10, 15, 20, 25};
cout << a[2] / a[0] + a[4] % a[3];
```

A) 3 B) 5
C) 20 D) 8
**Answer:** D) 8     Topic: Arrays
### Q21. What is the output of the following code?
```cpp
int a[6] = {3, 6, 9, 12, 15, 18};
int s = 0;
for (int i = 1; i < 6; i += 2)
    s += a[i];
cout << s;
```

A) 27 B) 36
C) 63 D) 18
**Answer:** B) 36     Topic: Arrays
### Q22. Which operator is used to obtain the memory address of a variable?
A) * B) ::
C) -> D) &
**Answer:** D) &     Topic: Pointers
### Q23. When the operator * is applied to a pointer variable, it is known as the
A) Address-of operator

B) Scope resolution operator
C) Indirection or dereference operator
D) Membership operator
**Answer:** C) Indirection or dereference operator     Topic: Pointers
### Q24. What is the output of the following code?
```cpp
int x = 10;
int *p = &x;
*p = *p + 5;
cout << x;
```

A) 15 B) 10
C) 5 D) The address of x
**Answer:** A) 15     Topic: Pointers
### Q25. Which of the following correctly declares a pointer that can hold the address of a float variable?
A) float p*; B) *float p;
C) float *p; D) float &p;
**Answer:** C) float *p;     Topic: Pointers
### Q26. On a 64-bit machine, what is the output of the following code?
```cpp
int *a; char *c; double *d;
cout << (sizeof(a) == sizeof(c) && sizeof(c) == sizeof(d));
```

A) 0 B) Compilation error
C) 8 D) 1
**Answer:** D) 1     Topic: Pointers
### Q27. What is the output of the following code?
```cpp
int a = 5, b = 10;
int *p = &a, *q = &b;
*p = *q;
cout << a << " " << b;
```

A) 5 10 B) 10 5
C) 10 10 D) 5 5

**Answer:** C) 10 10     Topic: Pointers
### Q28. What is the output of the following code?
```cpp
int x = 22;
int *p = &x;
int **q = &p;
cout << **q;
```

A) 22 B) The address of x
C) The address of p D) Compilation error
**Answer:** A) 22     Topic: Pointers
### Q29. Which of the following pointer operations is INVALID in C++?
A) Incrementing a pointer
B) Subtracting one pointer from another pointing into the same array
C) Multiplying two pointers
D) Comparing two pointers using the == operator
**Answer:** C) Multiplying two pointers     Topic: Pointers
### Q30. The value actually stored inside a pointer variable is
A) The value of the variable it points to
B) The memory address of the variable it points to
C) The size of the variable it points to
D) The data type of the variable it points to
**Answer:** B) The memory address of the variable it points to     Topic: Pointers
### Q31. What is the output of the following code?
```cpp
int a = 7;
int *p = &a;
cout << (p == &a);
```

A) 0 B) Compilation error
C) 7 D) 1
**Answer:** D) 1     Topic: Pointers

### Q32. The declaration const int *p = &a; means that
A) The value of a cannot be modified through p
B) The pointer p cannot be made to point to any other variable
C) Both the pointer and the value pointed to are constant
D) The pointer p must be initialized to nullptr
**Answer:** A) The value of a cannot be modified through p     Topic: Pointers
### Q33. What is the effect of the following two statements?
```cpp
int *p;
*p = 10;
```

A) The value 10 is stored safely
B) The compiler reports an error
C) Undefined behaviour, because p is uninitialized
D) The pointer p automatically becomes a null pointer
**Answer:** C) Undefined behaviour, because p is uninitialized     Topic: Pointers
### Q34. What is the output of the following program segment?
```cpp
void swap(int *x, int *y) {
    int t = *x; *x = *y; *y = t;
}
int a = 3, b = 8;
swap(&a, &b);
cout << a << " " << b;
```

A) 3 8 B) 8 8
C) 3 3 D) 8 3
**Answer:** D) 8 3     Topic: Pointers
### Q35. What is the output of the following code?
```cpp
int a = 20;
int *p = &a;
cout << *&*p;
```

A) 20 B) The address of a
C) The address of p D) Compilation error

**Answer:** A) 20     Topic: Pointers
### Q36. For the function prototype void display(int *p); which call correctly passes the integer variable n?
A) display(n); B) display(*n);
C) display(&n); D) display(n*);
**Answer:** C) display(&n);     Topic: Pointers
### Q37. What is the output of the following code?
```cpp
int a = 4;
int *p = &a;
*p = *p * *p;
cout << a;
```

A) 4 B) 8
C) Compilation error D) 16
**Answer:** D) 16     Topic: Pointers
### Q38. Which of the following statements about pointer initialization is TRUE?
A) The statement int *p = &10; is valid because a constant also has an address
B) A pointer should be assigned the address of a variable of the same data type
C) An integer value can be assigned to a pointer directly without any cast
D) Two different pointers cannot hold the address of the same variable
**Answer:** B) A pointer should be assigned the address of a variable of the same data type     Topic: Pointers
### Q39. For the declaration int a[5]; the expression a[i] is equivalent to
A) *(a + i) B) *a + i
C) &a[i] D) a + *i
**Answer:** A) *(a + i)     Topic: Pointers & Arrays
### Q40. What is the output of the following code?
```cpp
int a[5] = {10, 20, 30, 40, 50};
int *p = a;
cout << *(p + 2);
```

A) 20 B) The address of a[2]
C) 40 D) 30

**Answer:** D) 30     Topic: Pointers & Arrays
### Q41. What is the output of the following code?
```cpp
int a[] = {1, 2, 3, 4, 5};
int *p = a;
p++;
cout << *p;
```

A) 1 B) 2
C) 3 D) The address of a[1]
**Answer:** B) 2     Topic: Pointers & Arrays
### Q42. When the name of an array is used by itself in an expression, it represents
A) The base address of the array
B) The value of the first element
C) The number of elements in the array
D) The address of the last element
**Answer:** A) The base address of the array     Topic: Pointers & Arrays
### Q43. What is the output of the following code?
```cpp
int a[5] = {2, 4, 6, 8, 10};
cout << *(a + 3) - *(a + 1);
```

A) 2 B) 4
C) 6 D) 12
**Answer:** B) 4     Topic: Pointers & Arrays
### Q44. For the declarations int a[10]; and int *p = a; which of the following statements is ILLEGAL?
A) p++; B) p = &a[4];
C) p = p + 3; D) a++;
**Answer:** D) a++;     Topic: Pointers & Arrays
### Q45. What is the output of the following code?
```cpp
int a[6] = {1, 2, 3, 4, 5, 6};
int *p = &a[1], *q = &a[5];
cout << q - p;
```

A) 4
B) 16
C) 5
D) The difference of the two addresses in bytes
**Answer:** A) 4     Topic: Pointers & Arrays
### Q46. When a one-dimensional array is passed as an argument to a function, what is actually passed?
A) A copy of every element of the array
B) The size of the array in bytes
C) The value of the first element only
D) The base address of the array
**Answer:** D) The base address of the array     Topic: Pointers & Arrays
### Q47. What is the output of the following code?
```cpp
int a[4] = {10, 20, 30, 40};
int *p = a;
cout << p[2];
```

A) 30
B) 20
C) Compilation error, because a subscript cannot be used with a pointer
D) A garbage value
**Answer:** A) 30     Topic: Pointers & Arrays
### Q48. What is the output of the following code?
```cpp
char s[] = "HELLO";
char *p = s;
cout << *(p + 1);
```

A) H B) E
C) L D) HELLO
**Answer:** B) E     Topic: Pointers & Arrays

### Q49. Which of the following declares an array of three pointers to int?
A) int *p[3]; B) int (*p)[3];
C) int **p[3]; D) int p*[3];
**Answer:** A) int *p[3];     Topic: Pointers & Arrays
### Q50. The declaration int (*p)[5]; declares
A) An array of five pointers to int
B) An invalid construct
C) A pointer to a function returning int
D) A pointer to an array of five integers
**Answer:** D) A pointer to an array of five integers     Topic: Pointers & Arrays
### Q51. What is the output of the following code?
```cpp
int a[5] = {1, 2, 3, 4, 5};
int *p = a;
cout << *(p + 4) + *p;
```

A) 5 B) 6
C) 9 D) 15
**Answer:** B) 6     Topic: Pointers & Arrays
### Q52. For the declaration int m[3][3]; the expression *(*(m + 1) + 2) is equivalent to
A) m[1][2] B) m[2][1]
C) m[1] + 2 D) &m[1][2]
**Answer:** A) m[1][2]     Topic: Pointers & Arrays
### Q53. What is the output of the following code?
```cpp
int a[5] = {1, 2, 3, 4, 5}, s = 0, *p = a;
for (int i = 0; i < 5; i++)
    s += *(p + i);
cout << s;
```

A) 5 B) 10
C) 15 D) 25
**Answer:** C) 15     Topic: Pointers & Arrays

### Q54. What is the output of the following code?
```cpp
int a[5] = {5, 10, 15, 20, 25};
int *p = a + 1;
cout << *++p;
```

A) 5 B) 10
C) 20 D) 15
**Answer:** D) 15     Topic: Pointers & Arrays
### Q55. What is the output of the following code?
```cpp
int a[5] = {1, 2, 3, 4, 5};
int *p = a;
cout << *p++ << " " << *p;
```

A) 1 2 B) 1 1
C) 2 2 D) 2 3
**Answer:** A) 1 2     Topic: Pointers & Arrays
### Q56. Which operator is used to allocate memory dynamically in C++?
A) malloc B) create
C) alloc D) new
**Answer:** D) new     Topic: DMA
### Q57. Memory allocated by the new operator is taken from which region?
A) Heap, also called the free store B) Stack
C) Code segment D) CPU registers
**Answer:** A) Heap, also called the free store     Topic: DMA
### Q58. Which statement correctly allocates an array of n integers at run time?
A) int *p = new int[n]; B) int *p = new int(n);
C) int p[] = new int(n); D) new int *p[n];
**Answer:** A) int *p = new int[n];     Topic: DMA
### Q59. The memory allocated by int *p = new int[10]; must be released using
A) delete p; B) delete[] p;

C) free(p); D) remove p;
**Answer:** B) delete[] p;     Topic: DMA
### Q60. What is the output of the following code?
```cpp
int *p = new int(25);
cout << *p;
delete p;
```

A) 25 B) The address held by p
C) 0 D) A garbage value
**Answer:** A) 25     Topic: DMA
### Q61. Releasing an array allocated by new[] with the plain delete operator results in
A) A compilation error
B) Correct deallocation of the entire array
C) Undefined behaviour
D) Automatic correction by the compiler
**Answer:** C) Undefined behaviour     Topic: DMA
### Q62. Dynamically allocated memory that is never released before the program loses the pointer to it causes
A) A dangling pointer B) A compilation error
C) A stack overflow D) A memory leak
**Answer:** D) A memory leak     Topic: DMA
### Q63. If the new operator cannot allocate the requested memory and the nothrow form is not used, it
A) Returns NULL
B) Returns 0
C) Throws a std::bad_alloc exception
D) Terminates the program without any indication
**Answer:** C) Throws a std::bad_alloc exception     Topic: DMA
### Q64. What is the output of the following code?
```cpp
int *p = new int[3];
for (int i = 0; i < 3; i++)

*(p + i) = (i + 1) * 10;
cout << p[1];
delete[] p;
```

A) 10 B) 20
C) 30 D) A garbage value
**Answer:** B) 20     Topic: DMA
### Q65. The principal advantage of dynamic memory allocation over a statically declared array is that
A) Element access becomes faster
B) The size of the memory block can be decided during execution
C) Memory leakage can never occur
D) The memory is released automatically at the end of the block
**Answer:** B) The size of the memory block can be decided during execution     Topic: DMA
### Q66. Which statement comparing the new operator with the malloc() function is TRUE?
A) new returns void* and therefore requires explicit type casting
B) Memory obtained through new must be released using free()
C) new is a library function declared in <cstdlib>
D) new invokes the constructor and returns a pointer of the correct type
**Answer:** D) new invokes the constructor and returns a pointer of the correct type     Topic: DMA
### Q67. Assigning nullptr to a pointer immediately after the memory it refers to has been deleted helps to avoid
A) Dangling pointer B) Memory leak
C) Stack overflow D) Buffer overflow
**Answer:** A) Dangling pointer     Topic: DMA
### Q68. Which fragment correctly allocates a two-dimensional arrangement of r rows and c columns dynamically?
A) int **p = new int[r][c];
B) int **p = new int*[r];  for (i = 0; i < r; i++)  p[i] = new int[c];
C) int *p = new int*[r][c];
D) int p[r][c] = new int;

**Answer:** B) int **p = new int*[r];  for (i = 0; i < r; i++)  p[i] = new int[c];     Topic: DMA
### Q69. Applying the delete operator to a pointer holding nullptr
A) Causes a runtime error
B) Causes a compilation error
C) Has no effect and is perfectly safe
D) Releases the entire heap
**Answer:** C) Has no effect and is perfectly safe     Topic: DMA
### Q70. What is the output of the following code?
```cpp
int *p = new int[4]{2, 4, 6, 8};
int s = 0;
for (int i = 0; i < 4; i++)
    s += p[i];
cout << s;
delete[] p;
```

A) 8 B) 14
C) 20 D) Compilation error
**Answer:** C) 20     Topic: DMA
### Q71. What is the output of the following code?
```cpp
float *p = new float(2.5);
*p = *p * 4;
cout << *p;
delete p;
```

A) 2.5 B) 6.5
C) 10 D) 100
**Answer:** C) 10     Topic: DMA
### Q72. A pointer that does not point to any valid memory location and holds the value 0 or nullptr is called a
A) Wild pointer B) Null pointer
C) Dangling pointer D) Void pointer
**Answer:** B) Null pointer     Topic: Type of Pointers

### Q73. A pointer that has been declared but never initialized, and therefore refers to an arbitrary memory location,
is called a
A) Null pointer B) Void pointer
C) Wild pointer D) Constant pointer
**Answer:** C) Wild pointer     Topic: Type of Pointers
### Q74. A pointer that continues to hold the address of a memory block that has already been released is called a
A) Null pointer B) Wild pointer
C) Dangling pointer D) Generic pointer
**Answer:** C) Dangling pointer     Topic: Type of Pointers
### Q75. Which type of pointer can store the address of a variable of any data type?
A) Null pointer B) Void pointer
C) Wild pointer D) Constant pointer
**Answer:** B) Void pointer     Topic: Type of Pointers
### Q76. Before the value referred to by a void pointer can be accessed, the pointer must first be
A) Incremented
B) Type-cast to the appropriate pointer type
C) Assigned the value nullptr
D) Passed to the delete operator
**Answer:** B) Type-cast to the appropriate pointer type     Topic: Type of Pointers
### Q77. In the following code, what is the status of p in the last statement?
```cpp
int *p = new int(10);
delete p;
cout << *p;
```

A) It is a null pointer and prints 0
B) It is a wild pointer and prints 10
C) It is a dangling pointer and the output is undefined
D) It is a void pointer and prints the address
**Answer:** C) It is a dangling pointer and the output is undefined     Topic: Type of Pointers

### Q78. Which declaration creates a pointer to a function that accepts two integer arguments and returns an integer?
A) int (*fp)(int, int); B) int *fp(int, int);
C) int fp*(int, int); D) (int*) fp(int, int);
**Answer:** A) int (*fp)(int, int);     Topic: Type of Pointers
### Q79. A pointer variable that stores the address of another pointer variable is known as a
A) Pointer to pointer, also called a double pointer
B) Void pointer
C) Null pointer
D) Wild pointer
**Answer:** A) Pointer to pointer, also called a double pointer     Topic: Type of Pointers
### Q80. Which literal was introduced in C++11 as the type-safe representation of a null pointer?
A) NULL B) 0
C) nullptr D) void
**Answer:** C) nullptr     Topic: Type of Pointers
### Q81. In the declaration int *const p = &a; the pointer p is
A) A pointer to a constant integer whose value cannot be changed through p
B) A constant pointer that cannot be made to point to any other location
C) A null pointer
D) A wild pointer
**Answer:** B) A constant pointer that cannot be made to point to any other location     Topic: Type of Pointers
### Q82. Dereferencing a null pointer during execution results in
A) The value 0 being returned
B) A compilation error
C) Undefined behaviour, usually a runtime crash
D) Automatic allocation of a memory block
**Answer:** C) Undefined behaviour, usually a runtime crash     Topic: Type of Pointers

### Q83. Which of the following is NOT permitted in standard C++?
A) Comparing a pointer with nullptr
B) Applying the increment operator to a void pointer
C) Assigning the address of an int variable to a void pointer
D) Type-casting a void pointer to int*
**Answer:** B) Applying the increment operator to a void pointer     Topic: Type of Pointers
### Q84. For the declaration const char *p = "KIET"; which statement is TRUE?
A) The characters of the literal may be modified through p
B) The string literal is stored in read-only memory and any attempt to modify it causes undefined behaviour
C) p is a null pointer until it is dereferenced
D) The declaration reserves exactly four bytes on the stack for the characters
**Answer:** B) The string literal is stored in read-only memory and any attempt to modify it causes undefined
behaviour     Topic: Type of Pointers
MCQ Answer Key
### Q1. A 2. A 3. D 4. D 5. C
### Q6. D 7. B 8. D 9. C 10. B
### Q11. D 12. A 13. B 14. C 15. D
### Q16. B 17. A 18. D 19. C 20. D
### Q21. B 22. D 23. C 24. A 25. C
### Q26. D 27. C 28. A 29. C 30. B
### Q31. D 32. A 33. C 34. D 35. A
### Q36. C 37. D 38. B 39. A 40. D
### Q41. B 42. A 43. B 44. D 45. A
### Q46. D 47. A 48. B 49. A 50. D
### Q51. B 52. A 53. C 54. D 55. A
### Q56. D 57. A 58. A 59. B 60. A

### Q61. C 62. D 63. C 64. B 65. B
### Q66. D 67. A 68. B 69. C 70. C
### Q71. C 72. B 73. C 74. C 75. B
### Q76. B 77. C 78. A 79. A 80. C
### Q81. B 82. C 83. B 84. B

## SECTION B — 69 Programming Questions
Each question carries a problem statement, sample test cases and, where supplied, the C++ code to be completed.
Topics covered: Arrays | Pointers | Pointers & Arrays | Dynamic Memory Allocation (DMA)
### Q1. Complete the missing code below which reads n values into an array and prints the largest element
of that array.
Topic: Array
Problem Statement
Complete the missing code below which reads n values into an array and prints the largest element of that array.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·5
Enter·5·values·:·12 45 9 78 33
The·largest·element·is·:·78⏎

TEST CASE 2
Enter·how·many·values·you·want·to·read·:·4
Enter·4·values·:·-5 -12 -3 -20
The·largest·element·is·:·-3⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, large;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >>              // Read the elements here
    }
```
    large =             // Initialize with the first element
    for (i = 1; i < n; i++) {
        if (  ) {           // complete the condition here
                            // complete the code here
        }
    }
    // print the output
```cpp
    cout << "The largest element is : " <<  << endl;
}
```

### Q2. Complete the below code which counts how many even values and how many odd values are present
in the given array.
Topic: Array
Problem Statement
Complete the below code which counts how many even values and how many odd values are present in the given
array.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·6
Enter·6·values·:·11 22 33 44 55 66
Even·count·=·3⏎
Odd·count·=·3⏎

TEST CASE 2
Enter·how·many·values·you·want·to·read·:·5
Enter·5·values·:·2 4 6 8 10
Even·count·=·5⏎
Odd·count·=·0⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, ecount = 0, ocount = 0;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >> a[i];
    }
```
    for (  ) {          // complete the code here
        if (  ) {   // condition to test an even value
                        // complete the code here
        }
        else {
                        // complete the code here
        }
    }
```cpp
    cout << "Even count = " <<  << endl;   // print the output
    cout << "Odd count = " <<  << endl;    // print the output
}
```

### Q3. Complete the missing code below which reverses the elements of an array within the same array.
Topic: Array

Problem Statement
Complete the missing code below which reverses the elements of an array within the same array. A second array
must not be used.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·5
Enter·5·values·:·10 20 30 40 50
The·array·after·reversing·:·50·40·30·20·10·⏎

TEST CASE 2
Enter·how·many·values·you·want·to·read·:·4
Enter·4·values·:·7 14 21 28
The·array·after·reversing·:·28·21·14·7·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, temp;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >> a[i];
    }
    for (i = 0; i <  ; i++) {   // complete the condition here
        temp = a[i];
```
        a[i] =  ;               // complete the code here
             = temp;            // complete the code here
    }
```cpp
    cout << "The array after reversing : ";
```
    for (  ) {                  // complete the code here
    }
```cpp
    cout << endl;
}
```

### Q4. Complete the missing code below which reads a matrix of order rows x cols and prints its transpose.
Topic: Array
Problem Statement
Complete the missing code below which reads a matrix of order rows x cols and prints its transpose.
TEST CASE 1
Enter·row·and·column·sizes·:·2 3

Enter·6·values·:·1 2 3 4 5 6
The·transpose·matrix·is⏎
1·4·⏎
2·5·⏎
3·6·⏎

TEST CASE 2
Enter·row·and·column·sizes·:·3 1
Enter·3·values·:·5 7 9
The·transpose·matrix·is⏎
5·7·9·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[5][5], i, j, rows, cols;
    cout << "Enter row and column sizes : ";
    cin >> rows >> cols;
    cout << "Enter " << rows * cols << " values : ";
    for (i = 0; i < rows; i++) {
        for (j = 0; j < cols; j++) {
            cin >> a[i][j];
        }
    }
    cout << "The transpose matrix is\n";
```
    for (  ) {          // complete the code here
        for (  ) {      // complete the code here
```cpp
            cout <<     // print the element in the transposed order
        }
        cout << "\n";
    }
}
```

### Q5. Fill the code below to insert a value at a given position of an array.
Topic: Array
Problem Statement
Fill the code below to insert a value at a given position of an array. The position is counted from 1.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·5
Enter·5·values·:·10 20 30 40 50
Enter·the·position·and·the·value·to·insert·:·3 99
The·array·after·insertion·:·10·20·99·30·40·50·⏎

TEST CASE 2
Enter·how·many·values·you·want·to·read·:·3
Enter·3·values·:·1 2 3
Enter·the·position·and·the·value·to·insert·:·1 55
The·array·after·insertion·:·55·1·2·3·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, pos, value;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >> a[i];
    }
    cout << "Enter the position and the value to insert : ";
    cin >> pos >> value;
    for (i = n; i >= pos; i--) {
```
        // Shift the element one position to the right
    }
    // Fill the code to place the value at the given position
    n =  ;              // complete the code here
```cpp
    cout << "The array after insertion : ";
    for (i = 0; i < n; i++)
        cout << a[i] << " ";
    cout << endl;
}
```

### Q6. Complete the below code which exchanges the values of two variables through a function that
receives the addresses of those variables.
Topic: Pointers
Problem Statement
Complete the below code which exchanges the values of two variables through a function that receives the
addresses of those variables.
TEST CASE 1
Enter·two·int·values·:·15 25
Before·swapping·:·a·=·15·b·=·25⏎
After·swapping·:·a·=·25·b·=·15⏎

TEST CASE 2
Enter·two·int·values·:·-8 40
Before·swapping·:·a·=·-8·b·=·40⏎
After·swapping·:·a·=·40·b·=·-8⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
```
void swapValues(  ) {       // Declare the pointer parameters here
    // Fill the code to exchange the two values
}
```cpp
int main() {
    int a, b;
    cout << "Enter two int values : ";
    cin >> a >> b;
    cout << "Before swapping : a = " << a << " b = " << b << endl;
```
    swapValues(  );         // Pass the addresses of a and b
```cpp
    cout << "After swapping : a = " <<  << " b = " <<  << endl;
}
```

### Q7. Fill in the missing code in the below program which finds the sum and the average of n array
elements.
Topic: Pointers
Problem Statement
Fill in the missing code in the below program which finds the sum and the average of n array elements. The
elements must be accessed only through the base address of the array.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·5
Enter·5·values·:·10 20 30 40 50
Sum·of·the·elements·=·150⏎
Average·of·the·elements·=·30⏎

TEST CASE 2
Enter·how·many·values·you·want·to·read·:·4
Enter·4·values·:·5 10 15 22
Sum·of·the·elements·=·52⏎
Average·of·the·elements·=·13⏎

C++ CODE
```cpp
#include <iostream>

using namespace std;
int main() {
    int a[20], i, n, sum = 0;
    float avg;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >> *(a + i);
    }
    for (i = 0; i < n; i++) {
```
        sum =  ;    // Add the element using the base address
    }
    avg =  ;            // complete the code here
    // print the output
```cpp
    cout << "Sum of the elements = " <<  << endl;
    cout << "Average of the elements = " <<  << endl;
}
```

### Q8. Complete the missing code below and observe how the same value is accessed through a single
pointer and through a double pointer.
Topic: Pointers
Problem Statement
Complete the missing code below and observe how the same value is accessed through a single pointer and
through a double pointer. The value of info must finally be doubled by using the double pointer only.
TEST CASE 1
Enter·a·value·:·45
Value·of·info·=·45⏎
Value·through·single·pointer·=·45⏎
Value·through·double·pointer·=·45⏎
Value·of·info·after·modification·=·90⏎

TEST CASE 2
Enter·a·value·:·7
Value·of·info·=·7⏎
Value·through·single·pointer·=·7⏎
Value·through·double·pointer·=·7⏎
Value·of·info·after·modification·=·14⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {

int info;
    int *p;

                        // Declare a double pointer q here
    cout << "Enter a value : ";
    cin >> info;
```
    p =  ;              // Assign the address of info
    q =  ;              // Assign the address of p
```cpp
    cout << "Value of info = " <<  << endl;
    cout << "Value through single pointer = " <<  << endl;
    cout << "Value through double pointer = " <<  << endl;

    // Double the value of info through the double pointer
    cout << "Value of info after modification = " <<  << endl;
}
```

### Q9. Identify the errors in the given code and correct them so that the program produces the output
shown in the test case.
Topic: Pointers
Problem Statement
Identify the errors in the given code and correct them so that the program produces the output shown in the test
case. The array elements must be accessed through the pointer p.
TEST CASE 1
Sum·of·the·elements·=·30⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[5] = {2, 4, 6, 8, 10};
    int *p, i, sum = 0;
    p = &a;
    for (i = 0; i <= 5; i++) {
        sum = sum + *(p + i);
    }
    cout << "Sum of the elements = " << *sum << endl;
}
```

### Q10. Complete the missing code below which counts the number of vowels present in a given string.
Topic: Pointers

Problem Statement
Complete the missing code below which counts the number of vowels present in a given string. The characters
must be accessed through a character pointer and the subscript operator must not be used. The string is read as a
single word in lower case.
TEST CASE 1
Enter·a·string·:·programming
Number·of·vowels·=·3⏎

TEST CASE 2
Enter·a·string·:·education
Number·of·vowels·=·5⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    char str[50];
    char *p;
    int count = 0;
    cout << "Enter a string : ";
    cin >> str;
```
    p =  ;          // Assign the base address of str
    while (  ) {    // condition to reach the end of string
        if (  ) {   // complete the condition to test a vowel
                    // complete the code here
        }
                    // move the pointer to the next character
    }
```cpp
    cout << "Number of vowels = " <<  << endl;   // print the output
}
```

### Q11. Complete the missing code below which prints an array of elements.
Topic: Array
Problem Statement
Complete the missing code below which prints an array of elements.
TEST CASE 1
The·value·in·arr[0]·:·10⏎
The·value·in·arr[1]·:·20⏎
The·value·in·arr[2]·:·9⏎
The·value·in·arr[3]·:·99⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int arr[10];
```
    arr[0] = // Assign arr[0] with 10
    arr[1] = // Assign arr[0] with 20
    arr[2] = // Assign arr[0] with 9
    arr[3] = // // Assign arr[0] with 99
```cpp
    cout << "The value in arr[0] : " <<  << endl; // print the output
    cout << "The value in arr[1] : " <<  << endl; // print the output
    cout << "The value in arr[2] : " <<  << endl; // print the output
    cout << "The value in arr[3] : " <<  << endl; // print the output
}
```

### Q12. Complete the below code which read and print one dimension array elements.
Topic: Array
Problem Statement
Complete the below code which read and print one dimension array elements.
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·4
Enter·4·values·:·10 20 33 44
The·array·elements·are·:·10·20·33·44·

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[10], i, n;
    cout << "Enter how many values you want to read : ";
    cin >> // Read the input elements
    cout << "Enter " << n << " values : ";
```
    for ( ) { // complete the code here
    }
```cpp
    cout << "The array elements are : ";
```
    for ( ) { // complete the code here
    }
}

### Q13. Complete the missing code below and understand how array elements can be accessed by using
base address
Topic: Array
Problem Statement
Complete the missing code below and understand how array elements can be accessed by using base address
TEST CASE 1
Enter·how·many·values·you·want·to·read·:·4
Enter·4·values·:·12 13 14 15
The·array·elements·are·:·12·13·14·15·

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[10], i, n;
    cout << "Enter how many values you want to read : ";
    cin >> n;
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
        cin >> *(a + i);
    }
    cout << "The array elements are : ";
    for ( ) {
```
        // complete the code here and print the output by using base address
    }
}

### Q14. Complete the missing code below
Topic: Array
Problem Statement
Complete the missing code below
TEST CASE 1
Enter·row·and·column·sizes·:·3 2
Enter·6·values·:·4 2 3 6 8 5
The·given·matrix·is⏎
4·2·⏎
3·6·⏎
8·5·⏎

TEST CASE 2
Enter·row·and·column·sizes·:·1 3
Enter·3·values·:·-1 -2 -3
The·given·matrix·is⏎
-1·-2·-3·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[5][5], i, j, rows, cols;
    cout << "Enter row and column sizes : ";
    cin >> rows >> cols;
    cout << "Enter " << rows * cols << " values : ";
```
    for ( ) { // complete the code here
        for ( ) { // complete the code here
```cpp
            cin >>  // complete the code here
        }
    }
    cout << "The given matrix is\n";
```
    for ( ) { // complete the code here
        for ( ) { // complete the code here
```cpp
            cout <<  << " "; // complete the code here
        }
        cout << "\n";
    }
}
```

### Q15. What is the output for the following code
Topic: Array
Problem Statement
What is the output for the following code
C++ CODE
```cpp
#include
using namespace std;
int main() {
    int a[5] = {1, 2}, i, j;
    cout << "One-dimension initialization result : ";
    for (i = 0; i < 5; i++) {
        cout << a[i] << " ";
    }
    int arr[3][2] = {5, 6, 7};
    cout << "\nTwo-dimension initialization result is :\n";
    for (i = 0; i < 3; i++) {
        for (j = 0; j < 2; j++) {

cout << arr[i][j] << " ";
        }
        cout << "\n";
    }
}
```

 One-dimension initialization result : 1 2 0 0
Two-dimension initialization result is :
5 6
0 0
0 0

 One-dimension initialization result : 1 2 0 0 0
Two-dimension initialization result is :
5 6
7 0
0 0

 One-dimension initialization result : 1 2 1 2 1
Two-dimension initialization result is :
5 6
7 5
6 7

 None of the above

### Q16. Fill the code below to insert an element ele into arr at index pos.
Topic: Array
Problem Statement
Fill the code below to insert an element ele into arr at index pos.
TEST CASE 1
Enter·the·number·of·elements·in·the·array:·5
Enter·element·1:·10
Enter·element·2:·20
Enter·element·3:·30
Enter·element·4:·40
Enter·element·5:·50
Enter·the·element·to·be·inserted:·35
Enter·the·position·(index):·3
Before·insertion:·10→20→30→40→50→⏎
After·insertion:·10→20→30→35→40→50→⏎

TEST CASE 2
Enter·the·number·of·elements·in·the·array:·5
Enter·element·1:·1
Enter·element·2:·2
Enter·element·3:·4
Enter·element·4:·5
Enter·element·5:·6
Enter·the·element·to·be·inserted:·3
Enter·the·position·(index):·2
Before·insertion:·1→2→4→5→6→⏎
After·insertion:·1→2→3→4→5→6→⏎

TEST CASE 3
Enter·the·number·of·elements·in·the·array:·5
Enter·element·1:·1
Enter·element·2:·2
Enter·element·3:·3
Enter·element·4:·4
Enter·element·5:·1
Enter·the·element·to·be·inserted:·3
Enter·the·position·(index):·2
Before·insertion:·1→2→3→4→1→⏎
After·insertion:·1→2→3→3→4→1→⏎

C++ CODE
```cpp
#include<iostream>
using namespace std;
int main() {
    int arr[20];
    int j =0, N, ele, pos;
    cout << "Enter the number of elements in the array: ";
    cin >> N;
    for (j = 0; j < N; j++) {
        cout << "Enter element " << (j+1) << ": ";
        cin >> arr[j];
    }
    cout << "Enter the element to be inserted: ";
    cin >> ele;
    cout << "Enter the position (index): ";
    cin >> pos;
    cout << "Before insertion: ";
    for (j = 0; j < N; j++) {
        cout << arr[j] << "\t";
    }
    cout << "\n";

    // Fill the code to perform the insertion of ele into arr at index pos.
    cout << "After insertion: ";
    for (j = 0; j < N; j++) {
        cout << arr[j] << "\t";

}
    cout << "\n";
}
```

### Q17. Fill the code below to delete an element from the specified position pos.
Topic: Array
Problem Statement
Fill the code below to delete an element from the specified position pos.
TEST CASE 1
Enter·the·number·of·elements·in·the·array:·5
Enter·element·1:·10
Enter·element·2:·20
Enter·element·3:·30
Enter·element·4:·40
Enter·element·5:·50
Enter·the·position·(index)·to·be·deleted:·2
Before·deletion:·10→20→30→40→50→⏎
After·deletion:·10→20→40→50→⏎

TEST CASE 2
Enter·the·number·of·elements·in·the·array:·3
Enter·element·1:·1
Enter·element·2:·2
Enter·element·3:·3
Enter·the·position·(index)·to·be·deleted:·2
Before·deletion:·1→2→3→⏎
After·deletion:·1→2→⏎

TEST CASE 3
Enter·the·number·of·elements·in·the·array:·5
Enter·element·1:·2
Enter·element·2:·3
Enter·element·3:·1
Enter·element·4:·4
Enter·element·5:·5
Enter·the·position·(index)·to·be·deleted:·4
Before·deletion:·2→3→1→4→5→⏎
After·deletion:·2→3→1→4→⏎

TEST CASE 4
Enter·the·number·of·elements·in·the·array:·4
Enter·element·1:·3

Enter·element·2:·2
Enter·element·3:·1
Enter·element·4:·4
Enter·the·position·(index)·to·be·deleted:·0
Before·deletion:·3→2→1→4→⏎
After·deletion:·2→1→4→⏎

C++ CODE
```cpp
#include<iostream>
using namespace std;
int main() {
    int arr[20];
    int j =0, N, pos;
    cout << "Enter the number of elements in the array: ";
    cin >> N;
    for (j = 0; j < N; j++) {
        cout << "Enter element " << j+1 << ": ";
        cin >> arr[j];
    }
    cout << "Enter the position (index) to be deleted: ";
    cin >> pos;
    cout << "Before deletion: ";
    for (j = 0; j < N; j++) {
        cout << arr[j] << "\t";
    }
    cout << "\n";

    // Fill the code to delete an element from a given position in the array.
    cout << "After deletion: ";
    for (j = 0; j < N; j++) {
        cout << arr[j] << "\t";
    }
    cout << "\n";
}
```

### Q18. Fill the code below to search for an element in the array.
Topic: Array
Problem Statement
Fill the code below to search for an element in the array.
Sample input output
Sample input output -1
Enter the number of elements in the array: 4
Enter element 1: 10
Enter element 2: 20
Enter element 3: 30

Enter element 4: 40
Enter the element to be searched: 20
Element 20 found at index 1
Sample input output -2
Enter the number of elements in the array: 3
Enter element 1: 1
Enter element 2: 2
Enter element 3: 3
Enter the element to be searched: 4
Element not found
TEST CASE 1
Enter·the·number·of·elements·in·the·array:·3
Enter·element·1:1
Enter·element·2:2
Enter·element·3:3
Enter·the·element·to·be·searched:·4
Element·not·found⏎

TEST CASE 2
Enter·the·number·of·elements·in·the·array:·4
Enter·element·1:10
Enter·element·2:20
Enter·element·3:30
Enter·element·4:40
Enter·the·element·to·be·searched:·20
Element·20·found·at·index·1

C++ CODE
```cpp
#include<iostream>
using namespace std;
int main() {
    int arr[20];
    int j = 0, N, ele;
    cout << "Enter the number of elements in the array: ";
    cin >> N;
    for (j = 0; j < N; j++) {
        cout << "Enter element " << (j+1) <<":";
        cin >> arr[j];
    }
    cout << "Enter the element to be searched: ";
    cin >> ele;
```
    // Fill the code to find if ele is found in the array (arr) or not.
}

### Q19. Fill the code below to update the element at a specified pos to ele.
Topic: Array
Problem Statement
Fill the code below to update the element at a specified pos to ele.
TEST CASE 1
Enter·the·number·of·elements·in·the·array:·3
Enter·element·1:1
Enter·element·2:2
Enter·element·3:3
Enter·the·position·(index)·to·be·updated:·1
Enter·the·new·value:·65
Before·updation:·1→2→3→⏎
After·updation:·1→65→3→⏎

TEST CASE 2
Enter·the·number·of·elements·in·the·array:·4
Enter·element·1:6
Enter·element·2:4
Enter·element·3:85
Enter·element·4:32
Enter·the·position·(index)·to·be·updated:·1
Enter·the·new·value:·8
Before·updation:·6→4→85→32→⏎
After·updation:·6→8→85→32→⏎

C++ CODE
```cpp
#include<iostream>
using namespace std;
int main() {
    int arr[20];
    int j = 0, N, pos, ele;
    cout << "Enter the number of elements in the array: ";
    cin >> N;
    for (j = 0; j < N; j++) {
        cout << "Enter element "<< j+1 <<":";
        cin >> arr[j];
    }
    cout << "Enter the position (index) to be updated: ";
    cin >> pos;
    cout << "Enter the new value: ";
    cin >> ele;
    cout << "Before updation: ";
    for (j = 0; j < N; j++) {

cout << arr[j] << "\t";
    }
    cout << "\n";
    //update the value with index ele
    cout << "After updation: ";
    for (j = 0; j < N; j++) {
        cout << arr[j]  << "\t";
    }
    cout << "\n";
}
```

### Q20. Complete the below code and make sure to provide int values for rows and cols which are less than
### Q5. Topic: Array
Problem Statement
Complete the below code and make sure to provide int values for rows and cols which are less than 5.
TEST CASE 1
Enter·row·and·column·sizes·:·2 2
Enter·4·values·:·1 2 3 6
The·given·matrix·is⏎
1·2·⏎
3·6·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int num[5][5], i, j, rows, cols;
    cout << "Enter row and column sizes : ";
    // Read rows and columns;
    cout << "Enter " << rows * cols << " values : ";
```
    // Write your code here read the array elements using base address
    for (   ) {
        for (  ) {
```cpp
            cin >> *(   );
        }
    }
    cout << "The given matrix is\n";
```
    // Print the array elements using base address
    for ( ) {
        for ( ) {
```cpp
            cout << *( ) << " ";
        }
        cout << "\n";
    }

}
```

### Q21. Fill in the missing code in the below sample code to find the multiplication of two matrices.
Topic: Array
Problem Statement
Fill in the missing code in the below sample code to find the multiplication of two matrices.

In the main() function read a two two-dimensional array of elements and then find the multiplication of two
matrices.

The logic is
 First check the column size of first matrix and row size of second matrix are equal or not.
 If the sizes are not equal then print "multiplication is not possible" and stop the process.
 If the sizes are equal then use three for loops to multiply the elements of two matrices and finally print the
result.
TEST CASE 1
Enter·the·row·&·column·sizes·of·matrix-1·:·2 3
Enter·matrix-1·6·elements·:·1 2 3 4 5 6
Enter·the·row·&·column·sizes·of·matrix-2·:·3 2
Enter·matrix-2·6·elements·:·1 2 3 4 5 6
The·given·matrix-1·is⏎
1·2·3·⏎
4·5·6·⏎
The·given·matrix-2·is⏎
1·2·⏎
3·4·⏎
5·6·⏎
Multiplication·of·two·matrices·is⏎
22·28·⏎
49·64·⏎

TEST CASE 2
Enter·the·row·&·column·sizes·of·matrix-1·:·2 2
Enter·matrix-1·4·elements·:·1 2 3 4
Enter·the·row·&·column·sizes·of·matrix-2·:·3 2
Enter·matrix-2·6·elements·:·1 2 3 4 5 6
The·given·matrix-1·is⏎
1·2·⏎
3·4·⏎
The·given·matrix-2·is⏎
1·2·⏎
3·4·⏎

5·6·⏎
Multiplication·is·not·possible⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int i, j, k, m, n, p, q;
    int a[5][5], b[5][5], c[5][5];
    cout << "Enter the row & column sizes of matrix-1 : ";
    cin >> m >> n;
    cout << "Enter matrix-1 " << m * n << " elements : ";
```
    for ( ) { // Complete the code in for
        for ( ) { // Complete the code in for
```cpp
            cin >> a[i][j];
        }
    }
    cout << "Enter the row & column sizes of matrix-2 : ";
    cin >> p >> q;
    cout << "Enter matrix-2 " << p * q << " elements : ";
```
    for ( ) { // Complete the code in for
        for ( ) { // Complete the code in for
```cpp
            cin >> b[i][j];
        }
    }
    cout << "The given matrix-1 is\n";

    // Write the code to display Matrix-1 elements
    cout << "The given matrix-2 is\n";
```
    // Write the code to display Matrix-2 elements
    if ( ) { // Write the condition part
        for ( ) { // Complete the code in for
            for ( ) { // Complete the code in for
                c[i][j] = ; // Complete the statement
                for ( ) { // Complete the code in for
                    c[i][j] = ;// Complete the statement
                }
            }
        }
```cpp
        cout << "Multiplication of two matrices is\n";
```
        // Write the code to display resultant matrix elements
    } else {
```cpp
        cout << "Multiplication is not possible\n";
    }
}
```

### Q22. Fill in the missing code in the below code to search an element from the list of elements using linear
search process.
Topic: Array

Problem Statement
Fill in the missing code in the below code to search an element from the list of elements using linear search process.
TEST CASE 1
Enter·value·of·n·:·4
Enter·array·elements·:·34 76 24 89
Enter·key·element·:·24
The·key·element·24·is·found·at·the·position·:·2⏎

TEST CASE 2
Enter·value·of·n·:·3
Enter·array·elements·:·22 77 44
Enter·key·element·:·55
The·Key·element·55·is·not·found·in·the·array⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, key, flag = 0, pos;
    cout << "Enter value of n : ";
    cin ; // Complete the statement
    cout << "Enter array elements : ";
```
    for () { // Compelete the code in for loop
```cpp
        cin ; // Complete the statement
    }
    cout << "Enter key element : ";
    cin >> key;
```
    for ( ) { // Compelete the code in for loop
        if ( ) { // Write the condition in if
            flag = ; // Complete the statement
            pos = ; // Complete the statement
```cpp
            break;
        }
    }
```
    if ( ) { // Write the condition
```cpp
        cout << "The key element " << key << " is found at the position : " << pos << "\n";
    } else {
        cout << "The Key element " << key << " is not found in the array\n";
    }
}
```

### Q23. Fill in the missing code in the below code to search an element from a given list of elements using
binary search process.
Topic: Array

Problem Statement
Fill in the missing code in the below code to search an element from a given list of elements using binary search
process.
TEST CASE 1
Enter·value·of·n·:·6
Enter·array·elements·:·2 6 4 7 3 1
Enter·key·element·:·7
After·sorting·the·elements·in·the·array·:·1·2·3·4·6·7·⏎
The·key·element·7·is·found·at·the·position·:·5⏎

TEST CASE 2
Enter·value·of·n·:·4
Enter·array·elements·:·24 92 74 54
Enter·key·element·:·44
After·sorting·the·elements·in·the·array·:·24·54·74·92·⏎
The·key·element·44·is·not·found·in·the·array⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, j, n, key, flag = 0, low, high, mid, temp;
    cout << "Enter value of n : ";
    cin >> n;
    cout << "Enter array elements : ";
```
    for () { // Write the code in for loop
```cpp
        cin ; // Complete the statement
    }
    cout << "Enter key element : ";
    cin >> key;
```
    for () { // Write the code in for loop
        for () { // Write the code in for loop
            if () { // Write the condition
                // Write the statements to swap elements
            }
        }
    }
```cpp
    cout << "After sorting the elements in the array : ";
```
    for () { // Write the code in for loop
```cpp
        cout << a[i] << " ";
    }
    cout << "\n";
```
    low = ; // Complete the statement
    high = ; // Complete the statement
    while () { // Write the condition
        mid =  ; // Complete the statement
        if () { // Write the condition
```cpp
            flag = 1;

break;
```
        } else if () { // Write the condition
            low = ; // Complete the statement
        } else if () { // Write the condition
            high = ; // Complete the statement
        }
    }
    if () { // Write the condition
```cpp
        cout << "The key element " << key << " is found at the position : " << mid << endl;
    } else {
        cout << "The key element " << key << " is not found in the array\n";
    }
}
```

### Q24. Write a C++ program to arrange the elements in ascending order using the bubble sort technique.
Topic: Array
Problem Statement
Write a C++ program to arrange the elements in ascending order using the bubble sort technique.
TEST CASE 1
Enter·value·of·n·:·5
Enter·array·elements·:·4 6 5 3 1
Before·sorting·the·elements·in·the·array·:·4·6·5·3·1·⏎
After·sorting·the·elements·in·the·array·:·1·3·4·5·6·⏎

TEST CASE 2
Enter·value·of·n·:·4
Enter·array·elements·:·44 55 22 33
Before·sorting·the·elements·in·the·array·:·44·55·22·33·⏎
After·sorting·the·elements·in·the·array·:·22·33·44·55·⏎

TEST CASE 3
Enter·value·of·n·:·5
Enter·array·elements·:·34 24 67 13 28
Before·sorting·the·elements·in·the·array·:·34·24·67·13·28·⏎
After·sorting·the·elements·in·the·array·:·13·24·28·34·67·⏎

### Q25. Fill in the missing code in the below code to arrange the elements in ascending order using the
insertion sort technique.
Topic: Array

Problem Statement
Fill in the missing code in the below code to arrange the elements in ascending order using the insertion sort
technique.
TEST CASE 1
Enter·value·of·n·:·6
Enter·array·elements·:·12 56 32 9 78 65
Before·sorting·the·elements·in·the·array·:·12·56·32·9·78·65·⏎
After·sorting·the·elements·in·the·array·:·9·12·32·56·65·78·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, j, temp, pos;
    cout << "Enter value of n : ";
    cin >> n;
    cout << "Enter array elements : ";
```
    for () { // Write the code in for loop
```cpp
        cin ; // Complete the statement
    }
    cout << "Before sorting the elements in the array : ";
    for (i = 0; i < n; i++) { // Write the code in for loop
        cout << a[i] << " ";
    }
```
    for () { // Write the code in for loop
        temp ; // Complete the statement
        for () { // Write the code in for loop
            if() { // Write the condition
                // Write statements to swap
            }
        }
    }
```cpp
    cout << "\nAfter sorting the elements in the array : ";
```
    for () { // Write the code in for loop
```cpp
        cout << a[i] << " ";
    }
    cout << "\n";
}
```

### Q26. Fill in the missing code in the below code to arrange the elements in ascending using the selection
sort largest element method.
Topic: Array

Problem Statement
Fill in the missing code in the below code to arrange the elements in ascending using the selection sort largest
element method.
TEST CASE 1
Enter·value·of·n·:·5
Enter·array·elements·:·22 66 11 44 333
Before·sorting·the·elements·in·the·array·:·22·66·11·44·333·⏎
After·sorting·the·elements·in·the·array·:·11·22·44·66·333·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, j, large, index;
    cout << "Enter value of n : ";
    cin >> n;
    cout << "Enter array elements : ";
```
    for () { // Write the code  in for loop
```cpp
        cin ; // Complete the statement
    }
    cout << "Before sorting the elements in the array : ";
```
    for () { // Write the code  in for loop
```cpp
        cout << a[i] << " ";
    }
```
    for () { // Write the code  in for loop
        large = ; // Complete the statement
        index = ; // Complete the statement
        for () { // Write the code  in for loop
            if () { // Write the condition
                large = ; // Complete the statement
                index = ; // Complete the statement
            }
        }
        a[index] = ; // Complete the statement
        a[i] = ; // Complete the statement
    }
```cpp
    cout << "\nAfter sorting the elements in the array : ";
    for (i = 0; i < n; i++) {
        cout << a[i] << " ";
    }
    cout << "\n";
}
```

### Q27. Fill in the missing code the below code to arrange the elements in ascending order using the
selection sort smallest element method.
Topic: Array

Problem Statement
Fill in the missing code the below code to arrange the elements in ascending order using the selection sort smallest
element method.
TEST CASE 1
Enter·value·of·n·:·5
Enter·array·elements·:·55 33 66 44 22
Before·sorting·the·elements·in·the·array·:·55·33·66·44·22·⏎
After·sorting·the·elements·in·the·array·:·22·33·44·55·66·

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a[20], i, n, j, small, index;
    cout << "Enter value of n : ";
    cin >> n;
    cout << "Enter array elements : ";
```
    for () { // Write the code in for loop
```cpp
        cin ; // Complete the statement
    }
    cout << "Before sorting the elements in the array : ";
```
    for () { // Write the code in for loop
```cpp
        cout << a[i] << " ";
    }
```
    for () { // Write the code in for loop
        small =  ; // Complete the statement
        index = ; // Complete the statement
        for () { // Write the code in for loop
            if () { // Write the condition
                small = ; // Complete the statement
                index = ; // Complete the statement
            }
        }
        a[index] = ; // Complete the statement
        a[i] = ; // Complete the statement
    }
```cpp
    cout << "\nAfter sorting the elements in the array : ";
    for () {
        cout << a[i] << " ";
    }
    cout << "\n";
}
```

### Q28. Fill in the missing code so that it produces the desired result.
Topic: Array

Problem Statement
Fill in the missing code so that it produces the desired result.
TEST CASE 1
Enter·array·size·:·5
Enter·5·elements·:·34 67 12 45 22
Before·sorting·the·elements·are·:·34·67·12·45·22·⏎
After·sorting·the·elements·are·:·12·22·34·45·67·⏎

TEST CASE 2
Enter·array·size·:·8
Enter·8·elements·:·77 55 22 44 99 33 11 66
Before·sorting·the·elements·are·:·77·55·22·44·99·33·11·66·⏎
After·sorting·the·elements·are·:·11·22·33·44·55·66·77·99·⏎

C++ CODE
```cpp
void display(int arr[15], int n) {
    int i;
```
    for () // Complete the code in for
```cpp
        cout << arr[i] << " ";
    cout << "\n";
}
void merge(int arr[15], int low, int mid, int high) {
    int i = low, h = low, j = mid + 1, k, temp[15];
```
    while () { // Write the condition
        if () { // Write the condition
            temp[i] = ; // Assign the value
```cpp
            h++;
        } else {
```
            temp[i] = ; // Assign the value
```cpp
            j++;
        }
        i++;
    }
```
    if () { // Write the condition
        for () { // Complete the code in for
            temp[i] = ; // Assign the value
```cpp
            i++;
        }
    } else {
```
        for () { // Complete the code in for
            temp[i] = ; // Assign the value
```cpp
            i++;
        }
    }
```
    for () { // Complete the code in for
        arr[k] = ; // Assign the value
    }
}

void splitAndMerge(int arr[15], int low, int high) {
    if () { // Write the condition
        int mid = ; // Assign the value
```cpp
        splitAndMerge(arr, low, mid);
        splitAndMerge(arr, mid + 1, high);
        merge(arr, low, mid, high);
    }
}
```

### Q29. Fill in the missing code so that it produces the desired result.
Topic: Array
Problem Statement
Fill in the missing code so that it produces the desired result.
TEST CASE 1
Enter·array·size·:·5
Enter·5·elements·:·23 45 67 89 12
Before·sorting·the·elements·are·:·23·45·67·89·12·⏎
After·sorting·the·elements·are·:·12·23·45·67·89·⏎

TEST CASE 2
Enter·array·size·:·6
Enter·6·elements·:·90 80 60 40 20 70
Before·sorting·the·elements·are·:·90·80·60·40·20·70·⏎
After·sorting·the·elements·are·:·20·40·60·70·80·90·⏎

TEST CASE 3
Enter·array·size·:·8
Enter·8·elements·:·12 32 55 76 89 34 56 90
Before·sorting·the·elements·are·:·12·32·55·76·89·34·56·90·⏎
After·sorting·the·elements·are·:·12·32·34·55·56·76·89·90·⏎

C++ CODE
```cpp
void display(int arr[15], int n) {
    int i;
    for (i = 0; i < n; i++)
        cout << arr[i] <<" ";
    cout << "\n";
}
int partition(int arr[15], int lb, int ub) {
}
void quickSort(int arr[15], int low, int high) {
}
```

### Q30. Select all the correct statements given below.
Topic: Pointers
Problem Statement
Select all the correct statements given below.
 The operator * returns the address of the variable.
 Register variables are stored in CPU registers and & and * cannot be used with them.
 The operator & can be used with any constant to refer an address of that constant.
 A pointer provides indirect access to the value of the variable whose address it points to.
 Pointers are used to store the address of dynamically allocated memory.

### Q31. Complete the below code which demonstrates the usage of pointers.
Topic: Pointers
Problem Statement
Complete the below code which demonstrates the usage of pointers.
TEST CASE 1
Enter·value·of·info·:·5
Value·in·info·=·5⏎
Value·referred·by·*intPtr·=·5⏎
Value·in·info·=·10⏎
Value·referred·by·*intPtr·=·10⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int *intPtr, info;
    cout << "Enter value of info : ";
```
    // Read the value of info
    intPtr = // Assign address of info here
```cpp
    cout << "Value in info = " <<   << endl; // Print the result
    cout << "Value referred by *intPtr = " <<  << endl; // Print the result
    *intPtr = // Add intptr and info;
    cout << "Value in info = " << << endl; // Print the result
    cout << "Value referred by *intPtr = " <<  << endl; // Print the result
}
```

### Q32. Complte the missing code below and observe the output.
Topic: Pointers
Problem Statement
Complte the missing code below and observe the output.
TEST CASE 1
sizeof·an·int·ptr·=·8⏎
sizeof·a·float·ptr·=·8⏎
sizeof·a·char·ptr·=·8⏎
sizeof·a·float·type·=·4⏎
sizeof·a·char·type·=·1⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int *a;
    float *b;
    char *c;
    cout << "sizeof an int ptr = " <<  << endl; // Print size of a
    cout << "sizeof a float ptr = " <<  << endl; // Print size of b
    cout << "sizeof a char ptr = " <<  << endl;  // Print size of c
    cout << "sizeof a float type = " <<  << endl; // Print size of *b
    cout << "sizeof a char type = " <<   << endl; // Print size of *c
}
```

### Q33. Fill in the missing code in the below program which will find out the sum of two integers using
pointers and memory management operators.
Topic: Pointers
Problem Statement
Fill in the missing code in the below program which will find out the sum of two integers using pointers and
memory management operators.
TEST CASE 1
Enter·two·int·values·:·10 20
Sum·of·given·two·integers·=·30⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {

int *a, *b;
```
    a = ; // Complete the statement for dynamic memory allocation and storing its address in a.
    b = ; // omplete the statement for dynamic memory allocation and storing its address in b.
```cpp
    cout << "Enter two int values : ";
    cin ; // Complete the statement to read the two values
    cout << "Sum of given two integers = " <<  << endl; // Complete the statement to print the
```
addition.
}

### Q34. Write a program to find the largest of two integer numbers using pointers.
Topic: Pointers
Problem Statement
Write a program to find the largest of two integer numbers using pointers.
TEST CASE 1
Enter·two·integer·values·:·34 56
The·largest·of·given·two·numbers·is·:·56⏎

TEST CASE 2
Enter·two·integer·values·:·67 66
The·largest·of·given·two·numbers·is·:·67⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {

    // Declare the pointer variables and allocate dynamic memory
    cout << "Enter two integer values : ";
    cin ; // read 2 values
    if( ) {
        cout << "The largest of given two numbers is : " <<  << endl;
    } else {
        cout << "The largest of given two numbers is : " <<  << endl;
    }
```
    // delete the dynamic memory space
}

### Q35. Fill in the missing code in the below program.
Topic: Pointers

Problem Statement
Fill in the missing code in the below program.
TEST CASE 1
Enter·n·value·:·3
Enter·3·values·:·10 20 30
The·given·array·elements·are·:·10·20·30·

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int *p, n, i;
    cout << "Enter n value : ";
    cin >> n;

    // Allocate dynamic memory
    cout << "Enter " << n << " values : ";
    for (i = 0; i < n; i++) {
```
        // Read values
    }
```cpp
    cout << "The given array elements are : ";
    for (i = 0; i < n; i++) {
        cout <<  << " "; // Print values
    }
}
```

### Q36. Fill in the missing code in the below program.
Topic: Pointers
Problem Statement
Fill in the missing code in the below program.
TEST CASE 1
Enter·row·and·column·size·:·2 2
Enter·4·matrix·elements·:·1 2 3 4
The·given·matrix·is⏎
1·2·⏎
3·4·⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int *p, m, n, i, j;

cout << "Enter row and column size : ";
    cin >> m >> n;

    // Allocate dynamic memory
    cout << "Enter " << m * n << " matrix elements : ";
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
```
            // Read values
        }
    }
```cpp
    cout << "The given matrix is\n";
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            cout <<  << " "; // Print Values
        }
        cout << "\n";
    }
}
```

### Q37. Complete the below code to understand the usage of a double pointer.
Topic: Pointers
Problem Statement
Complete the below code to understand the usage of a double pointer.
TEST CASE 1
Enter·c·:·22
Accessing·through·double·pointer·the·given·value·=·22⏎
Accessing·through·single·pointer·the·given·value·=·22⏎
The·given·value·=·22⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int **a, *b, c;
    cout << "Enter c : ";
    cin >> c;
```
    b = // Assign address of c
    a = // Assign address of b
```cpp
    cout << "Accessing through double pointer the given value = " <<  << endl; // complete the code
    cout << "Accessing through single pointer the given value = " <<  << endl; // complete the code
    cout << "The given value = " <<  << endl; // complete the code
}
```

### Q38. Write a program to illustrate scope resolution, new and delete Operators.
Topic: Pointers
Problem Statement
Write a program to illustrate scope resolution, new and delete Operators.

Declare a global variable of int type and assign a value 25 to the variable.

Declare a pointer variable of int type with the same name as global variable, allocate dynamic memory using new
and read the value by using cin.

Display the global variable value, addition value of the global variable value and the value of the pointer variable.
Finally, delete the dynamic memory.

At the time of execution, the program should print the message on the console as:
Enter a value :
For example, if the user gives the input as:
Enter a value : 10
then the program should print the result as:
Global variable value : 25
Addition of global and local variable : 35
TEST CASE 1
Enter·a·value·:·33
Global·variable·value·:·25⏎
Addition·of·global·and·local·variable·:·58⏎

### Q39. Understand the above example and complete the missing code below to learn how the array of
pointers should be used in polymorphism.
Topic: Pointers
Problem Statement
Understand the above example and complete the missing code below to learn how the array of pointers should be
used in polymorphism.
TEST CASE 1
n·:·3
value·in·base·class·3⏎
n·:·3
value·in·derived-1·class·9⏎
n·:·3

value·in·derived-1·class·27⏎
n·:·3
value·in·derived-1·class·81⏎

C++ CODE
// Complete the missing code
```cpp
#include <iostream>
using namespace std;
class Base {
```
    public:
        virtual void show() {
```cpp
            int n;
            cout << "n : ";
            cin >> n;
            cout << "value in base class " << n << endl;
        }
};
class Derived1 : public Base {
```
    public:
        void show() {
```cpp
            int n;
            cout << "n : ";
            cin >> n;
            cout << "value in derived-1 class " << n*n << endl;
        }
};
class Derived2 : public Base {
```
    public:
        void show() {
```cpp
            int n;
            cout << "n : ";
            cin >> n;
            cout << "value in derived-1 class " << n*n*n << endl;
        }
};
class Derived3 : public Base {
```
    public:
        void show() {
```cpp
            int n;
            cout << "n : ";
            cin >> n;
            cout << "value in derived-1 class " << n*n*n*n << endl;
        }
};
int main() {

    // Complete the missing code here
    return 0;
}
```

### Q40. See and retype the below code to understand how a new operator works.
Topic: Pointers
Problem Statement
See and retype the below code to understand how a new operator works. Fill the missing code here to get the
output as give
C++ CODE
```cpp
#include
using namespace std;
int main() {
```
    int *p =   ; // Write here
```cpp
    *p = 18;
    if (p == NULL) {
        cout << "Memory not allocated\n";
    } else {
        cout << "Memory allocated\n";
    }
    cout << "Given value = " << *p << "\n";
}
```

Output
Memory allocated
Given value = 18

### Q41. Understand the above example and complete the missing given code.
Topic: Pointers
Problem Statement
Understand the above example and complete the missing given code.
TEST CASE 1
value·:·99
Given·value·=·99⏎
Memory·allocated·to·an·array⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int value;
    cout << "value : ";
    cin >> value;
```
    // Write your code here
}

### Q42. Identify the errors in the given code and correct them.
Topic: Pointers
Problem Statement
Identify the errors in the given code and correct them. Use new and delete operators at appropriate positions.
TEST CASE 1
Given·Value·:·75.25⏎
Given·array·values·:·10.25·20.55⏎

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    float *p =  float(75.25);
    cout << "Given Value : " << *p << endl;
    Delete p;
    p =  float [2];
    *(p + 0) = 10.25;
    *(p + 1) = 20.55;
    cout << "Given array values : " << *(p + 0) << " " << *(p + 1) << endl;
    Delete[] p;
}
```

### Q43. Choose the correct options from the below
Topic: Pointers
Problem Statement
Choose the correct options from the below
 A null pointer is a pointer that points nothing
 The wild pointer points to arbitrary memory locations

### Q44. Fill in the missing code in the below program to print the correct values.
Topic: Pointers
Problem Statement
Fill in the missing code in the below program to print the correct values.

C++ CODE
```cpp
#include <iostream>
using namespace std;
int main() {
    int a = 7;
    float b = 7.6;
    void *p;
    p = &a;
    cout << ("Integer variable is = ", p ) << endl;
    p = &b;
    cout << ("\nFloat variable is = ",  p) );
    return 0;
}
```

### Q45. Select all the correct statements given below.
Topic: Pointers
Problem Statement
Select all the correct statements given below.
 Dangling pointer is a pointer which contains the address of a non-existing memory location.
 In the above example code,
statement deallocates the heap memory but
contains the address of that heap memory.
 Memory leakage means memory will be destroyed automatically.
 Memory leakage problem occurs while statically allocating memory.

### Q46. Write a C++ program to determine whether a given matrix is a Uniform Matrix.
Topic: Array
Problem Statement
Write a C++ program to determine whether a given matrix is a Uniform Matrix. A matrix is called a Uniform Matrix if
all its elements are either completely even or completely odd.
Note:
 0 is considered an even number.
 Negative integers follow the usual parity rules (for example, -2 is even and -3 is odd).
TEST CASE 1
Uniform·Matrix

TEST CASE 2

### Q47. Write a C++ program to count the number of prime and composite numbers in an array.
Topic: Array
Problem Statement
Write a C++ program to count the number of prime and composite numbers in an array. The program should
dynamically allocate memory for the array using pointers, read the array elements, determine whether each
element is prime or composite, and display their respective counts.
Note:
 A prime number is a positive integer greater than 1 that has exactly two distinct positive divisors: 1 and itself.
 A composite number is a positive integer greater than 1 that has more than two positive divisors.
 0 and 1 are neither prime nor composite and should not be counted.
 Dynamically allocate memory for the array using pointers.
TEST CASE 1

TEST CASE 2
6
1 8 9 11 13 15

### Q48. Write a C++ program to find the largest and the smallest elements in an array using pointers.
Topic: Pointer
Problem Statement
Write a C++ program to find the largest and the smallest elements in an array using pointers. Swap the positions of
these two elements and display the resultant array.
If the largest or smallest element occurs more than once, use the first occurrence of each element for swapping.
Note:
 If all elements are equal, the array remains unchanged.
 If the array contains only one element, print the array as it is.
TEST CASE 1
5

3 1 4 1 5
3·5·4·1·1

TEST CASE 2
3
-5 0 5
5·0·-5

### Q49. Write a C++ program to display all Armstrong numbers within a given interval.
Problem Statement
Write a C++ program to display all Armstrong numbers within a given interval. The program should read the lower
and upper limits of the interval and print all Armstrong numbers that lie within the specified range (inclusive).
An Armstrong number is a number that is equal to the sum of its digits, where each digit is raised to the power of
the total number of digits in the number.
Note: 0 and all single-digit numbers are Armstrong numbers.
TEST CASE 1
100 500
153·370·371·407

TEST CASE 2
500 900
No·Armstrong·Number

### Q50. Write a C++ program to find the common elements of two arrays using dynamic memory allocation.
Topic: Array/DMA
Problem Statement
Write a C++ program to find the common elements of two arrays using dynamic memory allocation. The program
should dynamically allocate memory for both arrays, read their elements, identify the common elements present in
both arrays, and display them.
If no common element exists, print an appropriate message.
Note: Dynamically allocate memory for both arrays using new.
TEST CASE 1
3·4·5

TEST CASE 2
No·Common·Elements

### Q51. Write a C++ program to determine whether a given square matrix is a Symmetric Matrix.
Topic: Array
Problem Statement
Write a C++ program to determine whether a given square matrix is a Symmetric Matrix. A matrix is said to be
symmetric if it is equal to its transpose, i.e., every element at position  is equal to the element at position .
Note:
 The input matrix is always a square matrix.
 A matrix is symmetric if A[i][j] = A[j][i] for every valid pair of indices.
TEST CASE 1
Symmetric·Matrix

TEST CASE 2
Not·a·Symmetric·Matrix

### Q52. Write a C++ program to insert an element into a sorted array such that the array remains sorted
after insertion.
Topic: Array
Problem Statement
Write a C++ program to insert an element into a sorted array such that the array remains sorted after insertion. The
program should read the sorted array, insert the given element at the appropriate position, and display the
updated array.
Note:
 The input array is already sorted in ascending order.
 If  is already present in the array, insert it before the first element that is greater than , maintaining the
sorted order.
TEST CASE 1
1·3·5·6·7·9

TEST CASE 2
1·2·4·6·8

### Q53. Given an array of integers and a target sum , write a C++ program to determine whether there are
any two elements in the array whose sum is equal to .
Topic: Array
Problem Statement
Given an array of integers and a target sum , write a C++ program to determine whether there are any two
elements in the array whose sum is equal to . Such a pair is called a Perfect Couple.
If multiple valid pairs exist, print the first pair found by checking the array from left to right using nested loops.
Note:
 The two elements must be from different positions in the array.
 If multiple valid pairs exist, print the first pair found while traversing the array using nested loops.
TEST CASE 1
7·3

TEST CASE 2
-2·7

### Q54. Write a C++ program to determine the type of a given square matrix.
Topic: Array
Problem Statement
Write a C++ program to determine the type of a given square matrix. The program should identify whether the
matrix is a Lower Triangular Matrix, Upper Triangular Matrix, Zero Matrix, or Just a Matrix.
Note:
 A Lower Triangular Matrix has all elements above the main diagonal equal to 0.
 An Upper Triangular Matrix has all elements below the main diagonal equal to 0.
 A Zero Matrix has all its elements equal to 0.
 If the matrix does not satisfy any of the above conditions, print "Just a Matrix".
TEST CASE 1
Lower·Triangular·Matrix

TEST CASE 2

### Q55. Write a C++ program to interchange (swap) two specified rows of a matrix.
Topic: Array
Problem Statement
Write a C++ program to interchange (swap) two specified rows of a matrix. The program should read the matrix
elements and the row numbers to be interchanged, then display the updated matrix after swapping the specified
rows.
Note:
 Row numbers are 0-based, i.e., the first row has index 0.
 If  and  are the same, the matrix remains unchanged.
 It is guaranteed that  and  are valid row indices.
TEST CASE 1

TEST CASE 2

### Q56. Frequency of Even Numbers in a Matrix
Topic: Array
Problem Statement
Write a C++ program to find the frequency (count) of even numbers in a given matrix. The program should read the
dimensions of the matrix, accept all its elements, and display the total number of even numbers present.
**Input Format:**
 The first line contains two space separated integers R and C , representing the number of rows and columns
of the matrix.
 The next R lines each contain C space-separated integers, representing the elements of the matrix.
**Output Format:**
 Print a single integer representing the frequency (count) of even numbers in the matrix.

Sample Test Cases
TEST CASE 1
2 3
1 2 3
4 5 6
3

TEST CASE 2
3 3
2 4 6
1 3 5
8 10 12
6

TEST CASE 3
1 1
7
0

TEST CASE 4
3 2
-2 -3
-4 -5
-6 -7
3

### Q57. Check Whether a Matrix is a Diagonal Matrix
Topic: Array
Problem Statement
Write a C++ program to determine whether a given square matrix is a Diagonal Matrix. A diagonal matrix is a square
matrix in which all the elements except those on the main diagonal are 0. The elements on the main diagonal can
be any integer, including 0.
Note:
 The input matrix is always a square matrix.
 The main diagonal consists of elements whose row and column indices are equal.
Example 1:
Input:
3

5 0 0
0 8 0
0 0 2

Output: Diagonal Matrix
Explanation: All non-diagonal elements are 0. Hence, it is a diagonal matrix.
Example 2:
Input:
3
1 0 0
4 2 0
0 0 3

Output: Not a Diagonal Matrix
Explanation: Element 4 is outside the main diagonal and is non-zero. Hence, it is not a diagonal matrix.
Sample Test Cases
TEST CASE 1
3
5 0 0
0 8 0
0 0 2
Diagonal·Matrix

TEST CASE 2
3
1 0 0
4 2 0
0 0 3
Not·a·Diagonal·Matrix

TEST CASE 3
1
7
Diagonal·Matrix

### Q58. Frequency of Prime Numbers in a Matrix
Topic: Array

Problem Statement
Write a C++ program to find the frequency (count) of prime numbers in a given matrix. The program should read
the dimensions of the matrix, accept all its elements, and display the total number of prime numbers present.
Note:
 A prime number is a positive integer greater than 1 that has exactly two distinct positive divisors: 1 and itself.
 Numbers less than or equal to 1 are not prime.
 Matrix elements can be positive, negative, or zero.
Sample Test Cases
TEST CASE 1
2 3
2 4 5
6 7 9
3

TEST CASE 2
3 3
11 12 13
14 15 16
17 18 19
4

TEST CASE 3
1 1
2
1

### Q59. Position of an Element in an Array Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to find the position of a given element in an array using pointers. The program should read the
array elements and the element to be searched. If the element is present, print its 1-based position in the array.
Otherwise, print "Element Not Found".
Note:
 If the element appears multiple times, print the position of its first occurrence.
 Solve the problem using pointers.

Sample Test Cases
TEST CASE 1
5
10 20 30 40 50
30
3

TEST CASE 2
4
5 10 15 20
12
Element·Not·Found

TEST CASE 3
1
5
5
1

### Q60. Elements at Even Positions of an Array Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to print the elements present at the even positions of an array using pointers. The program
should read the array elements and display the elements at positions 2, 4, 6, ... (using 1-based indexing).
Note: If the array contains only one element, no output will be produced.
Sample Test Cases
TEST CASE 1
6
10 20 30 40 50 60
20·40·60

TEST CASE 2
5
1 2 3 4 5
2·4

### Q61. Interchange Two Columns of a Matrix
Topic: Array
Problem Statement
Write a C++ program to interchange two specified columns of a given matrix. The program should read the
dimensions of the matrix, accept all its elements, swap the specified columns, and print the resulting matrix.
Note:
 Column numbers are 1-based.
 It is guaranteed that C1 and C2 are valid and distinct.
Sample Test Cases
TEST CASE 1
3 4
1 2 3 4
5 6 7 8
9 10 11 12
2 4
1·4·3·2⏎
5·8·7·6⏎
9·12·11·10

TEST CASE 2
2 3
1 2 3
4 5 6
1 3
3·2·1⏎
6·5·4

### Q62. Check Whether Two Matrices are Equal
Topic: Array
Problem Statement
Write a C++ program to check whether two matrices are equal. Two matrices are considered equal if they have the
same dimensions and every corresponding element in both matrices is identical.
Note:
 The dimensions of both matrices are the same.
 Matrix elements can be positive, negative, or zero.

Sample Test Cases
TEST CASE 1
2 3
1 2 3
4 5 6
1 2 3
4 5 7
Not·Equal

TEST CASE 2
2 2
-1 0
5 8
-1 0
5 8
Equal

### Q63. Check Whether a Matrix is an Identity Matrix
Topic: Array
Problem Statement
Write a C++ program to determine whether a given square matrix is an Identity Matrix. An identity matrix is a
square matrix in which all the elements on the main diagonal are 1 and all the remaining elements are 0.
Note: The input matrix is always a square matrix.

### Q64. Count Occurrences of an Element in an Array
Topic: Array
Problem Statement
Write a C++ program to count the number of times a given element appears in an array. The program should read
the array elements, search for the specified element, and print its total number of occurrences.
Note: If the element is not present in the array, print 0.
Sample Test Cases
TEST CASE 1
5
2 3 2 4 2
2
3

TEST CASE 2
6
1 2 3 4 5 6
7
0

### Q65. Add Two Arrays Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to add two arrays using pointers. The program should read the elements of two arrays of the
same size, add the corresponding elements using pointer arithmetic, and print the resultant array.
Example 1:
Input:
5
1 2 3 4 5
6 7 8 9 10

Output:
7 9 11 13 15

Explanation: Each element is obtained by adding the corresponding elements of both arrays.
Example 2:
Input:
4
10 20 30 40
1 2 3 4

Output:
11 22 33 44

Explanation: Resultant array = (10+1), (20+2), (30+3), (40+4).
Sample Test Cases
TEST CASE 1
5
1 2 3 4 5
6 7 8 9 10

7·9·11·13·15

TEST CASE 2
4
10 20 30 40
1 2 3 4
11·22·33·44

TEST CASE 3
4
-1 -2 -3 -4
1 2 3 4
0·0·0·0

### Q66. Sum, Mean, and Standard Deviation of an Array Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to compute the sum, mean, and standard deviation of the elements in an array using pointers.
The program should read the array elements, calculate the required values, and display them.
Note:
 Use the standard deviation formula based on  elements (population standard deviation).
Sample Test Cases
TEST CASE 1
5
2 4 4 4 5
Sum·=·19.00⏎
Mean·=·3.80⏎
Standard·Deviation·=·0.98

TEST CASE 2
3
10 20 30
Sum·=·60.00⏎
Mean·=·20.00⏎
Standard·Deviation·=·8.16

TEST CASE 3
6

2.5 3.5 4.5 5.5 6.5 7.5
Sum·=·30.00⏎
Mean·=·5.00⏎
Standard·Deviation·=·1.71

TEST CASE 4
5
-2 -1 0 1 2
Sum·=·0.00⏎
Mean·=·0.00⏎
Standard·Deviation·=·1.41

### Q67. Swap Two Numbers Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to swap two integer variables using pointers. The program should read two integers, swap
their values using pointer manipulation, and print the swapped values.
Sample Test Cases
TEST CASE 1
5 10
10·5

TEST CASE 2
-3 7
7·-3

### Q68. Count Positive, Negative, and Zero Elements in an Array
Topic: Array
Problem Statement
Write a C++ program to count the number of positive, negative, and zero elements in an array. The program should
read the array elements and display the count of positive values, negative values, and zeroes.
Sample Test Cases
TEST CASE 1
6
2 -4 0 7 -1 0

Positive:·2⏎
Negative:·2⏎
Zero:·2

TEST CASE 2
5
1 2 3 4 5
Positive:·5⏎
Negative:·0⏎
Zero:·0

### Q69. Second Largest Element in an Array Using Pointers
Topic: Pointers
Problem Statement
Write a C++ program to find the second largest distinct element in an array using pointers. The program should
read the array elements, determine the second largest distinct value, and print it. If the array does not contain at
least two distinct elements, print an appropriate message.
Note:
 The second largest element must be distinct from the largest element.
Sample Test Cases
TEST CASE 1
6
12 45 8 67 34 56
Second·Largest:·56

TEST CASE 2
5
10 20 30 40 50
Second·Largest:·40

TEST CASE 3
5
5 5 5 5 5
does·not·exist
