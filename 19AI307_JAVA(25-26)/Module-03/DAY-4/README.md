# Ex.No:3(D)    INTERFACE 

## QUESTION:
You are programming bots that analyze weather data. Each bot must implement a common interface and give a prediction.


 Bot Types:

SunBot: Predicts "HOT" if temperature > 30, else "MODERATE".

RainBot: Predicts "COLD" if temperature < 20, else "WARM".

Input:

temperature
botType (1 for SunBot, 2 for RainBot)Output:
Prediction as a string.

## AIM:
To write a Java program to demonstrate interfaces by implementing SunBot and RainBot classes to predict weather conditions based on temperature.

## ALGORITHM :
1. Start the program.
2. Create an interface with a method to predict the weather.
3. Implement the interface using SunBot and RainBot classes with their respective prediction conditions.
4. Read the temperature and botType as input and select the appropriate bot.
5. Display the prediction as a string and stop the program.

## PROGRAM:
 ```
/*
Program to implement a Interface using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

interface weatherBot{
    String predict(int temperature);
}

class SunBot implements weatherBot{
    public String predict(int temperature){
        if (temperature > 30)
        return "HOT";
        else
        return "MODERATE";
    }
}

class RainBot implements weatherBot{
    public String predict(int temperature){
        if (temperature < 20)
        return "COLD";
        else
        return "WARM";
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int temperature = sc.nextInt();
        int type = sc.nextInt();
        
        weatherBot bot;
        if(type == 1)
        bot = new SunBot();
        else
        bot = new RainBot();
        
        System.out.println(bot.predict(temperature));
    }
}
```
 
## OUTPUT:

<img width="296" height="142" alt="image" src="https://github.com/user-attachments/assets/ac683a4c-6cd4-4e8a-bfed-c0f32fa156e1" />


## RESULT:
Thus, the Java program to demonstrate interfaces using SunBot and RainBot for weather prediction was executed successfully.
