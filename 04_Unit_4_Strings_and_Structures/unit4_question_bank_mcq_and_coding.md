---
title: "Unit 4: Strings & Structures — Question Bank (MCQs & Coding)"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 4"
category: "question_bank"
language: "cpp"
source_file: "26IT101ESB_Unit_4_Question_Bank.pdf"
pages: 55
extraction_method: "native_pypdf"
topics:
  - strings
  - c-strings
  - std-string
  - structures
  - unions
---

# Unit 4: Strings & Structures — Question Bank (MCQs & Coding)

> **Source:** `26IT101ESB_Unit_4_Question_Bank.pdf` | **Pages:** 55

Programming for Problem Solving (26IT101ESB)
QUESTION BANK
UNIT 4

TOTAL 133 Questions

## SECTION A — 40 MCQs
Choose the correct option. Output-based questions contain properly spaced C++ code.
### Q1. Which header is required for std::string?
A) <cstring> B) <string>
C) <iostream> only D) <text>
**Answer:** B)
Explanation: The string class is declared in the <string> header.

### Q2. Which is a valid string declaration?
A) string name; B) char name;
C) string = name; D) text name;
**Answer:** A)
Explanation: A string object is declared using the string type.

### Q3. Which correctly initializes a string?
A) string city = "Delhi"; B) string city = Delhi;
C) char city = "Delhi"; D) string("Delhi") city;
**Answer:** A)
Explanation: A string literal is enclosed in double quotation marks.

### Q4. What is the output?
```cpp
string s="KIET";
cout<<s.length();
```
A) 3 B) 4
C) 5 D) Error
**Answer:** B)
Explanation: KIET contains four characters.

### Q5. Which operator concatenates string objects?
A) - B) +
C) * D) %
**Answer:** B)
Explanation: The + operator joins two strings.

### Q6. What is the output?
```cpp
string a="Good", b="Day";
cout<<a+b;
```
A) Good Day B) GoodDay
C) DayGood D) Error
**Answer:** B)
Explanation: Concatenation does not insert a space automatically.

### Q7. Which function returns the current number of characters?
A) capacity() B) length()
C) count() D) sizeof()
**Answer:** B)
Explanation: length() returns the number of characters in the string.

### Q8. Which operation reads a complete line with spaces?
A) cin>>s B) getline(cin,s)
C) cin.get() D) read(s)
**Answer:** B)
Explanation: getline reads until the newline and retains spaces in the string.

### Q9. What does cin>>s do for a string?
A) Reads a complete paragraph B) Stops at whitespace
C) Reads one character D) Stops at a comma
**Answer:** B)
Explanation: Formatted extraction stops at the first whitespace.

### Q10. What does == compare for std::string?
A) Only lengths B) String contents
C) Memory addresses only D) Capacities
**Answer:** B)
Explanation: The equality operator compares the character sequences.

### Q11. What is printed?
```cpp
string a="cat", b="cat";
cout<<(a==b);
```
A) 0 B) 1
C) cat D) Error
**Answer:** B)
Explanation: The expression is true, which is printed as 1 by default.

### Q12. Which member function extracts part of a string?
A) slice() B) substr()
C) substring() D) part()
**Answer:** B)
Explanation: substr(pos,count) returns a substring.

### Q13. What is s.substr(2,3) for s="COMPUTER"?
A) COM B) MPU
C) PUT D) UTE
**Answer:** B)
Explanation: Starting at index 2, the next three characters are MPU.

### Q14. What is printed?
```cpp
string s="Hello";
s+="World";
cout<<s;
```
A) Hello World B) HelloWorld
C) WorldHello D) Error
**Answer:** B)
Explanation: += appends the second string directly.

### Q15. How is the first character of string s accessed?
A) s(0) B) s[0]
C) s{0} D) s.first()
**Answer:** B)
Explanation: String indexing begins at zero.

### Q16. For a non-empty string s, the last valid index is:
A) s.length() B) s.length()-1
C) s.length()+1 D) 1
**Answer:** B)
Explanation: The first index is zero, so the last index is length minus one.

### Q17. What is printed?
```cpp
string s="abc";
s[1]='X';
cout<<s;
```
A) aXc B) Xbc
C) abX D) abc
**Answer:** A)
Explanation: Index 1 refers to b, which is replaced by X.

### Q18. Which statement about std::string is correct?
A) Fixed size B) Can grow or shrink
C) Stores one character only D) Cannot be compared
**Answer:** B)
Explanation: A string manages a variable-length sequence of characters.

### Q19. What does s.empty() return?
A) String length B) True if no characters
C) First character D) Last character
**Answer:** B)
Explanation: empty() tests whether the string contains zero characters.

### Q20. Which declaration defines a structure named Student?
A) struct Student { int roll; }; B) Student struct { int roll; };
C) structure Student; D) struct Student(int roll);
**Answer:** A)
Explanation: A structure definition uses struct and ends with a semicolon.

### Q21. How is a member accessed through an ordinary structure object s?
A) s->roll B) s.roll
C) s::roll D) s[roll]
**Answer:** B)
Explanation: The dot operator accesses a member of an object.

### Q22. What is printed?

struct P{
```cpp
int x, y;
};
int main(){
P p = {3,4};
cout<<p.x+p.y;
}
```
A) 3 B) 4
C) 7 D) 34
**Answer:** C)
Explanation: The initialized members are 3 and 4; their sum is 7.

### Q23. Which is valid aggregate initialization for struct S{int id; char grade;}?
A) S x={10,'A'}; B) S x=(10,'A');
C) S x={10,A}; D) S={10,'A'};
**Answer:** A)
Explanation: Values are supplied in the order of the members.

### Q24. A structure can contain:
A) Only integers B) Only arrays
C) Only characters D) Members of different data types
**Answer:** D)
Explanation: Structures group related values that may have different types.

### Q25. Which operator accesses a member through a structure pointer?
A) . B) ->
C) :: D) &
**Answer:** B)
Explanation: The arrow operator accesses a member through a pointer.

### Q26. What is printed?
struct I{
```cpp
int code;
};
int main(){
I a = {25};
I *p = &a;
cout<<p->code;
}
```
A) 0 B) 25
C) Address D) Error
**Answer:** B)
Explanation: p points to a, and p->code accesses its code member.

### Q27. Which declares an array of five Student objects?
A) Student s(5); B) Student s[5];
C) struct[5] Student; D) array Student[5];
**Answer:** B)
Explanation: An array of structures uses the structure type followed by [size].

### Q28. How is the third object's roll member accessed in Student s[5]?
A) s.roll[2] B) s[3].roll
C) s[2].roll D) s(2).roll
**Answer:** C)
Explanation: The third element has index 2.

### Q29. A nested structure is:
A) A structure used as a member of another structure B) An array of integers
C) A function inside main D) A structure without members
**Answer:** A)
Explanation: A structure type can be included as a member of another structure.

### Q30. For Student s with member Date dob and Date has day, how is day accessed?
A) s.day B) s.dob.day
C) s->day D) dob::day
**Answer:** B)
Explanation: Nested members are accessed by chaining dot operators.

### Q31. Which parameter passes a structure by reference?
A) void f(Student s) B) void f(Student &s)
C) void f(int s) D) void f(Student s[])
**Answer:** B)
Explanation: A reference parameter aliases the original object.

### Q32. What is the benefit of const reference?
A) Always modifies original B) Avoids copying and prevents modification through parameter
C) Converts to array D) Makes members static
**Answer:** B)
Explanation: It avoids a copy and provides read-only access through the parameter.

### Q33. What happens when a structure is passed by value?
A) Original always changes B) A copy is passed
C) Only first member is passed D) Compilation always fails
**Answer:** B)
Explanation: Pass-by-value initializes a separate parameter object.

### Q34. Which assigns one compatible structure object to another?
A) a=b; B) a==b;
C) a->b; D) copy(a,b);
**Answer:** A)
Explanation: C++ supports assignment between objects of the same structure type.

### Q35. What is printed?
struct B{
```cpp
int n;
};
void f(B b){
b.n=9;
}
int main(){
B x={5};
f(x);
cout<<x.n;
}
```
A) 9 B) 5
C) 0 D) Error
**Answer:** B)
Explanation: The function changes only its local copy.

