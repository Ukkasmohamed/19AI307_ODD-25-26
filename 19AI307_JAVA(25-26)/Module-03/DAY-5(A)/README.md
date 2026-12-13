# Ex.No:3(E) INNER CLASS

## QUESTION:
Write a Java program to create an inner class and access it from the outer class.

## AIM:
To write a Java program to create an inner class and access its members from the outer class.

## ALGORITHM :
1. Start the program.
2. Create an outer class.
3. Define an inner class inside the outer class with a method.
4. Create an object of the inner class using the outer class object and call its method.
5. Display the output and stop the program.
   
## PROGRAM:
 ```
/*
Program to implement a InnerClass using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    class Inner{
        void message(String name){
            System.out.println("Hello, " + name + "! This message is from the Inner Class.");
        }
    }
    
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        String name = sc.nextLine();
        
        Main outer = new Main();
        Inner inner = outer.new Inner();
        
        inner.message(name);
    }
}
```
 
## OUTPUT:


<img width="960" height="210" alt="image" src="https://github.com/user-attachments/assets/685ca097-d692-448f-864a-13cc328fc281" />


## RESULT:
Thus, the Java program to create an inner class and access it from the outer class was executed successfully.
