---
layout: post
title: "Paper 2 Prac:comp3"
subtitle: "Introduction to C in Computation 2"
feature-img: "assets/img/bscphys/sem1.jpg"
img: "assets/img/bscphys/sem1.jpg"
date: April, 08 2026
tags: [phy, utkal, comp]
group: "semester1"
render_with_liquid: false
---

# Introductory Program
Let's go through some basic programs to grasp the program syntax and implementation aquintance.

## String manipulation


```python
%%writefile readwritechar.c
/* Use of getcher, putchar, gets, puts to read and write a sentence.
 * = gets has security problems, use fgets() instead.*/
# include <stdio.h>
# include <ctype.h>
void main ()
{
        char c, line [20];
        printf ("Enter a line of text:");
        fgets (line, sizeof(line),stdin);
        puts (line);
        printf ("Enter a character: ");
        c=getchar ();
        putchar (c);
}
```

    Writing readwritechar.c

```python
!gcc readwritechar.c
!./a.out
```

    Enter a line of text:test
    test
    
    Enter a character: a
    a


```python
%%writefile ascii.c
/* To generate ASCII values of all the keys of the keyboard */
# define COL 5
# include<stdio.h>
void main ()
{
  int i, j, k, m, n, o;
  printf("In ASCII values:\n");
  printf(" 32 to 47: Special characters\n");
  printf(" 48 to 57: 0 to 9, \t58 to 64: Special Characters\n");
  printf(" 65 to 90: A to Z,\t 91 to 96: Special Characters \n");
  printf("97 to 122: a to z,\t 123 to 127: Special characters. \n");
  printf (" ***********\n");
  for (i=32; i<= 127; i+=COL)
  {
    for (j=0; j<=COL; j++) printf(" %c = %d\t", i+j,i+j);
    printf("\n");
  }
}
```

    Overwriting ascii.c



```python
!gcc ascii.c
!./a.out
```

    In ASCII values:
     32 to 47: Special characters
     48 to 57: 0 to 9, 	58 to 64: Special Characters
     65 to 90: A to Z,	 91 to 96: Special Characters 
    97 to 122: a to z,	 123 to 127: Special characters. 
     ***********
       = 32	 ! = 33	 " = 34	 # = 35	 $ = 36	 % = 37	
     % = 37	 & = 38	 ' = 39	 ( = 40	 ) = 41	 * = 42	
     * = 42	 + = 43	 , = 44	 - = 45	 . = 46	 / = 47	
     / = 47	 0 = 48	 1 = 49	 2 = 50	 3 = 51	 4 = 52	
     4 = 52	 5 = 53	 6 = 54	 7 = 55	 8 = 56	 9 = 57	
     9 = 57	 : = 58	 ; = 59	 < = 60	 = = 61	 > = 62	
     > = 62	 ? = 63	 @ = 64	 A = 65	 B = 66	 C = 67	
     C = 67	 D = 68	 E = 69	 F = 70	 G = 71	 H = 72	
     H = 72	 I = 73	 J = 74	 K = 75	 L = 76	 M = 77	
     M = 77	 N = 78	 O = 79	 P = 80	 Q = 81	 R = 82	
     R = 82	 S = 83	 T = 84	 U = 85	 V = 86	 W = 87	
     W = 87	 X = 88	 Y = 89	 Z = 90	 [ = 91	 \ = 92	
     \ = 92	 ] = 93	 ^ = 94	 _ = 95	 ` = 96	 a = 97	
     a = 97	 b = 98	 c = 99	 d = 100	 e = 101	 f = 102	
     f = 102	 g = 103	 h = 104	 i = 105	 j = 106	 k = 107	
     k = 107	 l = 108	 m = 109	 n = 110	 o = 111	 p = 112	
     p = 112	 q = 113	 r = 114	 s = 115	 t = 116	 u = 117	
     u = 117	 v = 118	 w = 119	 x = 120	 y = 121	 z = 122	
     z = 122	 { = 123	 | = 124	 } = 125	 ~ = 126	  = 127	
      = 127	 � = 128	 � = 129	 � = 130	 � = 131	 � = 132	



```python
%%writefile interchangeLetterCase.c
/* Convert lower case letters to upper case and
* vice-versa for a given sentence. */
# include <stdio.h>
# include <ctype.h>
void main ()
{
  int count, tag;
  char c, text [80];
  printf ("Enter the text:");
  for (count=0; (text [count]=getchar()) !='\n'; ++count);
  // Note the use of getchar in for loop itself, for ends by semicolon.

  tag=count;
  for (count=0; count<tag; ++count) {
      c=islower (text [count]) ? toupper (text [count]): tolower (text [count]);
      putchar (c);
  }
}
```

    Writing interchangeLetterCase.c



```python
!gcc interchangeLetterCase.c
!./a.out
```

    Enter the text:This is a text!
    tHIS IS A TEXT!


```python
%%writefile reverseString.c
/* To read a sentence and reverse it. */
# include <stdio.h>
# include <ctype.h>
void main ()
{
    int count, tag;
    char c, text [80];
    printf ("Enter the text:");
    for (count=0; (text [count]=getchar ()) !='\n'; count++);
    tag=count;
    for (count=tag; count>=0; count--) printf ("%c", text [count]);
    printf("\nThats it!!\n");
}
```

    Writing reverseString.c



```python
!gcc reverseString.c
!./a.out
```

    Enter the text:This is a good text.
    
    .txet doog a si sihT
    Thats it!!



```python
%%writefile memoryOfDatatype.c
/* Print the number of bits allocated to various data
 * types like: int, float, long float etc. */
