---
title: "Unit 4: Strings — Essential & Desirable C++ Programs"
course: "Programming for Problem Solving using C++ (26IT101ESB)"
unit: "Unit 4"
category: "programs"
language: "cpp"
source_file: "String_essential_desirable_cpp.pdf"
pages: 11
extraction_method: "ocr_tesseract_5"
topics:
  - strings
  - c-strings
  - anagrams
  - string-rotation
  - encryption
  - essential-and-desirable-programs
---

# Unit 4: Strings — Essential & Desirable C++ Programs

> **Source:** `String_essential_desirable_cpp.pdf` | **Pages:** 11 | **Extraction:** OCR (Tesseract 5)

## Contents

- [01. Check Whether a Binary String Can Be Made Uniform](#01-check-whether-a-binary-string-can-be-made-uniform)
- [02. Count Vowels, Consonants, Digits, and White Spaces](#02-count-vowels-consonants-digits-and-white-spaces)
- [03. Check Alternating Two-Letter Ticket Code](#03-check-alternating-two-letter-ticket-code)
- [04. Decode a 4-Bit Encoded String](#04-decode-a-4-bit-encoded-string)
- [05. Validate a Book Code](#05-validate-a-book-code)
- [06. Check Whether a String Is a Repeated Substring](#06-check-whether-a-string-is-a-repeated-substring)
- [07. Check Whether Two Strings Are Anagrams](#07-check-whether-two-strings-are-anagrams)
- [08. Reverse the Order of Words in a Sentence](#08-reverse-the-order-of-words-in-a-sentence)
- [09. Encrypt Communication Logs](#09-encrypt-communication-logs)
- [10. Rotate a String Left by N Positions](#10-rotate-a-string-left-by-n-positions)
- [11. Check Whether a String Is a Super ASCII String](#11-check-whether-a-string-is-a-super-ascii-string)

## 01. Check Whether a Binary String Can Be Made Uniform

### Problem Statement

34.12. Check Whether a Binary String Can Be Made Unifor... A’ |

Nafesh-has a binary number D, made up of only 0's and 1's. He wants al
in the number to be identical. To achieve this. he can change exactly one |
switching 0 to 1 or 1 toO Itit's possible to make all digits the same (either
all 1's) by flipping just one digit, print "YES": otherwise print "NO"
Input Format:
* Asingle line that contains a binary string D consisting only of the c
and 1
Output Format:
Print
- YES if all digits can be made identical by flipping exactly one digit
* NO otherwise
Constraints :
*1<Length of D < 10
Note:
- Astring that is already made up of identical digits results in NO bec
flip is required
+ For a string containing only one digit, flipping that digit still leaves a
identical, so the answer is YES
Sample Test Cases

### C++ Solution

```cpp

& © uniforms... . (© Submit) 1,
Shed #include <iostream> 8
the digits 5 2 #include <c string> 2
digit 3 using namespace std; ®
all 0's or 4 int main(){
char a[1000];
cin.getline(a,100);
int 0=0,z=0;
haracters 0 8 4 for(int i=0;a[i]!="\0';i++){
j if (a[i]=="0'){
zt++;
: yelse{
O+t+;
}
aa }if (z==1| |o==1){
cout << "YES";
yelse{
cout <<"NO";
}
}
ause no 20
21
II digits 22
23
24
25
+
Terminal  & Test cases a
pam Sp iE:
```

## 02. Count Vowels, Consonants, Digits, and White Spaces

### Problem Statement

34.14. Count Vowels, Consonants, Digits, and White Spaces AL
ce
wee = youTe developing a text analysis tool for a Gigital archive that he
uncover the Composition of any sentence entered by a user. Every charac
semience Belongs to one of four categories: vowels. consonants. d gits, or
Your task is to write a program thai scans the given string and counts the r
MOwess . consonants. digits. and white spaces present in it, then displays t
Consider both uppercase and jowercase letters while identifying vowels a
input Format:
A single ime that contains a string that may include
~ Uppercase letters (A-Z)
+ Lowercase letters (a-z}
- Digts (0-0
Digss (0-9
+ Other printaite ASCH characters
Output Format:
Print the counts in the following format

### C++ Solution

```cpp
S © countStri...
Sra eee > tm -
te 5 1 #include <iostream S
Ss ies a, : #include <cstring 3
cas 3 using namespace std; 2
= 4 , int main(){
char a[1000e];
int v=0,c=0,d=0,w=0;
vumber of *s . 2
cin. getline(a,10e0);
he results 8 ; for(int i=0;a[i]!=' @' ;i+4){
| Sa' oy
if(a[iJ=='a'||a[iJ=='a' | |a[i]=="e'| |a{i]=="e' | Ja[ij=='i']| |
am | a[iJ=='I' | |afi]=="0" | |ali]=='0" | |ali]=="u' |lafi}=="u"yq |
| 10 Vt+; |
fe oe }else if(a[i]>="0'&&ali]<="9'){ /
poe d+;
; bis pers yelse if(a[iJ==" '){ j
| 14 Wit;
ASE oy yelse if((ali]>='a'&&a[i]<='"z")||(ali]>="A'&&al[i] |
| Sie ort i
C++3
/ 17 } |
}cout << "Vowels = "<<v<<endl; }
cout <<"Consonants = "<<c<<endl; |
cout <<"Digits = ""<<d<<endl;
cout <<"White spaces = "<<w<<endl];
} i
23
24
25
£3 Termina & Test cases
ro [oon a) ASO
```

## 03. Check Alternating Two-Letter Ticket Code

### Problem Statement

a
E¥ery Yay, Selvan travels to his office by train and receives a ticket with
consisting of uppercase English letters. He considers the day successfu
code contains exactly two distinct letters that appear ina perfectly alterr
Pattern (€.g., ABABAB or XYXY). If the code contains more than two dis
only one distinct letter, or the alternating pattern is broken at any positior
Considered unsuccessful. Given the ticket code for multiple test cases, c
whether each day is successful by printing "YES" or "NO"
Input Format:
+ The first line contains an integer T’, representing the number of te
+ Each of the next T lines contains a string S consisting of uppercé
letters
Output Format:
- For each test case, print YES if the string contains exactly two di
in a perfect alternating pattern; otherwise, print NO
Constraints:
aa | T < 100
+ 2 < Length of S < 1000
- S contains only uppercase English letters
Sample Test Case 1
Input
The string contains exactly two distinct letters, K and |. They appear in <
alternating patterr

### C++ Solution

```cpp
"eee SMS LeU support Logout @
s 2 mas : 2
—————— > (OSaamm = "
arcode raf uae le <iostream 3 e
@ 2 #include <string> ®
| if the ticket 2 ; % A = ¢
oe 3 using namespace std; E
rating eee Se 2
ao 4 y int main(){ &
tinct letters 5 intat
1, the day is P : +
J 6 cin >> t;

letermine 7 ; while(t--){

string s ;

cin >> s;

10
2st Cases 11 bool flag=true;
ase English 12

: if(s.length()<2||s[0]==s[1]){

flag=false;

% yelse{
stinct letters 16 is for(int i=2;s[i]!='\e';i++){

4 if (s[i]!=s[i-2]){

flag =false;

break;

}

}

: }if (flag){

cout <<"YES\n";

yy jelse{

cout <<"NO\n";

}

}

}
perfect!
P y (8 Terminal & Test cases

(a) 5
> eB :
```

## 04. Decode a 4-Bit Encoded String

### Problem Statement

414. Decode a 4-Bit Encoded String A
=e
rai, a-fan of the great mathematician Ramanujan, has designed an €
scheme for the first 16 lowercase English letters (a to p). Each letter is
using exactly 4 binary bits, where each bit indicates whether the letter
first or second half of the current group of letters. The 4-bit values rang
to 1111, corresponding to a to p respectively i
Given a binary encoded string decode it by converting every group o
corresponding lowercase letter
Input Format:
* The first line contains an integer NV, representing the length of t!
string
* The second line contains a binary string S of length N
Output Format:
« Print the decoded string without any spaces between the decod
Constraints: I
-4 N < 10°
+ N is a multiple of 4
Note:
@0@@ represents a
@@@1 represents b
1111 represents p
Each group of exactly 4 bits produces one lowercase letter

### C++ Solution

```cpp
veUbtech01890kietedu ~ Support Logout @
@ C decodeSt z .
ee {© submit! 5
4a #include <iostream> 3
ncoding a 2 #include <string> 3
> represented ; 3 using namespace std; »
belongs to the 4 , int main(){
le from 0000 5 int n;
cin >> n;
string s;
f 4 bits into its 8 cin >> s;
; for(int i=0;i<n;i+=4){
int num=0;
stl) |e, for(int j=i;j<i+4;j++){
1e encoded 12 num=num*2+(s[j]-'@');
}
| 14 cout <<char('a'+num) ;
}
}
ed letters. 17
18
19
20
21
Terminal Test cases or
a ae > BS
ay
```

## 05. Validate a Book Code

### Problem Statement

34.1. Validate a Book Code A’
f al library assigns a unique book Code to every newly added book
codé must Satisfy two conditions
+ It must contain at least one uppercase letter, at least one lowerc:
and at least one digit
* No character should appear more than twice consecutively. For e
AAbook12 is valid, but AAAbo0k 12 is invalid because A appears tl
a row.
Given multiple book codes, write a C++ program to determine whether e
VALID or INVALID
Input Format:
+ The first line contains an integer T representing the number of tes
* Each of the next T lines contains a string S representing a book c:
Output Format:
For each test case print
* VALID if the book code satisfies all the conditions
* INVALID otherwise
Print each result on a separate line
Constraints :
°-1<7< 100
+ 1 < Length of S < 1000
Note: ;
* Uppercase and lowercase letters are treated as different character:
+ The consecutive-character condition applies to the exact character
example, Aa does not contain two consecutive occurrences of the s
character

### C++ Solution

```cpp

ane-| ® © validateB ,
A valid book ti #include iostream> 5
@ 2 #include <string iE
USINg namespace std; ;
ise letter 4 , int main()¢ |
xample . =p eee
1ree times in 7 ; while(t--){
| 8 string s; ;
ach code is | 9 bool flag=true; ;
int count =1;
cin >> s; :
: for(int 1=0;i<s.length();i++){ i
t cases ee if (s[i]>='A'@&s[i]<='2')
ode | 14 Sut;
else if (s[i]>='a'&&s[i]<='z') /
1+;
| 17 else if(s[i]>="0'8&s[i]<='9')
d++;
y if(i>e){
if(s[i]==s[i-1])
count++;
}if (count>2)
flag=false;
}
if (U>@&&1>e&&d>0&&Flag==true)
cout <<"VALID\n";
i 27 else
For 28 cout <<"INVALID\n";
ame ES Terminal 6 Test cases
```

## 06. Check Whether a String Is a Repeated Substring

### Problem Statement

3618. cneck Whether a String Is a Repeated Substring aA
co
Write a C++ program to determine whether a given string can be constr
repeating one of its substrings multiple times
Print true if the string is formed by repeating a substring at least twice ¢
print false
Input Format:
The input consists of a single line containing a string s of lowerc
letters
Output Format:
Print
* true if the string can be constructed by re} eating one of its subs
repeating
twice
+ false otherwise
Constraints :
+ 1 <Length of s < 10?
Sample Tes_Cases

### C++ Solution

```cpp
20btechO1890kietedu ~ support oere
o C repeated
Br on cee ete
od Te fa)
using namespace std; 5)
vy int main(){
therwise, 5 stringhs:
cins>>ks;
nt n=s.length();
bool flag=false;
ase English 9 : for(int i=1;i<=n/2;i++){
ait) if (n%i==0){
string sub=s.substr(0,i);
string temp="";
¥ for(int j=0;j<n/i;j++){
rings at least 14 temp =temp+sub;
}
' if (temp==s){
flag=true; /
break; |
}
i
}if (flag==true) |
+ 22 cout<<"true"; |
else |
cout <<"false"; |
}
26
27
28
Terminal Test cases
> Ao B :
re [on
```

## 07. Check Whether Two Strings Are Anagrams

### Problem Statement

34.140. Check Whether Two Strings Are Anagrams [ 08:01 are
j sings are said to be anagrams if one string can be formed by rearra
Characters of the other using each character exactly once
A digital text-processing system needs to compare two strings based on t
character composition. Character comparison is case-sensitive, and all c
including spaces and special characters, must be considered
Write a C++ program to determine whether the given two strings are anac
Input Format:
+ The first line contains string A
* The second line contains string B.
+ Both strings may contain uppercase letters, lowercase letters digits
and special characters.
Output Format:
+ Print "Anagrams" if the two strings are anagrams; otherwise, print"
anagrams"
pera altys.
* 0 <_Lengthof A, Length of B < 10°
Note:
+ Spaces and special characters are treated as normal characters anc
included in the comparison
Sample Test Cases

### C++ Solution

```cpp
ee Support | Logout a
® C anagram.. ~ u
Ss ———_____ (© Sami 5
rE 1 #include <iostream S
naing the 5 2 #include <cstring> 2
using namespace std; »
vy int main(){
heir 5 int sum1=0, sum2=0;
haracters 6 char a[1000],b[1000];
cin.getline(a,10ee);
cin.getline(b,1000);
rams Sgt for(int i=0;a[i]!=0;i++){
sumi+=int(a[i]);
4 }for(int i=0;b[i]!=0;i++){
sum2+=int(b[i]);
' }if (sum1==sum2){
, Spaces, 14 cout <<"Anagrams";
y yelse{
| 16 cout << "Not anagrams";
Leia, }
Not 18 }
19
20
2
22
j must be
ME £3 Terminal & Test cases
cn > Ao B :
```

## 08. Reverse the Order of Words in a Sentence

### Problem Statement

35.12. Reverse the Order of Words in a Sentence GEpPAcce
co
GWeri a sentence consisting of one or more words separated by spaces, write |
program to reverse the order of the words while keeping the characters within
word unchanged.
The output should contain the same words as the input, arranged in reverse or
{input Format:
+ The input consists of a single line containing a sentence
* The sentence may contain letters, digits, punctuation marks, and space
Output Format:
* Print the sentence with the words arranged in reverse order, separated |
single space.
Constraints:
+ 1 < Length of the sentence < 104
Note: Punctuation marks attached to a word are considered part of that word
{
Sample Test Cases

### C++ Solution

```cpp
s CG: reversew > a .
oe 4 #include <iostream> 3
a GES al 2 #include <string 3
eal 3 using namespace std; A)
y int main(){
string s;
ger 6 getline(cin,s);
int e=s.length()-1;
y for(int i=s.length()-1;1>=0;i--){
, if(s[iJ==' '' || i==0){
int st;
if (i==0)
st=0;
ya 13 else
st =i+1;
v, for(int j=st;j<=e;j++){
cout << s[j];
yif(i!=e)
coute<<"e!s
e=i-1;
}
}
" 22 }
23
24
25
26
27
28
ES Terminal & Test cases
a oo a GS
```

## 09. Encrypt Communication Logs

### Problem Statement

Boscom company encrypts communication logs before storing the
transmission, attackers may inject duplicate characters consecutively to «
the receiver. A message is considered clean if no two adjacent characters
same
Your task is to repeatedly remove every pair of adjacent identical character
message until no such pair remains
If removing a pair creates a new adjacent identical pair, that pair must also
removed. If the resulting string is empty, print EMPTY; otherwise, print the |
cleaned string.
Input Format:
+ The input consists of a single line containing a string S of lowercase
letters .
Output Format:
° Enneine final string after repeatedly removing adjacent identical cha
pairs
+ If the resulting string is empty, print "EMPTY"
Constraints:
* 1 < Length of S < 100000
Sample Test Cases

### C++ Solution

```cpp
ee Bal #include <iostream> 3
m. During a 2 #include <string> |
sonfuse 3 using namespace std; \*
are (he 4 y int main(){
string s,a="";
cin#>>$s;
S from the 7 int k=0;
¥ for(int i=0;i<s.length();i++){ |
5 if (k>0&&a[k-1]==s[i]){ |
be 10 k--; |
final 11 » yelse{ |
a[k]=s[il;
k++; |
}
» English 15UNNS Jif (k==0){ |
cout <<"EMPTY"; |
% yelse{ |
TENN for(int i=0;i<k;i++){ |
acter 19 cout <<a[i];
}
}
} |
7a}
24
25
26
27
28
&3 Terminal 6 Test cases
= >
```

## 10. Rotate a String Left by N Positions

### Problem Statement

35.1.4. Rotate a String by N Positions AL ERB
eX. processing system needs to rotate strings by a specified number of pos
Given a string S and an integer n, write a C++ program to perform a left rotatic
S by n positions.
In a left rotation, the first n characters are moved to the end of the string. If n is
Greater than the length of the string, the rotation should be performed using
n % length(S) positions.
Input Format:
+ The first line contains a string S. it
* The second line contains an integer n, representing the number of posit
rotate the string
Output Format:
+ Print the string obtained after performing a left rotation of S by n positio
Constraints:
+ 1 <Length of S < 10°
*0<n<10°
Note: A rotation by 0 positions leaves the string unchanged.
Sample Test Cases

### C++ Solution

```cpp

ee 86>)|6C stringRot... . re
Radel ° =
ee al #include <iostream> A
tonsa | - ; o
a 2 #include <string> fa)
yn of A
a 3 using namespace std; »
,, int main(){
string s;
; 6 int n;
cin >> s;
cin >>n;
@) int len=s.length();
n=nzlen;
tal string result ="";
ions to 12 for(int i=n ;i<len;i++){
result = result +s[i];
14. }for(int i=0;i<n;it+){
a5 result =result+s[i];
Ns. 16 }cout << result;
}
18
AiG;
20
22:
22
4
Terminal 6 Test cases
```

## 11. Check Whether a String Is a Super ASCII String

### Problem Statement

35.14. Check Whether a String is a Super ASCII String AL GF I
Byteland country, a string S is called a Super ASCII string if the count o
character present in the string is equal to its corresponding value in the range
b=2,...,Z2=26
For example, bba is a Super ASCII string because b occurs 2 times and a occ
time
Write a C++ program to determine whether each given Sly is a Super ASCI
Input Format:
+ The first line contains an integer T’, representing the number of test cas
+ Each of the next T lines contains a string S consisting only of lowercas
English letters
|
Output Format:
For each test case, print:
- Yes if the string is a Super ASCII string.
« No otherwise
Print each result on a separate line.
Constraints:
-1<T< 100
-1< LengthofS < 400
Sample Test Cases

### C++ Solution

```cpp

C superAsc... © (© Submit) 5
ii #include <iostream> 3
BONER ai 2 #include <string> ld
a=1, 3 using namespace std; | 9
y int main(){ |
int t; |
urs 1 6 Cin*>>*t; |
Tiety while(t--){
string s ;
| string. 9 cin >> s;
int freq[26]={0};
Git $) for(int i=0;i<s.length();i++){
eS. 12 freq[s[i]-'a']++;
13 } bool flag =true;
14
v for(int 1=0;1<26;i++){
Mi if (freq[i]!=0&&freq[i] !=i+1){
flag =false ;
break;
}
}if (flag)
cout <<"Yes\n";
else
cout <<"No\n";
}
}
26
¥ 27
28
Terminal € Test cases
et ne es Se
```
