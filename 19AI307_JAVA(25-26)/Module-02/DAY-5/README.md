# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:
Create a class Calculator with: One non-static method add(int a, int b) that returns the sum, One static method info() that says "Calculator is ready".

## AIM:
To write a Java program to create a Calculator class with a non-static add() method to calculate the sum of two integers and a static info() method to display a message.

## ALGORITHM :
1. Start the program.
2. Create a class named Calculator.
3. Define a non-static method add(int a, int b) to return the sum of two integers.
4. Define a static method info() to print "Calculator is ready".
5. Call both methods and display the results, then stop the program.

## PROGRAM:
 ```
/*
Program to implement a Access Modifiers using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

class calc{
    public int add(int a, int b){
        return a + b;
    }
    public static void info(){
        System.out.println("Calculator is ready");
    }
}

class prog{
    public static void main(String[] args){
        calc.info();
        
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int b = sc.nextInt();
        
        calc obj = new calc();
        int result = obj.add(a, b);
        
        System.out.println("Sum: " + result);
    }
}
```
 
## OUTPUT:


<img width="575" height="290" alt="image" src="https://github.com/user-attachments/assets/eb47dc7b-cc54-4d85-a36c-789f90c89569" />


## RESULT:
Thus, the Java program to demonstrate static and non-static methods using the Calculator class was executed successfully.
