# Ex.No:5(A) INPUTSTREAMREADER 

## QUESTION:
Write a program to demonstrate chaining of streams (BufferedReader on top of InputStreamReader on top of System.in)

## AIM:
To write a Java program to demonstrate stream chaining using BufferedReader on top of InputStreamReader on top of System.in to read user input.

## ALGORITHM :
1. Start the program.
2. Create an InputStreamReader object using System.in.
3. Create a BufferedReader object using the InputStreamReader object.
4. Read input from the user using the readLine() method and display the entered text.
5. Close the reader and stop the program.

## PROGRAM:
 ```
/*
Program to implement a InputStreamReader using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class ChainingStreamsExample {
    public static void main(String[] args) throws IOException{
        // Chaining: System.in -> InputStreamReader -> BufferedReader
        BufferedReader r = new BufferedReader(new InputStreamReader(System.in));
        
        String name = r.readLine();
        int age = Integer.parseInt(r.readLine());
        
        System.out.println("--- User Details ---");
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
       //Write your code here
    }
}

```
 
## OUTPUT:


<img width="512" height="393" alt="image" src="https://github.com/user-attachments/assets/7f9f2c1f-bdd0-4c24-89b4-ae35399516cd" />


## RESULT:
Thus, the Java program to demonstrate stream chaining using BufferedReader, InputStreamReader and System.in was executed successfully.
