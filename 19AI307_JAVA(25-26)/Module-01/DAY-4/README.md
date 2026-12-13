# Ex.No:1(D) ARRAYS

## QUESTION:
Write a Java Program to Find the Average of Array Elements.

## AIM:
To write a Java program to find the average of array elements using an array and a loop.

## ALGORITHM :
1. Start the program.
2. Get the size of the array and its elements as input from the user.
3. Initialize the sum variable to 0.
4. Use a for loop to calculate the sum of all array elements and divide it by the number of elements.
5. Display the average and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Array concept using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int sum = 0, n = sc.nextInt();
        int[] a = new int[n];
        
        for (int i = 0; i < n; i++){
        a[i] = sc.nextInt();
        sum += a[i];
        }
    
    double avg = (double) sum/n;
    System.out.printf("The average of elements is %.2f", avg);
        
    }
}
```

## OUTPUT:

<img width="770" height="455" alt="image" src="https://github.com/user-attachments/assets/9dac9885-9112-41d6-84b8-fde87f1d6e9d" />


## RESULT:
Thus, the Java program to find the average of array elements was executed successfully.
