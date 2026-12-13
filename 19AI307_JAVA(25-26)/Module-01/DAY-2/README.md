# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
In a magical building, an elevator behaves oddly:

If the floor number is divisible by 3 and 5, it says "Skipped".

If the floor number is divisible by 3 only, it says "Beware!".

If the floor number is divisible by 5 only, it says "Blessings!".

Otherwise, it announces the floor number - print - "Floor {number}" .

Write a Java program to simulate this elevator logic for a given floor number.

## AIM:
To write a Java program to simulate an elevator using conditional statements based on the divisibility of a given floor number by 3 and 5.

## ALGORITHM :
1. Start the program.
2. Get the floor number as input from the user.
3. Check whether the floor number is divisible by both 3 and 5; if true, print "Skipped".
4. Otherwise, check divisibility by 3 or 5 and print "Beware!" or "Blessings!" respectively.
5. If none of the conditions match, print "Floor {number}" and stop the program.

## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int a = sc.nextInt();
        
        if(a %3 == 0 && a %5 == 0)
        System.out.println("Skipped");
        else if(a % 3 == 0)
        System.out.println("Beware!");
        else if(a % 5 == 0)
        System.out.println("Blessings!");
        else
        System.out.println("Floor " + a);
    }
}
```

## OUTPUT:

<img width="457" height="281" alt="image" src="https://github.com/user-attachments/assets/efe14f54-e5b5-49a5-b02f-d29584a82acd" />


## RESULT:
Thus, the Java program to simulate the elevator logic based on the divisibility of the floor number was executed successfully.
