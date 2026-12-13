# Ex.No:4(D) DESIGN PATTERN  ---- BEHAVIOUR PATTERN

## QUESTION:
Design a program where a Product model stores item info, and the view displays it. Implement a controller to update product price and refresh the view automatically.

## AIM:
To write a Java program to implement the Model-View-Controller (MVC) design pattern by creating a Product model, a view to display product details and a controller to update the product price and refresh the view.

## ALGORITHM :
1. Start the program.
2. Create a Product model class to store product details such as name, ID and price.
3. Create a ProductView class to display the product details.
4. Create a ProductController class to update the product price and refresh the view automatically.
5. Create objects, display the initial product details, update the price, display the updated details and stop the program.
## PROGRAM:
 ```
/*
Program to implement a Behaviour Pattern using Java
Developed by: Mohamed Ukkas R
RegisterNumber:  212225040245
*/

import java.util.Scanner;

public class ProductManagementSystem {

    // ===== Model =====
    static class Product {
        private String name;
        private double price;
        private String code;

        // TODO: Constructor to initialize name, price, code
        Product(String name, double price, String code){
            this.name = name;
            this.price = price;
            this.code = code;
        }
        // TODO: Getter for name
        public String getName(){
            return name;
        }
        // TODO: Getter for price
        public double getPrice(){
            return price;
        }
        // TODO: Getter for code
        public String getCode(){
            return code;
        }
        // TODO: Setter for price
        public void setPrice(double price){
            this.price = price;
        }
    }

    // ===== View =====
    static class ProductView {
        public void displayProduct(String name, double price, String code) {
            System.out.println("--- Product Details ---");
            System.out.println("Name : " + name);
            System.out.println("Price: " + price);
            System.out.println("Code : " + code);
        }
    }

    // ===== Controller =====
    static class ProductController {
        private Product product;
        private ProductView view;

        // TODO: Constructor to initialize product and view
        ProductController(Product product, ProductView view){
            this.product = product;
            this.view = view;
        }
        // TODO: Method updateView() → calls view.displayProduct()
        public void updateView(){
            view.displayProduct(product.getName(), product.getPrice(), product.getCode());
            }
        
        // TODO: Method updatePrice(double) → sets new price and refreshes view
        public void updatePrice(double newPrice){
            product.setPrice(newPrice);
            updateView();
        }
    }

    // ===== Main Method =====
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // TODO: Take input - name, price, code, newPrice
        String name = sc.nextLine();
        double price = sc.nextDouble();
        String code = sc.next();
        double newPrice = sc.nextDouble();
        // TODO: Create Product, View, and Controller objects
        Product p = new Product(name, price, code);
        ProductView v = new ProductView();
        ProductController c = new ProductController(p, v);
        // TODO: Call controller.updateView()
        c.updateView();
        // TODO: Call controller.updatePrice(newPrice)
        c.updatePrice(newPrice);
        sc.close();
    }
}

```
 
## OUTPUT:


<img width="553" height="280" alt="image" src="https://github.com/user-attachments/assets/69a854f1-eb90-40c1-a06a-0aa5be2ea6a7" />


## RESULT:
Thus, the Java program to implement the Model-View-Controller (MVC) design pattern for managing product details and updating the product price was executed successfully.
