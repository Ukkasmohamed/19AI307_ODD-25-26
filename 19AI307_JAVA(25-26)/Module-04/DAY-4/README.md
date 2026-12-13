# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY

## QUESTION:
You are asked to simulate a simple Shape Drawing Tool using the Factory Design Pattern in Java.

You will implement a Shape interface with concrete classes for different shapes (Circle, Square, Rectangle). Using a ShapeFactory, your program will take shape names from user input and draw them accordingly. If the shape is unknown, print an error message.

Requirements:
Create a Shape interface with a draw() method.

Implement Circle, Square, and Rectangle classes that implement Shape and override the draw() method to print a specific message.

Implement a ShapeFactory class that returns the correct shape instance based on input.

In your main method, continuously read shape names from the user (using Scanner) until they type "exit" (case-insensitive).

For each valid shape name, create the shape and call draw().

For invalid shapes, print: Invalid shape: <name>

For example:

## AIM:
To write a Java program to implement the Factory Design Pattern using a Shape interface and concrete classes Circle, Square and Rectangle to create and draw different shapes based on user input.

## ALGORITHM :
1. Start the program and create a Shape interface with a draw() method.
2. Implement Circle, Square and Rectangle classes that override the draw() method.
3. Create a ShapeFactory class to return the appropriate shape object based on the input.
4. Read shape names continuously using Scanner until the user enters "exit". Draw valid shapes and display an error message for invalid shapes.
5. Stop the program when the user enters "exit".

## PROGRAM:
 ```
/*
Program to implement a Abstract Factory Pattern using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

interface Shape{
    void draw();
}

class Circle implements Shape{
    public void draw(){
        System.out.println("Drawing Circle");
    }
}

class Square implements Shape{
    public void draw(){
        System.out.println("Drawing Square");
    }
}

class Rectangle implements Shape{
    public void draw(){
        System.out.println("Drawing Rectangle");
    }
}

class ShapeFactory{
    
    Shape getShape(String name){
        if (name.equals("circle"))
            return new Circle();
        else if (name.equals("square"))
            return new Square();
        else if (name.equals("rectangle"))
            return new Rectangle();
            
        return null;
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        ShapeFactory factory = new ShapeFactory();
        
        while(true){
            String name = sc.nextLine().toLowerCase();
            
            if(name.equals("exit")){
                break;
            }
            
            Shape s = factory.getShape(name);
            
            if (s == null){
                System.out.println("Invalid shape: " + name);
            }
            else {
                s.draw();
            }
        }
    }
}
```
 
## OUTPUT:


<img width="555" height="382" alt="image" src="https://github.com/user-attachments/assets/ed5f7bf0-6316-4d47-8503-c28b064bb7ec" />


## RESULT:
Thus, the Java program to implement the Factory Design Pattern using the Shape interface and ShapeFactory class was executed successfully.
