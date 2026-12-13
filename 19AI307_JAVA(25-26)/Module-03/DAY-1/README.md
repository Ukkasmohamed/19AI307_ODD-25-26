# Ex.No:3(A) INHERITANCE AND AGGREGATION

## QUESTION:
Create a Super class Person with fields name and age. Create a subclass Student that inherits from Person and adds a field marks (integer). Implement a method in Student called calculateGrade() which returns the grade based on the marks:

Marks ≥ 90: Grade A

Marks ≥ 75 and < 90: Grade B

Marks ≥ 50 and < 75: Grade C

Marks < 50: Grade F

## AIM:
To write a Java program to demonstrate inheritance by creating a Person superclass and a Student subclass with a calculateGrade() method based on marks.

## ALGORITHM :
1. Start the program.
2. Create a superclass Person with fields name and age.
3. Create a subclass Student that inherits Person and adds an integer field marks.
4. Implement the calculateGrade() method to return Grade A, B, C or F based on the marks.
5. Create a Student object, assign values, calculate and display the grade, then stop the program.

## PROGRAM:
 ```
/*
Program to implement a Inheritance and Aggregation using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

class person{
    String name;
    int age;
}

class student extends person{
    int marks;
    
    String calc() {
        if (marks >= 90) return "A";
        else if (marks >= 75) return "B";
        else if (marks >= 50) return "C";
        else return "F";
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        student s = new student();
        
        
        s.name = sc.nextLine();
        s.age = sc.nextInt();
        s.marks = sc.nextInt();
        
        System.out.println("Name: " + s.name);
        System.out.println("Age: " + s.age);
        System.out.println("Marks: " + s.marks);
        System.out.println("Grade: " + s.calc());
    }
}
```
 
## OUTPUT:


<img width="470" height="535" alt="image" src="https://github.com/user-attachments/assets/8e73647c-be26-4f50-9d5a-9b9989fb6f71" />


## RESULT:
Thus, the Java program to demonstrate inheritance and calculate the student's grade based on marks was executed successfully.