### Q36. What is printed?
struct B{
```cpp
int n;
};
void f(B&b){
b.n=9;
}
int main(){
B x={5};
f(x);
cout<<x.n;
}
```
A) 5 B) 9
C) 0 D) Error
**Answer:** B)
Explanation: The reference parameter modifies the original object.

### Q37. How is a nested member initialized when Student has Date dob followed by int id?
A) Student s={{1,1,2005},10}; B) Student s={10,{1,1,2005}};
C) Student s=(1,1,2005,10); D) Student s={{},};
**Answer:** A)
Explanation: The aggregate initializer follows the declared member order.

### Q38. A C++ function can return:
A) A structure object B) Only an integer
C) Only a pointer D) No user-defined type

**Answer:** A)
Explanation: A structure object can be returned by value.
### Q39. An array of structures is:
A) One structure with many members B) A collection of objects of the same structure type
C) A structure containing only arrays D) A function pointer
**Answer:** B)
Explanation: Each array element is a separate object of the same structure type.

### Q40. Which member access is valid for struct Student{int roll;}; Student s;?
A) s.roll B) s->roll
C) s::roll D) s[roll]
**Answer:** A)
Explanation: Use the dot operator with a structure object.

### Q41. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s = "Hello";
    s[0] = 'Y';
    s[4] = '!';
    cout << s;
    return 0;
}
```
A) Hello! B) Yell!
C) YellO D) Yello!
**Answer:** B)
Explanation: String indexing starts at 0. s[0] refers to 'H' and is changed to 'Y'. s[4] refers to the last character 'o' and is changed to '!'. The
resulting string is Yell!

### Q42. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s = "PROGRAM";
    for(int i = 0; i < s.length(); i += 2) {
        cout << s[i];
    }
    return 0;
}
```

A) PORM B) PRGA
C) POG D) PROG
**Answer:** A)
Explanation: The loop visits indices 0, 2, 4 and 6. The corresponding characters in PROGRAM are P, O, R and M. Therefore, the output is
PORM.

### Q43. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s = "Hello";
    cout << s.substr(1, 3);
    return 0;
}
```
A) Hel B) ell
C) ello D) llo
**Answer:** B)
Explanation: substr(1, 3) starts at index 1 and extracts 3 characters. In Hello, the characters at indices 1, 2 and 3 are e, l and l. Hence, the
output is ell.

### Q44. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "ABCDE";
    for(int i = s.length() - 1; i >= 0; i--) {
        cout << s[i];
    }
    return 0;
}
```
A) ABCDE B) EDCBA
C) DCBA D) Compilation Error
**Answer:** B)
Explanation: The loop starts at index 4 and moves backward to index 0, printing E, D, C, B and A.

### Q45. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "apple";
    s.erase(1, 2);
    cout << s;
    return 0;
}
```
A) ale B) ape
C) ple D) aple
**Answer:** A)
Explanation: erase(1, 2) removes two characters starting at index 1. These are the two p characters, leaving ale.

### Q46. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "computer";
    s.insert(3, "XYZ");
    cout << s;
    return 0;
}
```
A) comXYZputer B) XYZcomputer
C) compXYZuter D) computerXYZ
**Answer:** A)
Explanation: insert(3, "XYZ") inserts XYZ before the character at index 3. The first three characters are com, giving comXYZputer.

### Q47. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "abc";
    for(int i = 0; i < s.length(); i++) {
        s[i] = s[i] + 1;
    }
    cout << s;
    return 0;
}
```
A) abc B) bcd
C) ace D) Compilation Error
**Answer:** B)
Explanation: Each character is increased by 1 in its character code: a becomes b, b becomes c and c becomes d.

### Q48. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "Hello";
    for(int i = 0; i < s.length(); i++) {
        if(i % 2 == 0)
            s[i] = '*';
    }
    cout << s;
    return 0;
}
```
A) *e*l* B) H*l*o
C) *ll* D) *****
**Answer:** A)
Explanation: The condition is true at indices 0, 2 and 4. H, l and o are replaced by *, while the other characters remain unchanged.

### Q49. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "abcabc";
    s.erase(2, 2);
    cout << s << " " << s.length();
    return 0;
}
```
A) abbc 4 B) abac 4
C) ab 2 D) abcc 4
**Answer:** A)
Explanation: erase(2, 2) removes c and a from abcabc. The remaining string is abbc and its length is 4.

### Q50. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "abcdef";
    for(int i = 0; i < s.length(); i++) {
        if(i % 2 == 0)
            cout << s.substr(i, 2) << " ";
    }
    return 0;
}
```
A) ab cd ef B) a c e
C) ab bc cd D) abc def

**Answer:** A)
Explanation: The loop runs at indices 0, 2 and 4. substr(i, 2) extracts ab, cd and ef, each followed by a space.

### Q51. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "STRING";
    for(int i = 0; i < s.length(); i++) {
        if(s[i] >= 'A' && s[i] <= 'Z')
            s[i] = s[i] + 32;
    }
    cout << s;
    return 0;
}
```
A) STRING B) string
C) String D) Compilation Error
**Answer:** B)
Explanation: Adding 32 to each uppercase English letter's character code converts it to lowercase. STRING becomes string.

### Q52. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "abcdefgh";
    cout << s.substr(2, 4) << " " << s.substr(5);
    return 0;
}
```
A) cdef gh B) cdefg h
C) cdef fgh D) cdefgh
**Answer:** C)
Explanation: substr(2, 4) extracts cdef. substr(5) extracts the characters from index 5 to the end, which are fgh. The output is cdef fgh.

### Q53. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "BANANA";
    s.replace(1, 3, "OO");
    cout << s;
    return 0;
}
```
A) BOOANA B) BOONA
C) BONA D) BAOOA
**Answer:** B)
Explanation: replace(1, 3, "OO") replaces the three characters ANA, starting at index 1, with OO. The result is BOONA.

### Q54. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "hello";
    s.insert(s.begin() + 2, 'X');
    cout << s << " " << s.length();
    return 0;
}
```
A) heXllo 6 B) hXello 6
C) helXlo 6 D) helloX 6
**Answer:** A)
Explanation: s.begin() + 2 points before the character at index 2. Inserting X there gives heXllo, whose length is 6.

### Q55. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "MISSISSIPPI";
    int count = 0;
    for(char c : s) {
        if(c == 'S') count++;
    }
    cout << count;
    return 0;
}
```
A) 3 B) 4
C) 5 D) 2

**Answer:** B)
Explanation: The character S occurs four times in MISSISSIPPI, so count is 4.

### Q56. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

int main() {
    string s = "programming";
    s.erase(remove(s.begin(), s.end(), 'g'), s.end());
    cout << s;
    return 0;
}
```
A) prorammin B) proamming
C) programming D) Compilation Error
**Answer:** A)
Explanation: remove() moves all characters other than g toward the beginning; erase() removes the leftover characters. Both g characters are
removed, leaving prorammin. The algorithm header is required for remove().

### Q57. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "ABCDE";
    for(int i = 0; i < s.size() / 2; i++) {
        swap(s[i], s[s.size() - 1 - i]);
    }
    cout << s;
    return 0;
}
```
A) ABCDE B) EDCBA
C) DCBAE D) BACDE
**Answer:** B)
Explanation: The loop swaps the first with the last character, then the second with the fourth. The middle character remains unchanged,
producing EDCBA.

### Q58. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s1 = "apple";
    string s2 = "apricot";
    cout << (s1 < s2 ? s1 : s2);
    return 0;
}
```
A) apple B) apricot
C) a D) Compilation Error
**Answer:** A)
Explanation: Strings are compared lexicographically. At the third character, p in apple comes before r in apricot, so apple is smaller.

### Q59. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "aabbcc";
    s.resize(4);
    cout << s << " " << s.length();
    return 0;
}
```
A) aabb 4 B) aabb 6
C) aabbcc 4 D) aabbcc 6
**Answer:** A)
Explanation: resize(4) keeps the first four characters, aabb. length() returns the current size, 4. This avoids capacity(), whose value is
implementation-dependent.

### Q60. Predict the output of the following code.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "12345";
    int sum = 0;
    for(char c : s) {
        sum += (c - '0');
    }
    cout << sum;
    return 0;
}
```
A) 12345 B) 15
C) 123 D) Compilation Error

