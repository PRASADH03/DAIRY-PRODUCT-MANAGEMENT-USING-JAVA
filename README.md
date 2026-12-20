# Dairy Product Billing and Management System

A console-based application developed using Java to manage dairy products, customer accounts, product inventory, billing, and product returns.

## Project Overview

The Dairy Product Billing and Management System is designed to simplify basic dairy shop operations. It provides separate functionalities for billers and consumers, allowing product management, customer registration, product purchases, tax calculation, and inventory updates.

## Features

### Biller Module
- Admin login authentication.
- Add new dairy products.
- Update existing product details.
- Delete products using product ID.
- View available products.
- Automatically generate product IDs.

### Consumer Module
- New customer registration.
- Customer login authentication.
- View available products.
- Purchase products by entering product names and quantities.
- Calculate product costs and applicable tax.
- Generate bill numbers.
- Return purchased products.
- Update product stock after purchases and returns.

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- ArrayList
- Java Scanner Class

## Application Workflow

1. Launch the application.
2. Select the Biller or Consumer module.
3. Billers can log in to manage product information.
4. Consumers can register or log in.
5. Consumers can view products and make purchases.
6. The application calculates the total cost, including tax.

## How to Run

1. Clone this repository:

   `git clone https://github.com/PRASADH03/DAIRY-PRODUCT-MANAGEMENT-USING-JAVA.git`

2. Open the project in Visual Studio Code or any Java-supported IDE.

3. Compile the Java file:

   `javac Main.java`

4. Run the application:

   `java Main`

## Project Structure

```text
DAIRY-PRODUCT-MANAGEMENT-USING-JAVA/
│
├── Main.java
└── README.md
```
## Screenshots

### Biller Module
![Biller Module](screenshots/Biller.png)

### Consumer Module
![Consumer Module](screenshots/consumer.png)

## Learning Outcomes

- Understanding Java Object-Oriented Programming concepts.
- Working with ArrayList for data management.
- Implementing basic login and registration workflows.
- Performing billing and tax calculations.
- Managing product inventory through Java collections.