# include <stdio.h>
void main ()
{
        printf("\nData Type \tNumber of Bits");
        printf("\n          \tallocated by the Computer.");
        printf("\n--------- \t----------------");
        printf("\n");
        printf("\nint         \t%ld", 8* sizeof (int));
        printf("\nshort int   \t%ld", 8* sizeof(short int));
        printf("\nlong int    \t%ld", 8* sizeof(long int));
        printf("\nfloat       \t%ld", 8* sizeof(float));
        printf("\ndouble      \t%ld", 8* sizeof(double));
        printf("\nlong double \t%ld", 8* sizeof(long double));
        printf("\n");
}
```

    Overwriting memoryOfDatatype.c



```python
!gcc memoryOfDatatype.c
!./a.out
```

    
    Data Type 	Number of Bits
              	allocated by the Computer.
    --------- 	----------------
    
    int         	32
    short int   	16
    long int    	64
    float       	32
    double      	64
    long double 	128



```python
%%writefile pattern1.c
/* 4. Print the following series
1
2 1
3 2 1 */
# include<stdio.h>
void main ()
{
  int i, j;
  for (i=1; i<=5; i++)
  {
    printf ("\n\n");
    for (j=i; j>=1; j--) printf(" %d", j);
  }
}
```

    Overwriting pattern1.c



```python
!gcc pattern1.c
!./a.out
```

    
    
     1
    
     2 1
    
     3 2 1
    
     4 3 2 1
    
     5 4 3 2 1


```python
%%writefile pattern2.c
/* Print the series given below.
8 7 6 5 4 3 2 1
7 6 5 4 3 2 1
..
2 1
1 */
# include <stdio.h>
void main ()
{
  int i, j;
  for (i=8; i>=1; i--)
  {
    printf ("\n\n");
    for (j=i; j>=1; j--) printf(" %d",j);
  }
}
```

    Overwriting pattern2.c



```python
!gcc pattern2.c
!./a.out
```

    
    
     8 7 6 5 4 3 2 1
    
     7 6 5 4 3 2 1
    
     6 5 4 3 2 1
    
     5 4 3 2 1
    
     4 3 2 1
    
     3 2 1
    
     2 1
    
     1


```python
%%writefile pattern3.c
/* Display the numbers 1 to 9 in a pyramid shape.*/
# include <stdio.h>
void main ()
{
        for (int i=1; i <=9; i++)
        {
                printf ("\n");
                for (int j=i; j<=9; j++) printf(" ");
                for (int k=1; k <=i; k ++)
                {
                        printf("%d", i);
                        printf(" ");
                }
        }
        printf("\n");
}
```

    Writing pattern3.c



```python
!gcc pattern3.c
!./a.out
```

    
             1 
            2 2 
           3 3 3 
          4 4 4 4 
         5 5 5 5 5 
        6 6 6 6 6 6 
       7 7 7 7 7 7 7 
      8 8 8 8 8 8 8 8 
     9 9 9 9 9 9 9 9 9 


## Short math formulae
Implementation of small formulas like finding of area or volume or converting temperature in different scales etc. are very straight forward to program. It's more like a calculator use. In small automated repetitive tasks like converting decimal to binary etc. we may start to appreciate the power of programming. However, it must be noted that finding area using formula in a C program will not be a test considering the scope of the  present syllabus. This may be done advanced sampling techniques under the umbrella of a type of simulation called the Monte Carlo simulations.


```python
%%writefile dec2binoct.c
/* To convert Decimal number into it's Binary/Octal equivalent */
#include <stdio.h>
#include <math.h>
void main()
{
  long int num=0, i=0, n, digit, radix;
  printf("\nEnter the decimal number:");
  scanf("%ld",&n);
  printf("\nEnter the radix(2=binary, 8=octal):");
  scanf("%ld",&radix);
  while (n!=0) {
    digit=n%radix;
    num += digit*pow(10, i);
    n=n/radix;
    i++;
  }
  printf ("= (%ld)_%ld",num, radix);
}
```

    Writing dec2binoct.c



```python
!gcc dec2binoct.c -lm
!./a.out
```

    
    Enter the decimal number:1253
    
    Enter the radix(2=binary, 8=octal):2
    = (10011100101)_2


```python
%%writefile fibbo.c
/* To generate the fibonacci series upto a number*/
#include<stdio.h>
void main ()
{
  int n, f0=0, f1=1, fn,i ;
  printf("\nEnter how many numbers are needed: ");
  scanf("%d",&n);
  printf("\n The fibonacci series is:");
  printf("\t%d\t%d\t",f0,f1);
  for (i=1; i<=n-2; i++)
  {
    fn=f0+f1;
    f0=f1;
    f1=fn;
    printf ("%d\t", fn);
  }
}
```

    Writing fibbo.c



```python
!gcc fibbo.c
!./a.out
```

    
    Enter how many numbers are needed: 10
    
     The fibonacci series is:	0	1	1	2	3	5	8	13	21	34	


```python
%%writefile palindrome.c
/* Test a number is palindrome or not using Do-while loop. */
# include <stdio.h>
void main ()
{
        long int m, n, rev;
        printf ("Enter the number:");
        scanf ("%ld", &n);
        m=n;
        rev=0;
        do {
                rev=rev* 10 + m% 10;
                m=m/10;
        } while (m!=0);
        printf (" The reverse number is: %ld", rev);

        if (n == rev) printf ("\nHence, the number is a palindrome.\n");
        else printf ("\nHence, the number is not a palindrome.\n");

}
```

    Writing palindrome.c



```python
!gcc palindrome.c
!./a.out
```

    Enter the number:2543
     The reverse number is: 3452
    Hence, the number is not a palindrome.



```python
%%writefile oddevenprime.c
/* Test whether a number is odd/even, prime/not prime number.
* Odd: A number not divisible by 2,
* Even: A number divisible by 2,
* Prime: A number p>=2 that has no positive divisor except 1 & p.
* Greek Mathematician ERATOSTHENES observed that if an integer n is
*  not divisible by any prime p<=sqrt(n), then n is necessarily a prime.
* Composite: A number that is not prime.
* Eratosthenes sieve method: Used to find all the prime numbers below
*  a number by eleminating all multiples of prime numbers below sqrt(n).
*/
# include <stdio.h>
# include <stdlib.h>
# include <math.h>
void main ()
{
        int n, nsqrt, i;
        printf ("Enter the number: ");
        scanf ("%d",&n);
        /* Tent for Even of odd */
        if (n%2 == 0) printf ("The number %d is Even ",n);
        else printf ("The number %d is odd ",n);
        /* Test for Prime or Not prime */
        nsqrt=sqrt(n);
        for (i=2; i<nsqrt; i++) {
                if (n%i == 0) {
                        printf (" and Not prime\n");
                        break;//exit (0);
                }
        }
        if (i==nsqrt) printf(" and Prime\n");
}
```

    Overwriting oddevenprime.c



```python
!gcc oddevenprime.c -lm
!./a.out
```

    Enter the number: 1000000023
    The number 1000000023 is odd  and Not prime



```python
%%writefile factors.c
/* Find all the factors of a given integer. */
# include <stdio.h>
void main ()
{
        int i, r, n;
        printf ("\nEnter an integer: ");
        scanf ("%d", &n);
        printf ("\nThe factors are:\n");
        for(i=1; i<=n; i++)
        {
                r=n%i;
                if (r == 0) printf ("%d\t", i);
        }
}
```

    Writing factors.c



```python
!gcc factors.c
!./a.out
```

    
    Enter an integer: 34
    
    The factors are:
    1	2	17	34	


```python
%%writefile divisiblenumbers.c
/* Print all the integers between 1 to n divisible by r. */
# include <stdio.h>
void main ()
{
        int n, r;
        printf("\nDivisibility by : ");
        scanf ("%d" ,&r);
        printf("\nFinding numbers between 1 to ? ");
        scanf("%d",&n);
        printf ("\nIntegers between 1 to %d divisible by %d are: \n", n,r);
        for(int i=1; i<=n; i++) if(i%r == 0) printf ("%d\t", i);
}
```

    Writing divisiblenumbers.c



```python
!gcc divisiblenumbers.c
!./a.out
```

    
    Divisibility by : 7
    
    Finding numbers between 1 to ? 50
    
    Integers between 1 to 50 divisible by 7 are: 
    7	14	21	28	35	42	49	


```python
%%writefile sumOfGivenNumbers.c
#include<stdio.h>
// This program is to find the sum of given numbers.
int main()
{
  int sum=0,n,a;
  printf("How many numbers? ");
  scanf("%d",&n);
  printf("\nEnter the %d numbers: ",n);
  for(int i=1;i<=n;i++) {
      scanf("%d",&a);
      sum += a;
   }
   printf("Sum of %d number= %d",n,sum);
   return 0;
}
```

    Overwriting sumOfGivenNumbers.c



```python
!gcc sumOfGivenNumbers.c
!./a.out
```

    How many numbers? 3
    
    Enter the 3 numbers: 1 4 6
    Sum of 3 number= 11


```python
%%writefile average.c
/* Write a program in C which calculates the sum and
 * average of a list of numbers. */
