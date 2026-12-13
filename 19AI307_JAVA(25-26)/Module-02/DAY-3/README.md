# Ex.No:2(C) ACCESS SPECIFIERS

## QUESTION:
Write a Java program to create a class called Smartphone with private instance variables brand, model, and storageCapacity. Provide public getter and setter methods to access and modify these variables. Add a method called increaseStorage() that takes an integer value and increases the storageCapacity by that value.

## AIM:
To write a Java program to create a Smartphone class with private instance variables, public getter and setter methods, and a method to increase the storage capacity.

## ALGORITHM :
1. Start the program.
2. Create a class named Smartphone with private variables brand, model and storageCapacity.
3. Define public getter and setter methods to access and modify the private variables.
4. Create an increaseStorage() method to increase the storageCapacity by the given integer value.
5. Create an object, set and display the smartphone details, increase the storage capacity and display the updated value.

## PROGRAM:
 ```
/*
Program to implement a Access Specifiers using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

class smartphone{
    private String brand;
    private String model;
    private int storage;
    
    public void setBrand(String brand){
        this.brand = brand;
    }
    public void setModel(String model){
        this.model = model;
    }
    public void setStorage(int storage){
        this.storage = storage;
    }
    
    public String getBrand(){
        return brand;
    }
    public String getModel(){
        return model;
    }
    public int getStorage(){
        return storage;
    }
    
    public void add(int value){
        storage = storage + value;
    }

public void display(){
    System.out.println("Brand: " + brand);
    System.out.println("Model: " + model);
    System.out.println("Updated Storage Capacity: " + storage + " GB");
    System.out.println("------------------------------");
}
}

public class Main{
    public static void main(String[] args){
        Scanner  sc = new Scanner(System.in);
        
        smartphone s = new smartphone();
        s.setBrand(sc.nextLine());
        s.setModel(sc.nextLine());
        s.setStorage(sc.nextInt());
        
        int value = sc.nextInt();
        s.add(value);
        
        s.display();
    }
}
```


## OUTPUT:

<img width="905" height="417" alt="image" src="https://github.com/user-attachments/assets/dcd35ae0-96c8-44ea-ac39-f2c33723dea3" />


## RESULT:
Thus, the Java program to demonstrate encapsulation using private instance variables, getter and setter methods, and the increaseStorage() method was executed successfully.
