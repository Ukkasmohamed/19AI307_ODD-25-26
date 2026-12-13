# Ex.No:2(D) VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:
Write a program to access a static variable using both class name and object.

## AIM:
To write a Java program to access a static variable using both the class name and an object.

## ALGORITHM :
1. Start the program.
2. Create a class and declare a static variable.
3. Access the static variable using the class name.
4. Create an object and access the same static variable using the object.
5. Display both values and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Variable scope and Constructor using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    static int count;
    
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        count = sc.nextInt();
        
        Main s = new Main();
        System.out.println("Accessing using class name: " + Main.count);
        System.out.println("Accessing using object: " + s.count);
    }
}

```


## OUTPUT:


<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/dd4b5a9c-33a0-46fc-8538-2933988d5799" />


## RESULT:
Thus, the Java program to access a static variable using both the class name and an object was executed successfully.