# include <stdio.h>
void main()
{
        int number, i = 0;
        float average, sum, x;
        puts ( "How many numbers want to enter?");
        scanf ("%d", &number);
        sum = 0;
        do
        {
                scanf ("%f", &x);
                sum = sum + x;
                ++i;
        }while (i <= number - 1);
        average = sum/number;
        printf ("sum of the numbers is= %f\n", sum);
        printf ("average of the numbers is = %f\n", average);
}
```

    Overwriting average.c



```python
!gcc average.c -o average
!./average
```

    How many numbers want to enter?
    4
    3 4 6 7
    sum of the numbers is= 20.000000
    average of the numbers is = 5.000000



```python
%%writefile largest.c
#include<stdio.h>
/* This program is to find the largest number from 5 numbers.
* Here we will store the numbers in an array for any possible
* future use of this program.
*/
int main()
{
  float n[10], largest;
  for(int i=0;i<5;i++) {
      printf("enter %dth value ",i);
      scanf("%f",&n[i]);
    }
  for(int i=0;i<5;i++) {
      printf("Element [%d]=%.2f\n",i,n[i]);
   }
  largest=n[0];
  for(int i=1;i<5;i++) if(largest<n[i]) largest=n[i];

  printf("The largest number is %.2f",largest);
  return 0;
}
```

    Overwriting largest.c



```python
!gcc largest.c
!./a.out
```

    enter 0th value 1 2 3 4 5
    enter 1th value enter 2th value enter 3th value enter 4th value Element [0]=1.00
    Element [1]=2.00
    Element [2]=3.00
    Element [3]=4.00
    Element [4]=5.00
    The largest number is 5.00


```python
%%writefile ascending.c
/* Program to read  in numbers and arrange in ascending order
*/
#include<stdio.h>
void main()
{
  int n;
  float a[100],k;
 	printf("How many Numbers: ");
 	scanf("%d",&n);
 	for (int i=0;i<n;i++) {
 	 	printf("Enter %d th number:",i);
 	 	scanf("%f",&a[i]);
	}
	printf("\n Elements of array are:");
	for (int i=0;i<n;i++) printf("%f\t",a[i]);

 	for(int i=0;i<n;i++) {
		  for (int j=i+1;j<n;j++) {
				if(a[i]>a[j]) {
				  k=a[i];
 	        a[i]=a[j];
 	        a[j]=k;
 	      }
 	     }
 	  }
	printf("\nOUTPUT: Numbers in ASCENDING order:");
	for (int i=0;i<n;i++) printf("%.2f\t",a[i]);

 }
