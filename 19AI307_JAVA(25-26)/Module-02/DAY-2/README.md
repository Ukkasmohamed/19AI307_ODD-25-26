# Ex.No:2(B) METHODS

## QWrite a method void modifyValue(int num) that tries to modify the passed value and print "Inside method: "+num . 

Show in main() that the original value does not change.

After calling modifyValue(int num) method in main , print the "Outside method: "+numUESTION:


## AIM:
To write a Java program to demonstrate pass-by-value by modifying an integer inside a method and showing that the original value remains unchanged.

## ALGORITHM :
1. Start the program.
2. Declare an integer variable num in the main() method and initialize it with a value.
3. Call the modifyValue() method by passing num as an argument.
4. Modify the value inside the method and print "Inside method: " followed by num.
5. Print "Outside method: " followed by the original num and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Methods using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class Main{
    void value(int num){
        num = num + 10;
        System.out.println("Inside method: " + num );
    }
    
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int num = sc.nextInt();
        
        Main obj = new Main();
        obj.value(num);
        
        System.out.println("Outside method: " + num);
    }
}
```



## OUTPUT:

<img width="547" height="187" alt="image" src="https://github.com/user-attachments/assets/76adfcdf-3d76-4fa6-bcd0-b98b153b6137" />


## RESULT:
Thus, the Java program to demonstrate pass-by-value was executed successfully, showing that modifying the parameter inside the method does not change the original value.
