# Ex.No:3(b) POLYMORPHISM

## QUESTION:
Write a Java program that calculates the area of different shapes using method overloading. Create a class AreaCalculator with:

area(int side) for square

area(int length, int breadth) for rectangle

area(double radius) for circle

For exampl

## AIM:
To write a Java program to calculate the area of a square, rectangle and circle using method overloading.

## ALGORITHM :
1. Start the program.
2. Create a class named AreaCalculator.
3. Define three overloaded area() methods: one for square, one for rectangle and one for circle.
4. Calculate the area using the respective formulas and display the results.
5. Call all three methods using an object and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Polymorphism using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

class area{
    void area(int side){
        System.out.println("Area of square: " + (side * side));
    }
    void area(int len, int wid){
        System.out.println("Area of rectangle: " + (len * wid));
    }
    void area(double r){
        System.out.println("Area of circle: " + (Math.PI * r * r));
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        area c = new area();
        
        int side = sc.nextInt();
        int len = sc.nextInt();
        int wid = sc.nextInt();
        double r = sc.nextDouble();
        
        c.area(side);
        c.area(len, wid);
        c.area(r);
    }
}
```
 
## OUTPUT:

<img width="777" height="352" alt="image" src="https://github.com/user-attachments/assets/55d559a8-dc8b-4d80-8cca-663db1995a15" />


## RESULT:
Thus, the Java program to calculate the area of a square, rectangle and circle using method overloading was executed successfully.
