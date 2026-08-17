# Expense Tracker (Spring Boot + MySQL)

A simple REST API based Spring Boot Project to track expenses. Built with Spring Boot 4, Spring Data JPA, and MySQL.
It can be tested with Postman .

## 1. Prerequisites

- Java 17+
- Maven (or use the included `mvnw` wrapper)
- MySQL Server installed and running

## 2. Create the database

Log into MySQL and run:

```sql
CREATE DATABASE expensetracker;
```

You do NOT need to create the table yourself — Hibernate creates the `expense` table
automatically on startup (`spring.jpa.hibernate.ddl-auto=update`).

## 3. Enter your MySQL credentials

Open:

```
src/main/resources/application.properties
```

Update these three lines with YOUR OWN values:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expensetracker
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

- If MySQL is running on a different host/port, change the URL accordingly.

## 4. Run the app

```bash
./mvnw spring-boot:run
```

(On Windows: `mvnw.cmd spring-boot:run`)

The app starts on **http://localhost:8080**

## 5. Test with Postman

Import `postman_collection.json` (in this folder) into Postman: **File > Import**, then select the file.
It already contains all the requests below, ready to run.

Or test manually:

| Action | Method | URL | Body (JSON) |
|---|---|---|---|
| Get all expenses | GET | `http://localhost:8080/api/expenses` | — |
| Get one expense | GET | `http://localhost:8080/api/expenses/1` | — |
| Get expenses by category | GET | `http://localhost:8080/api/expenses/category/Food` | — |
| Add an expense | POST | `http://localhost:8080/api/expenses` | `{ "title": "Groceries", "amount": 45.50, "category": "Food" }` |
| Update an expense | PUT | `http://localhost:8080/api/expenses/1` | `{ "title": "Groceries", "amount": 50.00, "category": "Food" }` |
| Delete an expense | DELETE | `http://localhost:8080/api/expenses/1` | — |

For POST/PUT in Postman: set method + URL, go to the **Body** tab, choose **raw** + **JSON**, then paste the JSON body.

## Project structure

```
src/main/java/com/example/expensetracker/
├── ExpensetrackerApplication.java   (main class)
├── model/Expense.java               (JPA entity -> "expense" table)
├── repository/ExpenseRepository.java(database access, via Spring Data JPA)
├── service/ExpenseService.java      (business logic)
└── controller/ExpenseController.java(REST endpoints)
```
