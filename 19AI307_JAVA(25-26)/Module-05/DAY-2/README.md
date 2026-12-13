# Ex.No:5(B) SERIALIZATION AND DESERIALIZATION 

## QUESTION:
Write a Java program to serialize a collection of objects (like ArrayList<Student>) into a file.

## AIM:
To write a Java program to serialize a collection of objects (ArrayList<Student>) into a file using ObjectOutputStream.

## ALGORITHM :
1. Start the program.
2. Create a Student class that implements the Serializable interface.
3. Create an ArrayList to store multiple Student objects.
4. Use FileOutputStream and ObjectOutputStream to serialize the ArrayList and write it into a file.
5. Close the streams and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Serialization and Deserialization using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.io.*;
import java.util.*;

class Student implements Serializable {
    private static final long serialVersionUID = 1L;

    private int id;
    private String name;
    private double marks;

    public Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "', marks=" + marks + "}";
    }
}

public class StudentSerializationUserInput {

    public static void serializeStudents(List<Student> students, String fileName) {
        try (ObjectOutputStream oos = new ObjectOutputStream(
                new FileOutputStream(fileName))) {

            oos.writeObject(students);
            System.out.println("Students serialized successfully into: " + fileName);

        } catch (IOException e) {
            System.out.println("Error during serialization: " + e.getMessage());
        }
    }

    @SuppressWarnings("unchecked")
    public static List<Student> deserializeStudents(String fileName) {
        List<Student> students = null;

        try (ObjectInputStream ois = new ObjectInputStream(
                new FileInputStream(fileName))) {

            students = (List<Student>) ois.readObject();
            System.out.println("Students deserialized successfully from: " + fileName);

        } catch (IOException | ClassNotFoundException e) {
            System.out.println("Error during deserialization: " + e.getMessage());
        }

        return students;
    }

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        List<Student> students = new ArrayList<>();

        int n = scanner.nextInt();
        scanner.nextLine();

        // Take student details
        for (int i = 0; i < n; i++) {

            int id = scanner.nextInt();
            scanner.nextLine();

            String name = scanner.nextLine();

            double marks = scanner.nextDouble();

            students.add(new Student(id, name, marks));
        }

        String fileName = "students.dat";

        // Serialize
        serializeStudents(students, fileName);

        // Deserialize
        List<Student> deserializedStudents = deserializeStudents(fileName);

        // Display deserialized data
        if (deserializedStudents != null) {
            System.out.println("\nDeserialized Students:");

            for (Student s : deserializedStudents) {
                System.out.println(s);
            }
        }

        scanner.close();
    }
}
```
 
## OUTPUT:

<img width="988" height="365" alt="image" src="https://github.com/user-attachments/assets/4db645ad-3f28-4d58-8887-320e3d01afaf" />


## RESULT:
Thus, the Java program to serialize a collection of Student objects (ArrayList<Student>) into a file was executed successfully.