**Answer:** B)
Explanation: Subtracting '0' from each digit character converts it to its integer value. The sum is 1 + 2 + 3 + 4 + 5 = 15.

MCQ Answer Key
### Q1. B 2. A 3. A 4. B 5. B
### Q6. B 7. B 8. B 9. B 10. B
### Q11. B 12. B 13. B 14. B 15. B
### Q16. B 17. A 18. B 19. B 20. A
### Q21. B 22. C 23. A 24. D 25. B
### Q26. B 27. B 28. C 29. A 30. B
### Q31. B 32. B 33. B 34. A 35. B
### Q36. B 37. A 38. A 39. B 40. A
### Q41. B 42. A 43. B 44. B 45. A
### Q46. A 47. B 48. A 49. A 50. A
### Q51. B 52. C 53. B 54. A 55. B
### Q56. A 57. B 58. A 59. A 60. B

## SECTION B — 60 PROGRAMMING QUESTIONS WITH SOLUTIONS
Each question includes a problem statement, input format, output format, sample test case and complete multiline C++ solution.
### Q1. Read and display a single-word string
PROBLEM STATEMENT
Read a word using cin and display it.
INPUT FORMAT
One word.
OUTPUT FORMAT
Display the word.
SAMPLE INPUT
KIET
SAMPLE OUTPUT
KIET
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    cin >> s;
    cout << s;
    return 0;
}
```

### Q2. Read a complete line
PROBLEM STATEMENT
Read a complete line containing spaces using getline().
INPUT FORMAT
One line of text.
OUTPUT FORMAT
Display the complete line.
SAMPLE INPUT
Programming for Problem Solving
SAMPLE OUTPUT
Programming for Problem Solving
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    getline(cin, s);
    cout << s;
    return 0;
}
```

### Q3. Find string length

PROBLEM STATEMENT
Read a line and print its length.
INPUT FORMAT
One line of text.
OUTPUT FORMAT
Print the number of characters.

SAMPLE INPUT
Hello World
SAMPLE OUTPUT
11
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    getline(cin, s);
    cout << s.length();
    return 0;
}
```

### Q4. Concatenate two strings
PROBLEM STATEMENT
Read two words and join them with a hyphen.
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print the concatenated string.
SAMPLE INPUT
Good
Day
SAMPLE OUTPUT
Good-Day
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string a,b;
    cin >> a >> b;
    cout << a + "-" + b;
    return 0;
}
```

### Q5. Compare two strings
PROBLEM STATEMENT
Read two words and determine whether their contents are equal.
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print Equal or Not Equal.
SAMPLE INPUT
KIET
KIET
SAMPLE OUTPUT
Equal
#### C++ Solution
```cpp
#include <iostream>
#include <string>
```

```cpp
using namespace std;
int main() {
    string a,b;
    cin >> a >> b;
    cout << (a==b ? "Equal" : "Not Equal");
    return 0;
}
```

### Q6. Extract a substring
PROBLEM STATEMENT
Read a word, starting index and count. Print the substring.
INPUT FORMAT
String, index and count.
OUTPUT FORMAT
Print the substring.
SAMPLE INPUT
COMPUTER
2
3
SAMPLE OUTPUT
MPU
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    int p,n;
    cin >> s >> p >> n;
    cout << s.substr(p,n);
    return 0;
}
```

### Q7. Count vowels
PROBLEM STATEMENT
Count vowels in a word, ignoring case.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print vowel count.
SAMPLE INPUT
Education
SAMPLE OUTPUT
5
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
int main() {
    string s;
    int c=0;
    cin >> s;
    for(char ch:s){
```

```cpp
ch=tolower(ch);
     if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u')
     c++;
     }
    cout << c;
    return 0;
}
```

### Q8. Count uppercase and lowercase letters
PROBLEM STATEMENT
Count uppercase and lowercase alphabetic characters.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print uppercase and lowercase counts.
SAMPLE INPUT
KietUniversity
SAMPLE OUTPUT
2 12
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>

using namespace std;
int main() {
    string s;
    int u=0,l=0;
    cin >> s;
    for(char ch:s){
if(isupper(ch))
   u++;
    else if(islower(ch))
l++;
    }
    cout << u << " " << l;
    return 0;
}
```

### Q9. Reverse a string
PROBLEM STATEMENT
Print a word in reverse order.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print reversed word.
SAMPLE INPUT
hello
SAMPLE OUTPUT
olleh
#### C++ Solution
```cpp
#include <iostream>
#include <string>
```

```cpp
using namespace std;
int main() {
    string s;
    cin >> s;
    for(int i=s.length()-1;i>=0;i--)
cout << s[i];
    return 0;
}
```

### Q10. Check palindrome
PROBLEM STATEMENT
Check whether a word reads the same in both directions.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print Palindrome or Not Palindrome.
SAMPLE INPUT
madam
SAMPLE OUTPUT
Palindrome
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    cin >> s;
    int flag = 1;
    int n = s.length();
    for (int i = 0; i < n / 2; i++) {
        if (s[i] != s[n - 1 - i]) {
            flag = 0;
            break;
        }
    }
    cout << (flag ? "Palindrome" : "Not Palindrome");
    return 0;
}
```

### Q11. Count words in a sentence
PROBLEM STATEMENT
Count whitespace-separated words in a sentence.
INPUT FORMAT
One line of text.
OUTPUT FORMAT
Print word count.
SAMPLE INPUT
C++ is easy to learn
SAMPLE OUTPUT

5
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s,w;
    int c=0;
    getline(cin,s);
    stringstream ss(s);
    while(ss>>w)c++;
    cout<<c;
    return 0;
}
```

OR

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    int c = 0;
    getline(cin, s);
    for (int i = 0; i < s.length(); i++) {
        if (s[i] != ' ' && (i == 0 || s[i-1] == ' '))
            c++;
    }
    cout << c;
    return 0;
}
```

### Q12. Remove spaces
PROBLEM STATEMENT
Remove all ordinary spaces from a line.
INPUT FORMAT
One line of text.
OUTPUT FORMAT
Print line without spaces.
SAMPLE INPUT
C plus plus
SAMPLE OUTPUT
Cplusplus
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,r;
    getline(cin,s);
    for(char ch:s)
if(ch!=' ')
   r+=ch;
    cout<<r;
```

```cpp
    return 0;
}
```

### Q13. Replace spaces with hyphens
PROBLEM STATEMENT
Replace every space with a hyphen.
INPUT FORMAT
One line of text.
OUTPUT FORMAT
Print modified line.
SAMPLE INPUT
data structures
SAMPLE OUTPUT
data-structures
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    getline(cin,s);
    for(char &ch:s)
if(ch==' ')
         ch='-';
    cout<<s;
    return 0;
}
```

### Q14. Find character frequency
PROBLEM STATEMENT
Count occurrences of a specified character in a word.
INPUT FORMAT
Word and target character.
OUTPUT FORMAT
Print frequency.
SAMPLE INPUT
banana
a
SAMPLE OUTPUT
3
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    char x;
    int c=0;
    cin>>s>>x;
    for(char ch:s)
if(ch==x)
  c++;
    cout<<c;
```

```cpp
    return 0;
}
```

### Q15. Find first occurrence of substring
PROBLEM STATEMENT
Find the first index of a pattern in a word.
INPUT FORMAT
Text and pattern.
OUTPUT FORMAT
Print index or -1.
SAMPLE INPUT
programming
gram
SAMPLE OUTPUT
3
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,p;
    cin>>s>>p;
    size_t k=s.find(p);
    if(k==string::npos)
      cout<<-1;
    else
       cout<<k;
    return 0;
}
```

### Q16. Append a suffix
PROBLEM STATEMENT
Append a suffix to a word using append().
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print updated word.
SAMPLE INPUT
Code
Tantra
SAMPLE OUTPUT
CodeTantra
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,t;
    cin>>s>>t;
    s.append(t);
    cout<<s;
    return 0;
}
```

### Q17. Insert a substring
PROBLEM STATEMENT
Insert a word into a string at a given index.
INPUT FORMAT
String, index and inserted word.
OUTPUT FORMAT
Print updated string.
SAMPLE INPUT
HelloWorld
5
Space
SAMPLE OUTPUT
HelloSpaceWorld
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,t;
    int p;
    cin>>s>>p>>t;
    s.insert(p,t);
    cout<<s;
    return 0;
}
```

