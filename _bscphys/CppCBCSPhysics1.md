---
layout: post
title: "Paper 2 Prac:comp6"
subtitle: "Introduction to C++ in Computation 1"
feature-img: "assets/img/bscphys/sem1.jpg"
img: "assets/img/bscphys/sem1.jpg"
date: April, 08 2026
tags: [phy, utkal, comp, c++]
group: "semester1"
---

<a href="https://colab.research.google.com/github/apjena/hello-github/blob/master/CppCBCSPhysics1.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## PROGRAMMING IN C++
C++ is an output oriented language.
### Structure of a C++ Program:
The C++ program has following components:
* Comments: These are used for better undertaking of program. Comments start with symbol //.
* `# include`: This is a directive to the compiler to include the contents of the file enclosed in < > into the source file.
* Function: A function is identified by a function name and a function body. All programs must have a function called main (). main() is int in standard c++. void main() is non-standard. The execution of a program starts with the main function. The keyword void along with the function name signifies that the function does no return any value. Every function must have a pair of braces ({}). Braces delimit a block of program statements.
* cout: This output statement causes the enclosed "text" to be displayed on screen.
* Data Types: Char, int and float are fundamental data type having number of bytes one, four and four.
* Variables: Variables are created using keyword int, char and float.
  * Integer variable: These are used to store whole numbers.
  * Character variable: These are used to store character constrats like A', 'B', 'a', b etc. character constants are enclosed with single quotes.
  * Strings: To store more than one character, a string has to be declared . For example cha c Word [20]: This statement allocated 20 contiguous bytes to hold a shing. The last byte is used to store the string terminator (0), known as NULL character. Memory locations for charactd variable and integer variable is one byte in size.
* Operators:
Arithmetic operators :+-* / and % the last one % is module operator to get the remainder in division.
* Arithmatic Assignment Operators (= ):
ix = ix + 2: is same as ix + = 2: This increment the value of variable ix by 2. The other are -=, * =, /=, % =.
* Relational operator:
This is same as in C language. They are >,<==,!=,>=, <= etc.
* Logical Operator:
C++ provides AND (&&), OR (I), NOT (!) logical operators
* Increment Operator: (++ or --) An increment operator can be used as ++ ix in place of ix = ix +1 or ix += 1.


```python
%%writefile helloworld.cpp
// welcome.cc (name of program)
// this program displays `OK Welcome'
# include <iostream>
int main ()
{
std::cout << "OK Welcome"; // message 'OK Welcome' is displayed.
float f_temp;
std::cout << "enter the temperature in Farenheit ";
std::cin >> f_temp;
float feels= (f_temp-32) * 5/9;
std::cout << "the temperature in Celgius is "<<feels<<std::endl;
// endl to move cursor to the next line.
}
```

    Writing helloworld.cpp



```python
!g++ helloworld.cpp
!./a.out
```

    OK Welcomeenter the temperature in Farenheit 26
    the temperature in Celgius is -3.33333



```python
%%writefile p1primenumber.cpp
// PRIME NUMBER BETWEEN 1 TO N:
#include <iostream>
using namespace std;
// Makes all std names available
// no need to write std:: everytime.

# include <stdio.h>
# include <math.h>
int main ()
{
int n, k, flag=0, c=0;
std::cout << "INPUT:\nEnter the number";
std::cin >> n;
cout << "\n OUTPUT:\nPrime numbers between 1 and "<<n<<" are \n";
for (int i=1; i<=n; i ++)
{
flag=0;
k=sqrt (i);
for (int id=2; id <=k; id ++)
{
if((i%id)== 0)
{
flag=1;
break;
}
}
if (flag==0)
{
std::cout <<"\n"<<i;
c++;
}
}
std::cout << "\n total number of prime numbers between 1 and "<<n<<" are: "<<c;
}
```

    Writing p1primenumber.cpp



```python
!g++ p1primenumber.cpp
!./a.out
```

    INPUT:
    Enter the number100
    
     OUTPUT:
    Prime numbers between 1 and 100 are 
    
    1
    2
    3
    5
    7
    11
    13
    17
    19
    23
    29
    31
    37
    41
    43
    47
    53
    59
    61
    67
    71
    73
    79
    83
    89
    97
     total number of prime numbers between 1 and 100 are: 26


```python
%%writefile p2fibbo.cpp
// FIBONACCF BETWEEN 1 TO N NUMBERS:
# include <iostream>
using namespace std; // Makes all std names available

