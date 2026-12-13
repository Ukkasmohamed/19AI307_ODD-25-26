# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 

## QUESTION:
A smart city has a grid of sensors installed across various zones to monitor Air Quality (AQI).

There are multiple SmartControllers subscribed to this network. Each SmartController is responsible for a specific AQI range:

GreenZoneController: AQI < 100

AlertZoneController: AQI between 100 and 200

DangerZoneController: AQI > 200

When a sensor reports data, only the relevant controller(s) should be notified based on the AQI.

What Students Must Do:
Implement the Observer pattern

SensorNetwork = Subject

Each SmartController = Observer

Each controller decides if it should react to a reported AQI (based on range)

When SensorNetwork receives data, it notifies only relevant observers

Input Format:
First line: Integer n – number of AQI readings

Next n lines: Each line contains: SensorID AQI_value

Output Format:
For each AQI:

Sensor [SensorID] reports AQI: [value]
[Controller]: Taking appropriate action
...
Only relevant controllers should react to the AQI.

## AIM:
To write a Java program to implement the Observer design pattern using SensorNetwork as a Subject and SmartControllers as Observers to monitor Air Quality Index (AQI) and notify the relevant controllers based on AQI ranges.

## ALGORITHM :
1. Start the program and create a SensorNetwork class as the Subject and SmartController as the Observer.
2. Create three controllers: GreenZoneController, AlertZoneController and DangerZoneController.
3. Define AQI ranges for each controller: below 100, 100 to 200 and above 200 respectively.
4. Read the number of AQI readings, SensorID and AQI value, then notify the relevant controller based on the AQI range.
5. Display the sensor details and appropriate controller action, then stop the program.
## PROGRAM:
 ```
/*
Program to implement a SOLID Principles in Java Program
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

interface Observer {
    void check(int aqi, String sensorId);
}

class GreenZoneController implements Observer {
    public void check(int aqi, String sensorId){
        if(aqi < 100)
        System.out.println("[GreenZoneController]: AQI is good at Sensor " + sensorId + ". No action needed.");
    }
}

class AlertZoneController implements Observer {
     public void check(int aqi, String sensorId){
         if(aqi >= 100 && aqi <= 200)
         System.out.println("[AlertZoneController]: Moderate AQI at Sensor " + sensorId + ". Send public health alert.");
     }
}

class DangerZoneController implements Observer {
     public void check(int aqi, String sensorId){
         if(aqi >200)
         System.out.println("[DangerZoneController]: Critical AQI at Sensor " + sensorId + "! Trigger lockdown protocol.");
     }
}

class SensorNetwork {
     ArrayList<Observer> observer = new ArrayList<>();
     
     void register(Observer o){
         observer.add(o);
     }
     
     void receiveData(String id, int aqi){
         System.out.println("Sensor " + id + " reports AQI: " + aqi);
         
         for(Observer o : observer)
         o.check(aqi, id);
     }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        SensorNetwork network = new SensorNetwork();

        network.register(new GreenZoneController());
        network.register(new AlertZoneController());
        network.register(new DangerZoneController());

        int n = sc.nextInt(); sc.nextLine();
        for (int i = 0; i < n; i++) {
            String[] parts = sc.nextLine().split(" ");
            String id = parts[0];
            int aqi = Integer.parseInt(parts[1]);
            network.receiveData(id, aqi);
        }
    }
}

```
 
## OUTPUT:


<img width="1341" height="248" alt="image" src="https://github.com/user-attachments/assets/79589f54-2062-49b4-83ac-7d7d74dd4f58" />


## RESULT:
Thus, the Java program to implement the Observer design pattern for monitoring AQI and notifying only the relevant SmartControllers was executed successfully.
