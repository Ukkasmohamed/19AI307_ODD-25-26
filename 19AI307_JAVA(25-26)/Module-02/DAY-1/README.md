# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class Car with attributes brand, model, year. Create 2 objects and print their details.

## AIM:
To write a Java program to create a Car class with attributes brand, model and year, create two objects and display their details.

## ALGORITHM :
1. Start the program.
2. Create a class named Car with attributes brand, model and year.
3. Create two objects of the Car class.
4. Assign values to the attributes of both objects.
5. Display the details of both cars and stop the program.


## PROGRAM:
 ```
/*
Program to implement a Class and Objects using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

class Car {
    String brand;
    String model;
    int year;
}

public class prog {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.brand = "Toyota";
        car1.model = "Innova";
        car1.year = 2022;

        Car car2 = new Car();
        car2.brand = "Hyundai";
        car2.model = "i20";
        car2.year = 2021;

        System.out.println("Car 1: " + car1.brand + " " + car1.model + " " + car1.year);
        System.out.println("Car 2: " + car2.brand + " " + car2.model + " " + car2.year);
    }
}
```


## OUTPUT:

<img width="585" height="178" alt="image" src="https://github.com/user-attachments/assets/e0613305-96c1-4e44-835c-49e568a8ec77" />


## RESULT:
Thus, the Java program to create a Car class, create two objects and display their details was executed successfully.
