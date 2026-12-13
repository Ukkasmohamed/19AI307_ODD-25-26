# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
Write a program that reads two integers and divides the first by the second. Handle the case when division by zero occurs.

## AIM:
To write a Java program to divide two integers and handle the ArithmeticException when division by zero occurs using exception handling.

## ALGORITHM :
1. Start the program.
2. Get two integers as input from the user.
3. Use a try block to divide the first integer by the second integer.
4. Use a catch block to handle the ArithmeticException when the divisor is zero.
5. Display the quotient or exception message and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Exception Handling using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int a = sc.nextInt();
        int b = sc.nextInt();
        
        try{
            System.out.println("Result: " + a/b);
        }
        catch(Exception e){
            System.out.println("Error: Division by zero");
        }
    }
}
```
 

## OUTPUT:


<img width="593" height="258" alt="image" src="https://github.com/user-attachments/assets/04a70044-e6df-4f2e-b944-9820d669b82c" />


## RESULT:
Thus, the Java program to divide two integers and handle division by zero using exception handling was executed successfully.
