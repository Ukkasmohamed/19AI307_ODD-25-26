# Ex.No:4(C)  COMPOSITION IN JAVA

## QUESTION:
Implement a system where a Library contains multiple Book objects. Each Book is created inside the Library. Books can't exist independently (Composition).

## AIM:
To write a Java program to demonstrate composition by creating a Library class that contains multiple Book objects, where books cannot exist independently of the Library.

## ALGORITHM :
1. Start the program.
2. Create a Book class with attributes to store book details.
3. Create a Library class that contains multiple Book objects.
4. Create Book objects inside the Library class and display their details.
5. Create a Library object, display all book details and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Composition Concepts in Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.*;

public class CompositionExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Library library = new Library();

        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String title = sc.nextLine();
            String author = sc.nextLine();
            library.addBook(title, author);
        }

        library.showBooks();
        sc.close();
    }
}

class Book {
    private String title;
    private String author;

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    public String getDetails() {
        return title + " by " + author;
    }
}

class Library {
    private List<Book> books = new ArrayList<>();
    
    public void addBook(String title, String author) {
        books.add(new Book(title, author));
    }

    public void showBooks() {
        System.out.println("Books in Library:");
        if(books.isEmpty()){
            System.out.println("No books in library.");
        }
        else {
            for (Book b : books){
                System.out.println("- " + b.getDetails());
            }
        }

    }
}



```

## OUTPUT:


<img width="751" height="432" alt="image" src="https://github.com/user-attachments/assets/bc31a8f7-4b2f-42cb-a1de-bb6693b5d0cf" />


## RESULT:
Thus, the Java program to demonstrate composition by creating a Library containing multiple Book objects was executed successfully.