int main ()
{
int n, a [20] ;
cout << "INPUT:\n";
cout << "Enter the number of terms to be printed ";
cin >> n;
a [0]=0;
a[1]=1;
cout<<"\nOUTPUT:\n"<<a[1]<<" ";
for (int i=2; i <=n; i ++)
{
a[i]=a[i - 1] +a[i -2];
cout << a[i] <<" ";
}
}
```

    Writing p2fibbo.cpp



```python
!g++ p2fibbo.cpp
!./a.out
```

    INPUT:
    Enter the number of terms to be printed 12
    
    OUTPUT:
    1 1 2 3 5 8 13 21 34 55 89 144 


```python
%%writefile p3floyd.cpp
// FIOYD's TRIANGLE
# include <iostream>
int main ()
{
int x, y, z=1;
std::cout <<"OUTPUT\n";
for (x=1; x <=5; x ++)
{
  for (y=1; y <=x; ++y)
  {
     std::cout << z++<<" ";
     if (z<=10) std::cout<<"  ";
     else std::cout<<" ";
   }
std::cout<<std::endl;
}
}
```

    Writing p3floyd.cpp



```python
!g++ p3floyd.cpp
!./a.out
```

    OUTPUT
    1   
    2   3   
    4   5   6   
    7   8   9   10  
    11  12  13  14  15  


An Armstrong number is a number that is equal to the sum of its own digits, each raised to the power of the total number of digits. All single digit numbers are Armstrong numbers. For two digit numbers, for an Armstrong number $ab=a^2+b^2$. There is no such number! For 3 digits, $abc=a^3+b^3+c^3$. For example, 153 is an Armstrong number because it has three digits, and $ 1^{3}+5^{3}+3^{3}=1+125+27=153$.


```python
%%writefile p4armstrong.cpp
//ARMSTRONG NUMBERS BETWEEN 1 TO N
# include <iostream>
# include <math.h>
int main ()
{
int n, n1, digit;
std::cout <<"INPUT\nEnter the number n ";
std::cin >> n;
std::cout <<"OUTPUT \n";
for (int i=1; i <=n; i ++)
{
  int y=i;
  int sum=0;
  digit =0;
  do
  {
    digit++;
    y=y/10;
   }while (y>0);
  y=i;
  do
  {
    n1=y% 10;
    sum=sum + pow(n1, digit);
    y=y/10;
   }while (y>0);
  if (i== sum) std::cout<< i<<" is a armstrong number.\n";
}
}
```

    Writing p4armstrong.cpp



```python
!g++ p4armstrong.cpp -lm
!./a.out
```

    INPUT
    Enter the number n 1000
    OUTPUT 
    1 is a armstrong number.
    2 is a armstrong number.
    3 is a armstrong number.
    4 is a armstrong number.
    5 is a armstrong number.
    6 is a armstrong number.
    7 is a armstrong number.
    8 is a armstrong number.
    9 is a armstrong number.
    153 is a armstrong number.
    370 is a armstrong number.
    371 is a armstrong number.
    407 is a armstrong number.



```python
%%writefile p5lcmgcd.cpp
// GCD AND LCM OF TWO NUMBERS USING OOP
# include <iostream>
using namespace std;

class gl
{
int m, n;
int gcdlcm () ; // a private function
public:
void getdata ()
{
  int p, q;
  cout<<" Enter both the numbers ";
  cin >> p >> q;
  m=p;
  n=q;
}
void show ()
{
  cout<<"GCD of the given two numbers is "<< gcdlcm ();
  cout<< "\n\n and LCM is "<< (m*n) /gcdlcm ();
}
};

int gl:: gcdlcm ()
{
int p, q;
p=m; q=n;
while (p!=q)
{
// Euclid's algorithm for GCD
if (p>q) p=p-q;
else q=q-p;
}
return p;
}


int main ()
{
  gl obj;
  cout<<"INPUT:\n";
  obj.getdata ();
  cout<<"OUTPUT\n";
  obj.show();
}
```

    Overwriting p5lcmgcd.cpp



```python
!g++ p5lcmgcd.cpp
!./a.out
```

    INPUT:
     Enter both the numbers 12 8
    OUTPUT
    GCD of the given two numbers is 4
    
     and LCM is 24


```python
%%writefile p6average.cpp
// AVERAGE OF N NUMBERS using OOP
# include <iostream>
using namespace std;