### Q18. Erase part of a string
PROBLEM STATEMENT
Erase count characters from a specified index.
INPUT FORMAT
String, index and count.
OUTPUT FORMAT
Print updated string.
SAMPLE INPUT
Programming
3
4
SAMPLE OUTPUT
Proing
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    int p,n;
    cin>>s>>p>>n;
    s.erase(p,n);
    cout<<s;
    return 0;
}
```

### Q19. Convert to uppercase
PROBLEM STATEMENT
Convert all letters in a word to uppercase.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print uppercase word.
SAMPLE INPUT
KietAi
SAMPLE OUTPUT
KIETAI
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <algorithm>
#include <cctype>
#include <cmath>
#include <iomanip>
using namespace std;
int main() {
    string s;
    cin>>s;
    for(char &ch:s)
       ch=toupper(ch);
    cout<<s;
    return 0;
}
```

### Q20. Convert to lowercase
PROBLEM STATEMENT
Convert all letters in a word to lowercase.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print lowercase word.
SAMPLE INPUT
CppLANG
SAMPLE OUTPUT
cpplang
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
int main() {
    string s;
    cin>>s;
    for(char &ch:s)
ch=tolower(ch);
    cout<<s;
    return 0;
}
```

### Q21. Check anagrams
PROBLEM STATEMENT
Check whether two lowercase words contain the same letters with the same frequencies.
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print Anagram or Not Anagram.
SAMPLE INPUT
listen
silent
SAMPLE OUTPUT
Anagram
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;
int main() {
    string a,b;
    cin>>a>>b;
    sort(a.begin(),a.end());
    sort(b.begin(),b.end());
    cout<<(a==b ? "Anagram" : "Not Anagram");
    return 0;
}
```

### Q22. Find longest word
PROBLEM STATEMENT
Read a sentence and print its longest word. In a tie, retain the first.
INPUT FORMAT
One line.
OUTPUT FORMAT
Print longest word.
SAMPLE INPUT
C plus plus programming
SAMPLE OUTPUT
programming
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s,w,best="";
    getline(cin,s);
    stringstream ss(s);
    while(ss>>w)
if(w.length()>best.length())
   best=w;
    cout<<best;
    return 0;
}
```

### Q23. Count digits in a line
PROBLEM STATEMENT
Count digit characters in a line.
INPUT FORMAT
One line.
OUTPUT FORMAT
Print digit count.
SAMPLE INPUT
Room 204 Block 3
SAMPLE OUTPUT
4
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
int main() {
    string s;
    int c=0;
    getline(cin,s);
    for(char ch:s)
if(isdigit(ch))
         c++;
    cout<<c;
    return 0;
}
```

### Q24. Compress adjacent repeated characters
PROBLEM STATEMENT
Keep only one character from each consecutive group.
INPUT FORMAT
One word.
OUTPUT FORMAT
Print compressed word.
SAMPLE INPUT
aaabbccccdaa
SAMPLE OUTPUT
abcda
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,r;
    cin>>s;
    for(char ch:s)
if(r.empty()||r.back()!=ch)
  r+=ch;
    cout<<r;
    return 0;
}
```

### Q25. Check string rotation
PROBLEM STATEMENT
Check whether the second word is a rotation of the first.
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print Yes or No.
SAMPLE INPUT
ABCD
CDAB
SAMPLE OUTPUT
Yes
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string a,b;
    cin>>a>>b;
    if (a.size() == b.size() && (a + a).find(b) != string::npos)
        cout << "Yes";
    else
        cout << "No";
    return 0;
}
```

### Q26. Remove a specified character
PROBLEM STATEMENT
Remove all occurrences of a given character.
INPUT FORMAT
Word and character.
OUTPUT FORMAT
Print resulting word.
SAMPLE INPUT
banana
a
SAMPLE OUTPUT
bnn
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s,r;
    char x;
    cin>>s>>x;
    for(char ch:s)
if(ch!=x)
   r+=ch;
    cout<<r;
    return 0;
}
```

### Q27. Lexicographical comparison
PROBLEM STATEMENT
Determine which of two words comes first lexicographically.
INPUT FORMAT
Two words.
OUTPUT FORMAT
Print First, Second or Same.
SAMPLE INPUT
apple
banana
SAMPLE OUTPUT
First
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string a,b;
    cin>>a>>b;
    if(a<b)
 cout<<"First";
    else if(a>b)
 cout<<"Second";
    else
 cout<<"Same";
    return 0;
}
```

### Q28. Extract initials
PROBLEM STATEMENT
Read a full name and print the first letter of each word followed by a period.
INPUT FORMAT
One line.
OUTPUT FORMAT
Print initials.
SAMPLE INPUT
Aman Kumar Singh
SAMPLE OUTPUT
A.K.S.
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <algorithm>
#include <cctype>
#include <cmath>
#include <iomanip>
using namespace std;
int main() {
    string s,w;
    getline(cin,s);
    stringstream ss(s);
    while(ss>>w)
```

```cpp
         cout<<w[0]<<".";
    return 0;
}
```

### Q29. Display the First and Last Nation Using an Array of Strings
PROBLEM STATEMENT
Write a C++ program to declare and initialize an array of strings containing the names of four nations: India, China, England, and
Russia. Display the name of the first nation and the last nation using their respective array indices.
INPUT FORMAT
No input. The array is initialized with four nation names.
OUTPUT FORMAT
Display the first and last nation as shown in the sample output.
SAMPLE INPUT
No Input
SAMPLE OUTPUT
The first nation is : India
The last nation is : Russia
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string str[4] = {"India", "China", "England", "Russia"};
    cout << "The first nation is : " << str[0] << endl;
    cout << "The last nation is : " << str[3] << endl;
    return 0;
}
```

### Q30. Remove Duplicate Characters
Problem Statement Remove duplicate characters from a string while maintaining the
original order of first occurrence.
Input Format A single string.
Output Format Print the string after retaining only each character’s first occurrence.
Constraints 1 ≤ string length ≤ 10^5.
Sample Test Cases
Test Case Input Expected Output
Sample 1 programming progamin

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s, result;
    getline(cin, s);
    for (int i = 0; i < s.length(); i++)
        if (result.find(s[i]) == string::npos)
           result += s[i];
    cout << result;
    return 0;
}
```

### Q31. Reverse Each Word
Problem Statement Reverse every individual word in a sentence without changing the
order of the words.
Input Format A single line containing a sentence.
Output Format Print each word reversed, preserving word order.
Constraints Words are separated by spaces.
Sample Test Cases
Test Case Input Expected Output
Sample 1 C++ is fun ++C si nuf

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s;
    getline(cin, s);
    int start = 0;
    for (int i = 0; i <= s.length(); i++) {
        if (i == s.length() || s[i] == ' ') {
            for (int j = i - 1; j >= start; j--)
         cout << s[j];
            if (i < s.length()) cout << " ";
            start = i + 1;
        }
    }
    return 0;
}
```

### Q32. Reverse the Order of Words
Problem Statement Reverse the order of words in a sentence while keeping the
characters within each word unchanged.
Input Format A single line containing a sentence.
Output Format Print the words in reverse order, separated by single spaces.
Constraints 1 ≤ sentence length ≤ 10^4.
Sample Test Cases
Test Case Input Expected Output
Sample 1 I am learning C++ C++ learning am I

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s, word, a[1000];
    int n = 0;
    getline(cin, s);
    stringstream ss(s);
    while (ss >> word)
    a[n++] = word;
    for (int i = n - 1; i >= 0; i--) {
        cout << a[i];
        if (i)
          cout << " ";
    }
```

```cpp
    return 0;
}
```

### Q33. Remove Extra Spaces from a Sentence
Problem Statement Replace every sequence of consecutive spaces with one space.
Remove leading and trailing spaces.
Input Format A single line containing a sentence with potentially multiple spaces.
Output Format Print the cleaned sentence.
Constraints 1 ≤ sentence length ≤ 10^4.
Sample Test Cases
Test Case Input Expected Output
Sample 1 C++    is   a
powerful language
C++ is a powerful
language

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s, word, result;
    getline(cin, s); stringstream ss(s);
    while (ss >> word) {
        if (!result.empty()) result += " ";
        result += word;
    }
    cout << result;
    return 0;
}
```

