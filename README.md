# Banking Management System

A console banking application in Java, with separate menus for customers and employees.

## Features

**Customers**
- Create an account and get an account number
- Deposit, withdraw and check the balance
- Transfer money to another account
- Apply for a loan and see its approval status

**Employees** (login required)
- View all customer accounts
- Approve loans
- Delete accounts

Account data is saved to `customers.txt` when you choose Exit from the main menu, and loaded again on the next run.

## Run it

You need a Java JDK, version 8 or later.

```
javac BankingManagementSystem.java
java BankingManagementSystem
```

The demo employee ID and key are set at the top of the `BankingManagementSystem` class.

## How it works

- `Customer` holds one account's details, its transactions and its loan status
- `BankingManagementSystem` runs the menus and keeps accounts in a `HashMap`, keyed by account number

## Known limits

- The employee login is hardcoded, so it is only suitable for a demo
- Customers open an account by its number, without a PIN
- Data is stored in a text file, not a database
