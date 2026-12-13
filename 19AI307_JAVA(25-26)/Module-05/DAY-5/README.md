# Ex.No:5(E) MULTITHREADING -SYNCHRONIZATION

## QUESTION:
Create a program that reads a thread name and a priority (1–10), sets that priority to a new thread, prints both values.

 Input:

Two lines: <threadName>, <priority>

 Output:

Thread <threadName> priority set to <priority>

## AIM:
To write a Java program to create a new thread, read its name and priority from the user, set the thread priority and display both values.

## ALGORITHM :
1. Start the program.
2. Read the thread name and priority from the user.
3. Create a new Thread object.
4. Set the thread name using setName() and priority using setPriority().
5. Display the thread name and priority in the required format and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Synchronization concept using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String name = sc.nextLine();
        int priority = sc.nextInt();

        Thread t = new Thread();

        t.setName(name);
        t.setPriority(priority);

        System.out.println("Thread " + t.getName() + " priority is " + t.getPriority());

        sc.close();
    }
}
```
 
## OUTPUT:


<img width="640" height="252" alt="image" src="https://github.com/user-attachments/assets/57fdcbcd-2f41-43c1-a58d-1423ef00da69" />


## RESULT:
Thus, the Java program to create a thread and set its name and priority based on user input was executed successfully.