### Q34. Print Missing Alphabet Letters
Problem Statement Accept a string of lowercase English letters and print all alphabet
letters absent from it, in alphabetical order.
Input Format A single string containing lowercase English letters.
Output Format Print missing letters separated by spaces. If none are missing, print
Complete.
Constraints 1 ≤ string length ≤ 10^5.
Sample Test Cases
Test Case Input Expected Output
Sample 1 abcdefgxyz h i j k l m n o p q r s t u
v w

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s; bool seen[26] = {false};
    cin >> s;
    for (int i = 0; i < s.length(); i++) seen[s[i]-'a'] = true;
    bool any = false;
    for (int i = 0; i < 26; i++)
        if (!seen[i]) {
            if (any) cout << " ";
            cout << char('a' + i);
```

```cpp
          any = true;
        }
    if (!any) cout << "Complete";
    return 0;
}
```

### Q35. Count Words in a Sentence
Problem Statement Count the words in a sentence. Multiple consecutive spaces are one
separator; leading and trailing spaces do not affect the count.
Input Format A single line containing a sentence.
Output Format Print the total number of words.
Constraints 1 ≤ sentence length ≤ 10^4.
Sample Test Cases
Test Case Input Expected Output
Sample 1   Learning   C++ is
interesting   4

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s, word; int count = 0;
    getline(cin, s);
    stringstream ss(s);
    while (ss >> word)
       count++;
    cout << count;
    return 0;
}
```

### Q36. Remove Repeated Characters (Case-Sensitive)
Problem Statement Remove repeated characters from a string, retaining the first
occurrence. Uppercase and lowercase characters are different.
Input Format A single string.
Output Format Print the resulting string without duplicate characters.
Constraints 1 ≤ string length ≤ 10^5.
Sample Test Cases
Test Case Input Expected Output
Sample 1 programming progamin

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s, result; cin >> s;
    for (int i = 0; i < s.length(); i++)
        if (result.find(s[i]) == string::npos)
           result += s[i];
    cout << result;
    return 0;
}
```

### Q37. Print Words with Same First and Last Character
Problem Statement Print words whose first and last characters are the same, using case-
insensitive comparison.
Input Format A single line containing a sentence.
Output Format Print qualifying words in original order, separated by spaces. If none,
print No special words.
Constraints Words are separated by spaces.
Sample Test Cases
Test Case Input Expected Output
Sample 1 Anna likes coding and
radar games
Anna radar

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <cctype>
using namespace std;
int main() {
    string s, w; bool found = false;
    getline(cin, s); stringstream ss(s);
    while (ss >> w)
        if (tolower(w[0]) == tolower(w[w.length()-1])) {
            if (found) cout << " ";
            cout << w; found = true;
        }
    if (!found) cout << "No special words";
    return 0;
}
```

### Q38. Sort Words in Alphabetical Order
Problem Statement Sort the words in a sentence alphabetically, ignoring case for
comparison while preserving original spelling and case.
Input Format A single line containing a sentence.
Output Format Print all words in alphabetical order, separated by spaces.
Constraints Words are separated by spaces.
Sample Test Cases
Test Case Input Expected Output
Sample 1 Banana apple Mango
cherry
apple Banana cherry
Mango

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <cctype>
using namespace std;
string lowerWord(string s) {
    for (int i = 0; i < s.length(); i++) s[i] = tolower(s[i]);
    return s;
}
int main() {
    string s, w, a[1000]; int n = 0;
    getline(cin, s); stringstream ss(s);
    while (ss >> w) a[n++] = w;
    for (int i = 0; i < n-1; i++)
        for (int j = 0; j < n-i-1; j++)
            if (lowerWord(a[j]) > lowerWord(a[j+1])) {
```

```cpp
                string t = a[j]; a[j] = a[j+1]; a[j+1] = t;
            }
    for (int i = 0; i < n; i++) {
        if (i) cout << " ";
        cout << a[i];
    }
    return 0;
}
```

### Q39. Make All Binary Digits Identical by Flipping Exactly One Digit
Problem Statement Given a binary string D, determine whether exactly one digit can be
flipped so that all digits become identical (all 0s or all 1s).
Input Format A single binary string D.
Output Format Print YES if possible; otherwise, print NO.
Constraints 1 ≤ Length of D ≤ 10.
Sample Test Cases
Test Case Input Expected Output
Sample 1 00001 YES
Sample 2 001100 NO

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s; cin >> s;
    int zeros = 0, ones = 0;
    for (int i = 0; i < s.length(); i++)
        if (s[i] == '0') zeros++; else ones++;
    cout << ((zeros == 1 || ones == 1) ? "YES" : "NO");
    return 0;
}
```

### Q40. Count Vowels, Consonants, Digits and White Spaces
Problem Statement Scan a sentence and count its vowels, consonants, digits, and white
spaces. The sentence may contain uppercase/lowercase letters,
digits, spaces, and printable ASCII characters.
Input Format A single line containing the sentence.
Output Format Print Vowels, Consonants, Digits, and White spaces counts on
separate lines.
Constraints 1 ≤ Length of input string ≤ 1000.
Sample Test Cases
Test Case Input Expected Output
Sample 1 Hello World 2025 Vowels = 3
Consonants = 7
Digits = 4
White spaces = 2

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
int main() {
```

```cpp
    string s; int v=0, c=0, d=0, w=0;
    getline(cin, s);
    for (int i=0; i<s.length(); i++) {
        char ch = tolower(s[i]);
        if (ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u') v++;
        else if (ch>='a' && ch<='z') c++;
        else if (isdigit(s[i])) d++;
        else if (s[i]==' ') w++;
    }
    cout << "Vowels = " << v << endl;
    cout << "Consonants = " << c << endl;
    cout << "Digits = " << d << endl;
    cout << "White spaces = " << w;
    return 0;
}
```

### Q41. Check Perfect Alternation of Two Distinct Letters
Problem Statement For each uppercase ticket code, determine whether exactly two
distinct letters occur in a perfectly alternating pattern.
Input Format First line contains T. Each of the next T lines contains a string S.
Output Format For each test case, print YES or NO.
Constraints 1 ≤ T ≤ 100; S contains uppercase English letters.
Sample Test Cases
Test Case Input Expected Output
Sample 1 2
KIKIKI
GHGHYG
YES
NO

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    int t; cin >> t;
    while (t--) {
        string s; cin >> s;
        bool ok = (s.length() >= 2 && s[0] != s[1]);
        for (int i=2; i<s.length(); i++)
            if (s[i] != s[i-2]) ok = false;
        cout << (ok ? "YES" : "NO") << endl;
    }
    return 0;
}
```

### Q42. Decode a Binary String into Lowercase Letters
Problem Statement Decode the binary string by converting each group of four bits into the
corresponding lowercase letter from a to p.
Input Format First line contains N. Second line contains binary string S of length N.
Output Format Print the decoded string.
Constraints 4 ≤ N ≤ 10^5; N is a multiple of 4; S contains only 0 and 1.
Sample Test Cases
Test Case Input Expected Output
Sample 1 4
0000
a
Sample 2 8 mm

11001100

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    int n; string s; cin >> n >> s;
    for (int i=0; i<n; i+=4) {
        int value=0;
        for (int j=0; j<4; j++)
            value = value*2 + (s[i+j]-'0');
        cout << char('a'+value);
    }
    return 0;
}
```

### Q43. Validate a Book Code
Problem Statement A valid book code must contain at least one uppercase letter, one
lowercase letter, and one digit. No character may appear more than
twice consecutively. Classify each code.
Input Format First line contains T. Each of the next T lines contains a book code S.
Output Format For each test case, print VALID or INVALID.
Constraints 1 ≤ T ≤ 100.
Sample Test Cases
Test Case Input Expected Output
Sample 1 2
Book12
AAAbook12
VALID
INVALID

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
int main() {
    int t; cin >> t;
    while (t--) {
        string s; cin >> s;
        bool up=false, low=false, dig=false, triple=false;
        for (int i=0; i<s.length(); i++) {
            if (isupper(s[i])) up=true;
            if (islower(s[i])) low=true;
            if (isdigit(s[i])) dig=true;
            if (i>=2 && s[i]==s[i-1] && s[i]==s[i-2]) triple=true;
        }
        cout << (up && low && dig && !triple ? "VALID" : "INVALID") << endl;
    }
    return 0;
}
```

