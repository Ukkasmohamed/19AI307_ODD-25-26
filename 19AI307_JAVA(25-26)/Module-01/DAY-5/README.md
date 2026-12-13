# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
Write a Java program to reverse a given string.

## AIM:
To write a Java program to reverse a given string.

## ALGORITHM :
1. Start the program.
2. Get a string as input from the user.
3. Initialize an empty string to store the reversed string.
4. Use a for loop to traverse the original string in reverse order and append each character.
5. Display the reversed string and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Strings and Math Function using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        String a = sc.nextLine();
        
        String rev = new StringBuilder(a).reverse().toString();
        
        System.out.printf("Reversed string: %s", rev);
    }
}
```


## OUTPUT:

<img width="655" height="236" alt="image" src="https://github.com/user-attachments/assets/490d8bb0-bddb-4e22-94e1-fdb0a5f878f0" />


## RESULT:
Thus, the Java program to reverse a given string was executed successfully.
