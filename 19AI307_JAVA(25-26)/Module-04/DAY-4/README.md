# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types

## AIM:
To write a Java program to implement the Abstract Factory Design Pattern to create Button and Checkbox components for dark and light themes based on user input.
## ALGORITHM :
1. Start the program and create Button and Checkbox interfaces.
2. Implement DarkButton, DarkCheckbox, LightButton and LightCheckbox classes.
3. Create an abstract factory interface with methods to create Button and Checkbox objects.
4. Implement DarkFactory and LightFactory to generate the respective UI components based on the selected theme.
5. Get the theme from the user, create the UI components, display their types and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Abstract Factory Pattern using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

interface Button {
    void display();
}
interface Checkbox {
    void display();
}

class Lightbutton implements Button{
    public void display(){
        System.out.println("Light Button created");
    }
}
class Darkbutton implements Button{
    public void display(){
        System.out.println("Dark Button created");
    }
}

class Lightbox implements Checkbox{
    public void display(){
        System.out.println("Light Checkbox created");
    }
}
class Darkbox implements Checkbox{
    public void display(){
        System.out.println("Dark Checkbox created");
    }
}

interface Uifactory{
    Button createbutton();
    Checkbox createbox();
}

class Darkfactory implements Uifactory{
    public Button createbutton(){
        return new Darkbutton();
    }
    public Checkbox createbox(){
        return new Darkbox();
    }
}
class Lightfactory implements Uifactory{
    public Button createbutton(){
        return new Lightbutton();
    }
    public Checkbox createbox(){
        return new Lightbox();
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        String theme = sc.nextLine().toLowerCase();
        
        Uifactory factory;
        
        if(theme.equals("dark")){
            factory = new Darkfactory();
        }
        else if (theme.equals("light")){
            factory = new Lightfactory();
        }
        else{
            System.out.println("Invalid theme");
            return;
        }
        
        Button b = factory.createbutton();
        Checkbox c = factory.createbox();
        
        b.display();
        c.display();
    }
}
```
 
## OUTPUT:
 

<img width="512" height="240" alt="image" src="https://github.com/user-attachments/assets/8885bc0b-9b15-4f19-9aaa-2d9f7e6f31ce" />


## RESULT:
Thus, the Java program to implement the Abstract Factory Design Pattern for creating Button and Checkbox components using dark and light themes was executed successfully.