### Q44. Check Whether a String Is Made by Repeating a Substring
Problem Statement Given a string s, check whether it can be constructed by taking one of
its substrings and appending multiple copies of that substring.
Input Format A single line containing string s.

Output Format Print true if the string is formed by repeating a substring; otherwise,
print false.
Constraints 1 ≤ Length of s ≤ 10^4; lowercase English letters only.
Sample Test Cases
Test Case Input Expected Output
Sample 1 abab true
Sample 2 aba false

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s; getline(cin, s); bool repeated=false;
    for (int len=1; len<=s.length()/2; len++) {
        if (s.length()%len != 0) continue;
        bool same=true;
        for (int i=len; i<s.length(); i++)
            if (s[i] != s[i%len]) { same=false; break; }
        if (same) { repeated=true; break; }
    }
    cout << (repeated ? "true" : "false");
    return 0;
}
```

### Q45. Check Whether Two Strings Are Anagrams
Problem Statement Two strings are anagrams if one can be formed by rearranging the
other, using every character exactly once. Comparison is case-
sensitive and spaces and special characters are included.
Input Format First line contains string A. Second line contains string B.
Output Format Print Anagrams if they are anagrams; otherwise, print Not anagrams.
Constraints 0 ≤ |A|, |B| ≤ 10^5; comparison is case-sensitive.
Sample Test Cases
Test Case Input Expected Output
Sample 1 Code
edco
Anagrams
Sample 2 Hello
Hell
Not anagrams

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;
int main() {
    string a, b; getline(cin, a); getline(cin, b);
    if (a.length() != b.length()) {
        cout << "Not anagrams"; return 0;
    }
    sort(a.begin(), a.end()); sort(b.begin(), b.end());
    cout << (a == b ? "Anagrams" : "Not anagrams");
    return 0;
}
```

### Q46. Check Whether a String Is Super ASCII
Problem Statement A string is Super ASCII if the frequency of each character equals its
alphabet position: a=1, b=2, ..., z=26. Determine whether each string
satisfies this rule.
Input Format First line contains T, followed by T lowercase strings.
Output Format For each test case, print Yes or No.
Constraints 1 ≤ T ≤ 100; 1 ≤ string length ≤ 400; lowercase letters only.
Sample Test Cases
Test Case Input Expected Output
Sample 1 2
Bba
hjgg
Yes
No

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    int t; cin >> t;
    while (t--) {
        string s; int f[26]={0}; cin >> s;
        for (int i=0; i<s.length(); i++) f[s[i]-'a']++;
        bool ok=true;
        for (int i=0; i<26; i++)
            if (f[i] && f[i] != i+1) { ok=false; break; }
        cout << (ok ? "Yes" : "No") << endl;
    }
    return 0;
}
```

### Q47. Reverse the Order of Words in a Sentence
Problem Statement Given a sentence with words separated by spaces, reverse the order
of the words while keeping the characters within each word
unchanged.
Input Format A single line containing a sentence. It may contain letters, digits,
punctuation, and spaces.
Output Format Print the sentence with its word order reversed.
Constraints 1 ≤ sentence length ≤ 10^4.
Sample Test Cases
Test Case Input Expected Output
Sample 1 I am an engineering
student
student engineering an
am I
Sample 2 I am cat cat am I

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main() {
    string s, w, a[1000]; int n=0;
    getline(cin, s); stringstream ss(s);
    while (ss >> w) a[n++]=w;
    for (int i=n-1; i>=0; i--) {
        cout << a[i];
        if (i) cout << " ";
    }
```

```cpp
    return 0;
}
```

### Q48. Remove Adjacent Duplicate Pairs Repeatedly
Problem Statement Repeatedly remove pairs of adjacent identical characters until no
adjacent pair remains. A removal may create another pair that must
also be removed. Print EMPTY if the final string is empty.
Input Format A single string S containing lowercase English letters.
Output Format Print the final cleaned string, or EMPTY if it becomes empty.
Constraints 1 ≤ Length of S ≤ 100000; lowercase English letters only.
Sample Test Cases
Test Case Input Expected Output
Sample 1 abbaca ca
Sample 2 azxxzy ay

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s, result; cin >> s;
    for (int i=0; i<s.length(); i++) {
        if (!result.empty() && result.back()==s[i]) result.pop_back();
        else result += s[i];
    }
    cout << (result.empty() ? "EMPTY" : result);
    return 0;
}
```

### Q49. Rotate a String to the Left by N Positions
Problem Statement Perform a left rotation of a string S by n positions. If n exceeds the
string length, use n modulo the string length.
Input Format First line contains string S. Second line contains integer n.
Output Format Print the string after left rotation.
Constraints 1 ≤ |S| ≤ 10^5; 0 ≤ n ≤ 10^9; English alphabet characters only.
Sample Test Cases
Test Case Input Expected Output
Sample 1 codetantra\n4 tantracode
Sample 2 Icecream\n10 ecreamIc

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string s; long long n; cin >> s >> n;
    n %= s.length();
    cout << s.substr(n) + s.substr(0, n);
    return 0;
}
```

### Q50. Initialize a student record
PROBLEM STATEMENT
Define Student with roll, name and marks. Read and display the record.
INPUT FORMAT
Roll, name and marks.
OUTPUT FORMAT
Display the record.
SAMPLE INPUT
12 Riya 88.5
SAMPLE OUTPUT
12 Riya 88.5
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Student{
      int roll;
      string name;
      float marks;
};
    Student s;
    cin>>s.roll>>s.name>>s.marks;
    cout<<s.roll<<" "<<s.name<<" "<<s.marks;
    return 0;
}
```

### Q51. Average marks using structure
PROBLEM STATEMENT
Store three subject marks in a Result structure and calculate average.
INPUT FORMAT
Name and three marks.
OUTPUT FORMAT
Print average.
SAMPLE INPUT
Asha 80 90 70
SAMPLE OUTPUT
80
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Result{
string name;
       float a,b,c;
};
    Result r;
    cin>>r.name>>r.a>>r.b>>r.c;
    cout<<(r.a+r.b+r.c)/3.0;
    return 0;
}
```

### Q52. Add complex numbers
PROBLEM STATEMENT
Define Complex with real and imaginary parts. Add two complex numbers.
INPUT FORMAT
Four integers: real and imaginary parts of each.
OUTPUT FORMAT
Print sum in a + bi form.
SAMPLE INPUT
2 3 4 5
SAMPLE OUTPUT
6 + 8i
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {
    struct Complex{int real,imag;};
    Complex a,b,c;
    cin>>a.real>>a.imag>>b.real>>b.imag;
    c.real=a.real+b.real;
    c.imag=a.imag+b.imag;
    cout<<c.real<<" + "<<c.imag<<"i";
    return 0;
}
```

### Q53. Compare two dates
PROBLEM STATEMENT
Define Date and determine whether two dates are identical.
INPUT FORMAT
Two dates as day month year.
OUTPUT FORMAT
Print Same or Different.
SAMPLE INPUT
14 11 2026 14 11 2026
SAMPLE OUTPUT
Same
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {
    struct Date{int day,month,year;};
    Date a,b;
    cin>>a.day>>a.month>>a.year>>b.day>>b.month>>b.year;
    cout<<((a.day==b.day&&a.month==b.month&&a.year==b.year)?"Same":"Different");
    return 0;
}
```

### Q54. Display array of students
PROBLEM STATEMENT
Use an array of structures to read and display n student roll/name records.
INPUT FORMAT
n followed by n roll/name pairs.
OUTPUT FORMAT
Display each record on a new line.
SAMPLE INPUT
2

1 Aman
2 Neha
SAMPLE OUTPUT
1 Aman
2 Neha
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Student{
    int roll;
    string name;
    };
    int n;
    cin>>n;
    Student s[100];
    for(int i=0;i<n;i++)cin>>s[i].roll>>s[i].name;
    for(int i=0;i<n;i++)cout<<s[i].roll<<" "<<s[i].name<<endl;
    return 0;
}
```

### Q55. Search student by roll
PROBLEM STATEMENT
Store n students and search by roll number.
INPUT FORMAT
n records followed by target roll.
OUTPUT FORMAT
Print matching name or Not Found.
SAMPLE INPUT
2 10 Aman 11 Neha 11
SAMPLE OUTPUT
Neha
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Student{int roll;
    string name;};
    int n,key;
    cin>>n;
    Student s[100];
    for(int i=0;i<n;i++)
cin>>s[i].roll>>s[i].name;
    cin>>key;
    bool f=false;
    for(int i=0;i<n;i++)if(s[i].roll==key){
cout<<s[i].name;f=true;break;
}
```
if(!f)