```

    Overwriting ascending.c



```python
!gcc ascending.c
!./a.out
```

    How many Numbers: 4
    Enter 0 th number:3  9 4 7
    Enter 1 th number:Enter 2 th number:Enter 3 th number:
     Elements of array are:3.000000	9.000000	4.000000	7.000000	
    OUTPUT: Numbers in ASCENDING order:3.00	4.00	7.00	9.00	


```python
%%writefile descending.c
/* Program to sort numbers in descending order.
 * /*Arrangement in descending order*/
# include <math.h>
# include <stdio.h>
void main ()
{
        int i, j;
        float no [5],t;
        printf ("\nEnter the 5 numbers:");
        for (i=0; i<5; i=i+1) scanf ("%f", & no [i]);
        for (i=0; i<5; i=i+1)
        {
                for (j=0; j<5; j=j+1)
                {
                        if (no[i] > no [j])
                        {
                                t=no[i];
                                no[i] = no[j];
                                no[j]=t;
                        }
                }
        }
        printf ("\n The numbers are:");
        for (i=0; i<5; i=i+1) printf("%f ", no[i]);
        printf("\n");
}
```

    Writing descending.c



```python
!gcc descending.c
!./a.out
```

    
    Enter the 5 numbers:8 3 6 4 5
    
     The numbers are:8.000000 6.000000 5.000000 4.000000 3.000000 



```python
%%writefile numreverse.c
#include <stdio.h>
int main()
{
    int n, revnum = 0, remd;

    printf("Enter a Number: ");
    scanf("%d", &n);

    while(n != 0)
    {
        remd = n%10;
        revnum = revnum*10 + remd;
        n = n/10;
    }
    printf("Revnum = %d", revnum);
    return 0;
}
```

    Writing numreverse.c



```python
!gcc numreverse.c
!./a.out
```

    Enter a Number: 873572
    Revnum = 275378


```python
%%writefile area.c
#include<stdio.h>
#include<float.h>
#include<math.h>

