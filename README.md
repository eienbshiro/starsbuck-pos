# Starsbuck POS

A desktop point-of-sale system for a coffee shop, built with Java Swing and MySQL.

Final project of **Donn Ronniel G. Salapong**, **Mikko Erron C. Briones**, **Ralph Joaquin Icaro** and **Ram Luis Seguin** for **SE102 (Software Engineering 2)**, made during A.Y. 2024–2025, their second year in the Bachelor of Science in Computer Science program at San Beda University.

![Order screen](screenshots/order.png)

## Features

- Admin login
- Add new or existing customers to an order
- Order screen with stock check, total, payment and change
- Receipt after each order
- Add, update and remove products (removed products can be restored)
- Transaction history

## Concepts applied

- Object-oriented programming, with classes and interfaces for customers, products, employees and transactions
- Desktop interface design with Java Swing forms
- Database design in MySQL, with create, read and update operations through JDBC

## Built with

Java 17, Swing, Maven, MySQL, JDBC, org.json

## Run it

Requires JDK 17, Maven and MySQL 8.

1. Import the database: `mysql -u root < database/biss.sql` (or use phpMyAdmin).
2. The app connects as `root` with no password on `localhost:3306`.
3. Open the project in NetBeans or another IDE and run `com.mycompany.biss.admin_login`.
4. Log in with username `admin` and password `admin123`.

## Project structure

```
├── README.md
├── pom.xml
├── database/       # biss.sql
├── screenshots/
└── src/main/java/  # screens and data classes
```

## Screenshots

| Menu | Products |
|---|---|
| ![Menu](screenshots/menu.png) | ![Products](screenshots/products.png) |

| Receipt | Transactions |
|---|---|
| ![Receipt](screenshots/receipt.png) | ![Transactions](screenshots/transactions.png) |

## Limitations

- The admin login and database settings are written into the code, for local use only
- Employee accounts exist in the database but are not used for login

This is a student project and is not affiliated with Starbucks.