```cpp
cout<<"Not Found";
    return 0;
}
```

### Q56. Pass structure by value
PROBLEM STATEMENT
Pass Circle by value to a function that returns its area using pi=3.14.
INPUT FORMAT
Radius.
OUTPUT FORMAT
Print area.
SAMPLE INPUT
5
SAMPLE OUTPUT
78.5
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
struct Circle {
    double radius;
};
double area(Circle c) {
    return 3.14 * c.radius * c.radius;
}
int main() {
    Circle c;
    cin >> c.radius;
    cout << area(c);
    return 0;
}
```

### Q57. Pass structure by reference
PROBLEM STATEMENT
Pass Point by reference to shift x and y by k.
INPUT FORMAT
x, y and k.
OUTPUT FORMAT
Print updated coordinates.
SAMPLE INPUT
2 3 5
SAMPLE OUTPUT
7 8
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
struct Point {
    int x, y;
};
```

```cpp
void shift(Point &p, int k) {
    p.x += k;
    p.y += k;
}
int main() {
    Point p;
    int k;
    cin >> p.x >> p.y >> k;
    shift(p, k);
    cout << p.x << " " << p.y;
    return 0;
}
```

### Q58. Return a structure from function
PROBLEM STATEMENT
Return a structure containing sum and product of two integers.
INPUT FORMAT
Two integers.
OUTPUT FORMAT
Print sum and product.
SAMPLE INPUT
4 5
SAMPLE OUTPUT
9 20
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
struct Calc {
    int sum, product;
};
Calc calculate(int a, int b) {
    Calc c;
    c.sum = a + b;
    c.product = a * b;
    return c;
}
int main() {
    int a, b;
    cin >> a >> b;
    Calc c = calculate(a, b);
    cout << c.sum << " " << c.product;
    return 0;
}
```

### Q59. Nested date of birth

PROBLEM STATEMENT
Student contains a nested Date member. Read and display name and date of birth.
INPUT FORMAT
Name, day, month and year.
OUTPUT FORMAT
Display name and date.
SAMPLE INPUT
Riya 5 8 2007
SAMPLE OUTPUT
Riya 5/8/2007
#### C++ Solution
```cpp
#include <iostream>
using namespace std;
int main() {
    struct Date{int day,month,year;};
    struct Student{string name;
    Date dob;};
    Student s;
    cin>>s.name>>s.dob.day>>s.dob.month>>s.dob.year;
    cout<<s.name<<" "<<s.dob.day<<"/"<<s.dob.month<<"/"<<s.dob.year;
    return 0;
}
```

### Q60. Years of service using nested structure
PROBLEM STATEMENT
Employee contains YearInfo with joining year and current year. Calculate completed years.
INPUT FORMAT
Name, joining year and current year.
OUTPUT FORMAT
Print completed years.
SAMPLE INPUT
Aman 2020 2026
SAMPLE OUTPUT
6
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct YearInfo{int joining,current;};
    struct Employee{string name;YearInfo years;};
    Employee e;cin>>e.name>>e.years.joining>>e.years.current;cout<<e.years.current-e.years.joining;
    return 0;
}
```

### Q61. Filter products by price
PROBLEM STATEMENT
Read n products and display those whose price exceeds a limit.
INPUT FORMAT
n products followed by limit.
OUTPUT FORMAT
Display matching IDs and names.
SAMPLE INPUT
2 1 Pen 10 2 Bag 800 100
SAMPLE OUTPUT
2 Bag

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Product{int id;string name;double price;};
    int n;cin>>n;
Product p[100];
for(int i=0;i<n;i++)
cin>>p[i].id>>p[i].name>>p[i].price;double lim;
cin>>lim;
for(int i=0;i<n;i++)if(p[i].price>lim)cout<<p[i].id<<" "<<p[i].name<<endl;
    return 0;
}
```

### Q62. Total and average product prices
PROBLEM STATEMENT
Read n product prices and calculate total and average.
INPUT FORMAT
n followed by product ID and price.
OUTPUT FORMAT
Print total and average.
SAMPLE INPUT
3 1 10 2 20 3 30
SAMPLE OUTPUT
60 20
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Product{int id;double price;};
    int n;double sum=0;cin>>n;Product p[100];
    for(int i=0;i<n;i++){cin>>p[i].id>>p[i].price;sum+=p[i].price;}
    cout<<sum<<" "<<sum/n;
    return 0;
}
```

### Q63. Sort students by marks
PROBLEM STATEMENT
Sort student records in descending order of marks.
INPUT FORMAT
n followed by roll, name and marks.
OUTPUT FORMAT
Display sorted records.
SAMPLE INPUT
2 1 Aman 70 2 Neha 90
SAMPLE OUTPUT
2 Neha 90
1 Aman 70
#### C++ Solution

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Student{int roll;string name;float marks;};
int n;
cin>>n;Student s[100];
for(int i=0;i<n;i++)cin>>s[i].roll>>s[i].name>>s[i].marks;
for(int i=0;i<n-1;i++)
for(int j=i+1;j<n;j++)
   if(s[j].marks>s[i].marks){Student t=s[i];s[i]=s[j];s[j]=t;}
for(int i=0;i<n;i++)cout<<s[i].roll<<" "<<s[i].name<<" "<<s[i].marks<<endl;
    return 0;
}
```

### Q64. Find youngest person
PROBLEM STATEMENT
Read n people and display the youngest person.
INPUT FORMAT
n followed by name and age.
OUTPUT FORMAT
Print name and age.
SAMPLE INPUT
3 Aman 20 Neha 19 Ravi 21
SAMPLE OUTPUT
Neha 19
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Person{string name;int age;};
    int n,b=0;cin>>n;
    Person p[100];
    for(int i=0;i<n;i++){cin>>p[i].name>>p[i].age;if(i==0||p[i].age<p[b].age)b=i;}
    cout<<p[b].name<<" "<<p[b].age;
    return 0;
}
```

### Q65. Find highest salary
PROBLEM STATEMENT
Read employee records and display the employee with maximum salary.
INPUT FORMAT
n followed by ID, name and salary.
OUTPUT FORMAT
Print highest-paid employee.
SAMPLE INPUT
2 1 Aman 35000 2 Neha 42000
SAMPLE OUTPUT
2 Neha 42000

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <algorithm>
#include <cctype>
#include <cmath>
#include <iomanip>
using namespace std;
int main() {
    struct Employee{int id;string name;double salary;};
    int n,b=0;cin>>n;
    Employee e[100];
    for(int i=0;i<n;i++){cin>>e[i].id>>e[i].name>>e[i].salary;if(i==0||e[i].salary>e[b].salary)b=i;}
    cout<<e[b].id<<" "<<e[b].name<<" "<<e[b].salary;
    return 0;
}
```

### Q66. Average marks by passing array to function
PROBLEM STATEMENT
Pass an array of Student objects to a function that returns average marks.
INPUT FORMAT
n followed by names and marks.
OUTPUT FORMAT
Print average.
SAMPLE INPUT
3 Aman 70 Neha 80 Ravi 90
SAMPLE OUTPUT
80
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
struct Student {
    string name;
    float marks;
};
float avg(Student s[], int n) {
    float sum = 0;
    for (int i = 0; i < n; i++)
        sum += s[i].marks;
    return sum / n;
}
int main() {
    int n;
    cin >> n;
    Student s[100];
    for (int i = 0; i < n; i++)
        cin >> s[i].name >> s[i].marks;
```

```cpp
    cout << avg(s, n);
    return 0;
}
```