int main()
{
  int choice;
  float area,a,b,c,s, pi=3.141;
  printf("Program to Find Area:\nEnter the choice:");
  printf("\n1.Circle\n2.Square\n3.Triangle\n");
  scanf("%d",&choice);

  switch(choice)
  { case 1:
    printf("Enter the Radius:");
    scanf("%f",&a);
    area=pi*pow(a,2);
      printf("The area of circle is =%f",area);
    break;

  case 2:
    printf("Enter the length of the side:");
    scanf("%f",&a);
    area=a*a;
    printf("the area of the the square is = %f",area);
    break;

  case 3:
   printf("the sides of the triangle:");
   scanf("%f%f%f",&a,&b,&c);
   s=(a+b+c)/2;
   area=sqrt(s*(s-a)*(s-b)*(s-c));
   printf("The area of the triangle is %f",area);
   break;

  default:
    printf("Invalid choice %d",choice);
  }
  return 0;
}
```

    Overwriting area.c



```python
!gcc area.c -lm
!./a.out
```

    Program to Find Area:
    Enter the choice:
    1.Circle
    2.Square
    3.Triangle
    1
    Enter the Radius:2.4
    The area of circle is =18.092161


```python
%%writefile volume.c
# define PI 3.141
#include<stdio.h>
#include<math.h>
int main()
{
	float r,h,vol,area;
	printf("Enter the radius and height :");
	scanf("%f%f",&r,&h);
	area=2*PI*r*h;
	printf("The area of the cylinder is %f",area);
	vol=PI*r*r*h;
	printf("\nThe volume of the cylinder is %f",vol);

  printf("\nEnter the radius of Sphere:");
  scanf("%f",&r);
  vol=4*PI*pow(r,3)/3;
  printf("\nThe volume of the sphere is = %f",vol);
}
```

    Overwriting volume.c



```python
!gcc volume.c -lm
!./a.out
```

    Enter the radius and height :3.4
    5
    The area of the cylinder is 106.794006The volume of the cylinder is 181.549805
    Enter the radius of Sphere:6
    
    The volume of the sphere is = 904.607971


```python
%%writefile roots.c
/* Find the Real Roots of a Quadratic equation. */
# include<stdio.h>
# include<math.h>
# include<stdlib.h>
void main( )
{
    float a, b, c, d, r1, r2;
    printf ("Enter three numbers:");
    scanf ("%f%f%f", &a, &b, &c);
    printf("Solutions of %fx^2 +%fx +%f =0",a,b,c);
    if(a==0) {
        printf ("\n Infinite Roots");
        exit (0) ;
    }
    d=b*b-4*a*c;
    printf("\nD=%f ", d);
    if (d<0) {
        printf ("\n Imaginary Roots");
        exit (0) ;
    }
    else {
        printf ("\nReal Roots are:");
        r1=-b+sqrt (d)/2*a;
        r2=-b-sqrt (d)/2*a;
        printf("\nR1=%f",r1);
        printf("\nR2=%f",r2);
    }
}
```

    Overwriting roots.c



```python
!gcc roots.c -lm
!./a.out
```

    Enter three numbers:2 5 1
    Solutions of 2.000000x^2 +5.000000x +1.000000 =0
    D=17.000000 
    Real Roots are:
    R1=-0.876894
    R2=-9.123106


```python
%%writefile complex.c
#include<stdio.h>
#include<string.h>

