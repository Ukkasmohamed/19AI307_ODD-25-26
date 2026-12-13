# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:
In mathematics, the factorial of a non-negative integer n, denoted as n!, is the product of all positive integers less than or equal to n. For example:

5! = 5 × 4 × 3 × 2 × 1 = 120

3! = 3 × 2 × 1 = 6

0! is defined as 1.

Write a Java program that prompts the user to enter a non-negative integer and then calculates and displays the factorial of the given number.

Use a for loop to perform the calculation.

Make sure to handle the case when the user enters 0.

Display the result in a clear and user-friendly way.

## AIM:
To write a Java program to calculate the factorial of a given non-negative integer using a for loop.

## ALGORITHM :
1. Start the program.
2. Get a non-negative integer as input from the user.
3. Initialize the factorial variable to 1.
4. Use a for loop to multiply all integers from 1 to the given number.
5. Display the calculated factorial and stop the program.
6. 
## PROGRAM:
 ```
/*
Program to implement a Looping Statement using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int a = sc.nextInt();
        int fact = 1;
        
        for(int i = 1; i <= a; i++){
            fact *= i;
        }
        System.out.printf("Factorial of %d is: %d", a, fact);
    }
}
```


## OUTPUT:

<img width="712" height="247" alt="image" src="https://github.com/user-attachments/assets/98241b8b-75f5-4b23-bad5-b3650ed076c7" />


## RESULT:
Thus, the Java program to calculate the factorial of a given non-negative integer using a for loop was executed successfully.
