# Ex.No:3(F) WRAPPER CLASS

## QUESTION:
Write a Java program to check if a number is an Armstrong number using Math.pow() and the Integer wrapper class. Take input from the user.

## AIM:
To write a Java program to check whether a given number is an Armstrong number using Math.pow() and the Integer wrapper class.

## ALGORITHM :
1. Start the program.
2. Get a number as input from the user using the Integer wrapper class.
3. Count the number of digits and initialize the sum to 0.
4. Extract each digit, calculate its power using Math.pow() and add it to the sum.
5. Compare the sum with the original number and display whether it is an Armstrong number, then stop the program.

## PROGRAM:
 ```
/*
Program to implement a Wrapper Class using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int num = sc.nextInt();
        int original = num;
        int digits = Integer.toString(num).length();
        int sum = 0;
        
        while(num > 0){
            int digit = num % 10;
            sum += (int) Math.pow(digit, digits);
            num = num / 10;
        }
        
        if (sum == original)
        System.out.println(original + " is an Armstrong number.");
        else
        System.out.println(original + " is not an Armstrong number.");
    }
}
```
 
## OUTPUT:


<img width="662" height="206" alt="image" src="https://github.com/user-attachments/assets/a749ef7f-8379-423d-b54b-8a0ad39eba73" />


## RESULT:
Thus, the Java program to check whether a given number is an Armstrong number using Math.pow() and the Integer wrapper class was executed successfully.
