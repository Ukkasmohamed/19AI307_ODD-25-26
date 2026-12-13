# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a java program for determine the priority and name of the current thread.

Note : Read the threadname from the User

## AIM:
To write a Java program to determine and display the name and priority of the current thread by reading the thread name from the user.

## ALGORITHM :
1. Start the program.
2. Get the thread name as input from the user.
3. Create a thread and set its name using the setName() method.
4. Retrieve the current thread name and priority using getName() and getPriority() methods.
5. Display the thread name and priority, then stop the program.

## PROGRAM:
 ```
/*
Program to implement a Thread Priority Concept using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String name = sc.nextLine();

        Thread t = new Thread();
        t.setName(name);

        System.out.println("Priority of Thread: " + t.getPriority());
        System.out.println("Name of Thread: " + t.getName());
        System.out.println(t);

        sc.close();
    }
}
```
 
## OUTPUT:


<img width="623" height="175" alt="image" src="https://github.com/user-attachments/assets/333bb9be-f13d-4609-9551-c65ec675e79f" />


## RESULT:
Thus, the Java program to determine the name and priority of the current thread was executed successfully.