struct complex // z=x+iy
{
  float x; //real
  float y; //imag
};
struct complex add(struct complex z1, struct complex z2)
{
  struct complex z3;
  z3.x=z1.x+z2.x;
  z3.y=z1.y+z2.y;
  return z3;
}
struct complex sub(struct complex z1, struct complex z2)
{
  struct complex z3;
  z3.x=z1.x-z2.x;
  z3.y=z1.y-z2.y;
  return z3;
}
struct complex mul(struct complex z1, struct complex z2)
{
  struct complex z3;
  z3.x=z1.x*z2.x-z1.y*z2.y;
  z3.y=z1.x*z2.y+z2.x*z1.y;
  return z3;
}
struct complex con(struct complex z)
{
  struct complex z3;
  z3.x=z.x;
  z3.y=-z.y;
  return z3;
}
void main()
{
  struct complex z1, z2, z3;
  printf("Enter x and y of z1 ");
  scanf("%f %f",&z1.x, &z1.y);

  printf("Enter x and y of z2 ");
  scanf("%f %f",&z2.x, &z2.y);

  z3=add(z1, z2);
  printf("\nz1 + z2 = %.2f + i %.2f",z3.x, z3.y);
  z3=sub(z1, z2);
  printf("\nz1 - z2 = %.2f + i %.2f",z3.x, z3.y);
  z3=mul(z1, z2);
  printf("\nz1 x z2 = %.2f + i %.2f",z3.x, z3.y);
  z3=con(z1);
  printf("\nz1* = %.2f + i %.2f",z3.x, z3.y);
}
```

    Overwriting complex.c



```python
!gcc complex.c
!./a.out
```

    Enter x and y of z1 5 7
    Enter x and y of z2 3 6
    
    z1 + z2 = 8.00 + i 13.00
    z1 - z2 = 2.00 + i 1.00
    z1 x z2 = -27.00 + i 51.00
    z1* = 5.00 + i -7.00