### Q67. Calculate shopping bill
PROBLEM STATEMENT
Store item name, quantity and price in an array of structures and calculate total bill.
INPUT FORMAT
n followed by item, quantity and price.
OUTPUT FORMAT
Print total bill.
SAMPLE INPUT
2 Pen 3 10 Book 2 50
SAMPLE OUTPUT
130
#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <algorithm>
#include <cctype>
#include <cmath>
#include <iomanip>
using namespace std;
int main() {
    struct Item{string name;int qty;double price;};
int n;
double total=0;
cin>>n;
Item a[100];
for(int i=0;i<n;i++){
cin>>a[i].name>>a[i].qty>>a[i].price;
total+=a[i].qty*a[i].price;
}cout<<total;
    return 0;
}
```

### Q68. Copy structure object
PROBLEM STATEMENT
Read a Student object, assign it to another object and display both.
INPUT FORMAT
Roll, name and marks.
OUTPUT FORMAT
Display both records.
SAMPLE INPUT
7 Meera 91
SAMPLE OUTPUT
7 Meera 91
7 Meera 91
#### C++ Solution

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    struct Student{int roll;string name;float marks;};
    Student a,b;
    cin>>a.roll>>a.name>>a.marks;
    b=a;
    cout<<a.roll<<" "<<a.name<<" "<<a.marks<<endl<<b.roll<<" "<<b.name<<" "<<b.marks;
    return 0;
}
```

### Q69. Total and highest marks with functions
PROBLEM STATEMENT
Use separate functions on an array of Student objects to calculate total and highest marks.
INPUT FORMAT
n followed by names and marks.
OUTPUT FORMAT
Print total and highest.
SAMPLE INPUT
3 A 60 B 90 C 75
SAMPLE OUTPUT
225 90
#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
struct Student {
    string name;
    int marks;
};
int total(Student s[], int n) {
    int t = 0;
    for (int i = 0; i < n; i++)
        t += s[i].marks;
    return t;
}
int high(Student s[], int n) {
    int h = s[0].marks;
    for (int i = 1; i < n; i++)
        if (s[i].marks > h)
            h = s[i].marks;
    return h;
}
int main() {
    int n;
    cin >> n;
```

```cpp
    Student s[100];
    for (int i = 0; i < n; i++)
        cin >> s[i].name >> s[i].marks;
    cout << total(s, n) << " " << high(s, n);
    return 0;
}
```

### Q70. Store and Display Student Details Using Nested Structures
Problem Statement Store and display student details using nested structures. Student
contains regdno, name, and a nested Date structure containing day,
month, and year.
Input Format First line: registration number. Second line: student name. Third line:
day month year.
Output Format Display Number, Name, and Joining date in the required format.
Constraints 1 ≤ regdno ≤ 10^9.
Sample Test Cases
Test Case Input Expected Output
Sample 1 1001
Sachin
12 06 1987
Number: 1001
Name: Sachin
Joining date: 12-6-
1987

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
struct Date { int day, month, year; };
struct Student { int regdno; string name; Date joiningDate; };
int main() {
    Student s;
    cin >> s.regdno >> s.name;
    cin >> s.joiningDate.day >> s.joiningDate.month >> s.joiningDate.year;
    cout << "Number: " << s.regdno << endl;
    cout << "Name: " << s.name << endl;
    cout << "Joining date: " << s.joiningDate.day << "-"
         << s.joiningDate.month << "-" << s.joiningDate.year;
    return 0;
}
```

### Q71. Manage Student Records and Find the Topper
Problem Statement Define Student with rollNo, name, marks in 3 subjects, and average.
Input student details, calculate averages, display all records, and find
the student with the highest average.
Input Format First line contains n. For each student: roll number, name, and marks
in 3 subjects.
Output Format Display each student name and average, followed by Topper: name.
Constraints 1 ≤ n ≤ 50; marks range from 0 to 100.
Sample Test Cases
Test Case Input Expected Output
Sample 1 3
101 Alice 85 90 88
Alice: 87.67
Bob: 77.67

102 Bob 75 80 78
103 Carol 95 92 94
Carol: 93.67
Topper: Carol

#### C++ Solution
```cpp
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;
struct Student { int rollNo, marks[3]; string name; float average; };
void inputStudent(Student &s) {
    cin >> s.rollNo >> s.name;
    int sum=0;
    for (int i=0; i<3; i++) { cin >> s.marks[i]; sum += s.marks[i]; }
    s.average = sum / 3.0;
}
int main() {
    int n; cin >> n; Student s[50];
    for (int i=0; i<n; i++) inputStudent(s[i]);
    int top=0; cout << fixed << setprecision(2);
    for (int i=0; i<n; i++) {
        cout << s[i].name << ": " << s[i].average << endl;
        if (s[i].average > s[top].average) top=i;
    }
    cout << "Topper: " << s[top].name;
    return 0;
}
```

### Q72. Find the Order with the Highest Total Cost
Problem Statement Each order contains Order ID, Product Name, Quantity, and Price per
Unit. Calculate each total cost and display the order with the highest
total. If tied, select the smaller Order ID.
Input Format First line contains N. Each of the next N lines contains OrderID
ProductName Quantity PricePerUnit.
Output Format Display Order ID, Product, Quantity, Price per Unit, and Total Cost.
Constraints 1 ≤ N ≤ 1000; product name contains no spaces.
Sample Test Cases
Test Case Input Expected Output
Sample 1 3
101 Laptop 2 50000
102 Mouse 5 800
103 Keyboard 3 1500
Order ID: 101
Product: Laptop
Quantity: 2
Price per Unit: 50000
Total Cost: 100000

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
struct Order { int id, quantity, price; string product; long long total; };
int main() {
    int n; cin >> n; Order o[1000];
    for (int i=0; i<n; i++) {
        cin >> o[i].id >> o[i].product >> o[i].quantity >> o[i].price;
        o[i].total = 1LL * o[i].quantity * o[i].price;
    }
    int best=0;
    for (int i=1; i<n; i++)
        if (o[i].total > o[best].total ||
           (o[i].total == o[best].total && o[i].id < o[best].id)) best=i;
```

```cpp
    cout << "Order ID: " << o[best].id << endl;
    cout << "Product: " << o[best].product << endl;
    cout << "Quantity: " << o[best].quantity << endl;
    cout << "Price per Unit: " << o[best].price << endl;
    cout << "Total Cost: " << o[best].total;
    return 0;
}
```

### Q73. Identify the Patient Requiring Immediate Medical Attention
Problem Statement Each patient has Patient ID, Name, and a nested MedicalRecord
containing Age, Blood Group, and Severity Score. Select the highest
severity score; if tied, select the older patient; if still tied, select the
smaller Patient ID.
Input Format First line contains N. Each of the next N lines contains PatientID
Name Age BloodGroup SeverityScore.
Output Format Display Patient ID, Name, Age, Blood Group, and Severity Score of
the selected patient.
Constraints 1 ≤ N ≤ 1000; 1 ≤ Age ≤ 120; 1 ≤ Severity Score ≤ 100; name contains
no spaces.
Sample Test Cases
Test Case Input Expected Output
Sample 1 3
101 Rahul 45 O+ 78
102 Neha 60 A+ 92
103 Aman 55 B+ 85
Patient ID: 102
Name: Neha
Age: 60
Blood Group: A+
Severity Score: 92

#### C++ Solution
```cpp
#include <iostream>
#include <string>
using namespace std;
struct MedicalRecord { int age; string bloodGroup; int severityScore; };
struct Patient { int patientID; string name; MedicalRecord medical; };
int main() {
    int n; cin >> n; Patient p[1000];
    for (int i=0; i<n; i++)
        cin >> p[i].patientID >> p[i].name >> p[i].medical.age
            >> p[i].medical.bloodGroup >> p[i].medical.severityScore;
    int best=0;
    for (int i=1; i<n; i++) {
        if (p[i].medical.severityScore > p[best].medical.severityScore ||
```
           (p[i].medical.severityScore == p[best].medical.severityScore &&
            p[i].medical.age > p[best].medical.age) ||
           (p[i].medical.severityScore == p[best].medical.severityScore &&
            p[i].medical.age == p[best].medical.age &&
```cpp
            p[i].patientID < p[best].patientID)) best=i;
    }
    cout << "Patient ID: " << p[best].patientID << endl;
    cout << "Name: " << p[best].name << endl;
    cout << "Age: " << p[best].medical.age << endl;
    cout << "Blood Group: " << p[best].medical.bloodGroup << endl;
    cout << "Severity Score: " << p[best].medical.severityScore;
    return 0;
}
```