class avg {
float number, sum, n;
public:
void gettotal ()
{
cout << "INPUT:\n enter how many numbers \n";
cin >> n;
}
void getdata ();
void sumdata ();
void showavg ();
};

void avg:: getdata ()
{
sum=0;
for (int i=0; i <n; i++)
{
cout << "\n enter the numbers \n";
cin >> number ;
sumdata ();
}
}
void avg:: sumdata ()
{
sum=sum + number;
}
void avg:: showavg ( )
{
cout << "\n OUTPUT:\n The average of all number is \n";
cout << (sum/n);
}

int main ()
{
avg obj;
obj.gettotal ();
obj.getdata();
obj.showavg ();
}
```

    Writing p6average.cpp



```python
!g++ p6average.cpp
!./a.out
```

    INPUT:
     enter how many numbers 
    4
    
     enter the numbers 
    2
    
     enter the numbers 
    5
    
     enter the numbers 
    3
    
     enter the numbers 
    1
    
     OUTPUT:
     The average of all number is 
    2.75


```python
%%writefile p7quadratic.cpp
// FIND THE REAL AND iMAGiNARY ROOT OF A QUADRATIC EOUATION:
# include <iostream>
# include <iomanip>
# include <math.h>
class equation {
private:
float a, b, c;
public:
void get_info (float a, float b, float c);
void display ();
void equal (float a, float b) ;
void imag ();
void real (float a, float b, float dct);
};

void equation:: get_info (float aa, float bb, float cc)
{
a=aa;
b=bb;
c=cc;
};
void equation::display ()
{
std::cout << std::endl;
std::cout << "a=" <<a << "\t";
std::cout << "b=" <<b << "\t";
std::cout << "c=" <<c << "\t";
}
void equation:: equal (float a, float b)
{
float x1;
x1=-b/ (2*a);
std::cout<< "Roots are equal=" << x1 << std::endl;
}
void equation:: imag ()
{
std::cout << "\n Roots are imaginary" ;
}
void equation::real (float a, float b, float dct)
{
float x1, x2, temp;
temp= sqrt(dct);
x1=(-b + temp)/(2*a);
x2=(-b - temp)/(2*a);
std::cout<< "\nRoots are real";
std::cout << " xl=" << x1 << std::endl;
std::cout << " x2=" << x2 << std::endl;
}

int main()
{
equation eqn;
float aa, bb, cc;
std::cout<< "Enter three number is \n";
std::cin>> aa >> bb >> cc;

eqn.get_info (aa, bb, cc);
eqn.display ();

if(aa== 0)
{
float temp;
temp=cc/bb;
std::cout<< "Liner roots= "<<temp<< std::endl;
}
else
{
float dct;
dct=bb*bb-4*aa*cc;
if(dct==0) eqn.equal (aa, bb);
else if (dct<0) eqn.imag ();
else eqn.real (aa, bb, dct);
}
}
```

    Writing p7quadratic.cpp



```python
!g++ p7quadratic.cpp
!./a.out
```

    Enter three number is 
    2 1 4
    
    a=2	b=1	c=4	
     Roots are imaginary


```python
%%writefile p8largest.cpp
// LARGEST AMONG NN NUMBERS USING OPP
# include <iostream>
using namespace std;

class large {
int a [20], n;

public:
void getdata();
int big ();
void showdata ();
};

void large:: getdata ()
{
cout <<"enter the value of n = ";
cin >> n;
cout <<"\nEnter "<<n<<" numbers ";
for (int i=0; i<n; i++) cin >> a [i];
}

int large:: big ()
{
int big=a [0];
for (int i=1; i <n; i++) if (big<a [i]) big=a [i];
return (big);
}

void large:: showdata ()
{
cout <<"the largest number is "<<big ();
}

int main ()
{
large I;
I.getdata();
I.showdata();
}
```

    Writing p8largest.cpp



```python
!g++ p8largest.cpp
!./a.out
```

    enter the value of n = 4
    
    Enter 4 numbers 5  9 2
    1
    the largest number is 9
