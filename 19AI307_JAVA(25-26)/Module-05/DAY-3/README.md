# Ex.No:5(C)  FILE HANDLING USING JAVA
## QUESTION:
Write a program to overwrite the content of a file.

## AIM:
To write a Java program to overwrite the existing content of a file using FileWriter.

## ALGORITHM :
1. Start the program.
2. Create a FileWriter object for the specified file.
3. Write new content into the file using the write() method.
4. Close the FileWriter to save the changes.
5. Display a success message and stop the program.
## PROGRAM:
 ```
/*
Program to implement a File Handling using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.io.*;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        try {
            String str = sc.nextLine();

            FileWriter fw = new FileWriter("output.txt");

            fw.write(str);

            fw.close();

            System.out.println("File content overwritten successfully.");

        } catch (IOException e) {
            System.out.println("An error occurred.");
        }

        sc.close();
    }
}
``` 
## OUTPUT:

<img width="907" height="172" alt="image" src="https://github.com/user-attachments/assets/b99b5be4-27d1-40e8-bb26-3c2c20f4e22f" />


## RESULT:
Thus, the Java program to overwrite the existing content of a file using FileWriter was executed successfully.
