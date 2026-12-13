# Ex.No:3(C) ABSTRACTION

## QUESTION:
Create an abstract class Employee with method calculatePay(). Extend it to HourlyEmployee and SalariedEmployee.

Input Format:

- The first line contains an integer:
    1 → for HourlyEmployee  
    2 → for SalariedEmployee

- If input is 1 (HourlyEmployee):
    The second line contains two values:
    - hours worked (integer)
    - rate per hour (double)

- If input is 2 (SalariedEmployee):
    The second line contains one value:
    - monthly salary (double)

Output Format:

- A single line containing the calculated pay formatted to two decimal places.

 

## AIM:
To write a Java program to demonstrate abstraction by creating an abstract Employee class with a calculatePay() method and implementing it in HourlyEmployee and SalariedEmployee subclasses.

## ALGORITHM :
1. Start the program.
2. Create an abstract class Employee with an abstract method calculatePay().
3. Create HourlyEmployee and SalariedEmployee subclasses and override the calculatePay() method.
4. Read the employee type and the required input values, then calculate the pay.
5. Display the calculated pay formatted to two decimal places and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Abstraction using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

abstract class Employee{
    abstract double calculate();
}

class hour extends Employee{
    int hours;
    double rate;
    
    hour(int hours, double rate){
        this.hours = hours;
        this.rate = rate;
    }
    
    @Override
    double calculate(){
        return hours * rate;
    }
}

class salary extends Employee{
    double month;
    
    salary(double month){
        this.month = month;
    }
    
    @Override
    double calculate(){
        return month;
    }
}

class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        
        int choice = sc.nextInt();
        
        Employee emp;
        
        if(choice == 1){
            int hours = sc.nextInt();
            double rate = sc.nextDouble();
            
            emp = new hour(hours, rate);
        }
        else {
            double salary = sc.nextDouble();
            
            emp = new salary(salary);
        }
        
        System.out.printf("%.2f", emp.calculate());
    }
}

```
 
## OUTPUT:

<img width="338" height="230" alt="image" src="https://github.com/user-attachments/assets/ad01869e-4868-494d-a878-69f3d2bff97d" />


## RESULT:
Thus, the Java program to demonstrate abstraction and calculate the pay of hourly and salaried employees was executed successfully.
