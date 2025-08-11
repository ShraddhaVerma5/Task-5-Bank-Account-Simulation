# Task-5-Bank-Account-Simulation
# 💰 Bank Account Simulation – Java OOP

## 📌 Overview
This project simulates basic bank account operations using **Java** and **Object-Oriented Programming (OOP)** principles.  
It allows users to:
- Create an account
- Deposit and withdraw money
- Check account balance
- View transaction history

---

## 🛠 Tools & Technologies
- **Java** (Core OOP concepts)
- **VS Code** or any Java IDE
- **Terminal / Command Prompt**

---

## 📂 Project Structure
Bank-Account-Simulation/
│
├── Account.java # Class to handle account operations (deposit, withdraw, balance, transactions)
├── BankSimulation.java # Main program (menu-driven interface)
└── README.md # Project documentation

---


---

## 🚀 Features
- **Account Creation** with account number, name, and initial balance
- **Deposit Money** with validation
- **Withdraw Money** with balance check
- **Check Balance**
- **Transaction History** stored in an ArrayList
- **Menu-Driven System** for easy navigation

---

## 📜 How It Works
1. User enters account details (Account Number, Name, Initial Balance)
2. Menu is displayed:
   - Deposit
   - Withdraw
   - Check Balance
   - Transaction History
   - Exit
3. User selects an option, and the program performs the operation with proper validations
4. All transactions are logged and can be viewed later

---

## 💻 How to Run
1. **Clone this repository**
   ```bash
   git clone https://github.com/ShraddhaVerma5/Task-5-Bank-Account-Simulation.git
   cd Task-5-Bank-Account-Simulation

   ---

  ## Compile the program
   javac BankSimulation.java

   ---

   ## Run the program
   java BankSimulation

---

## 📌 Sample Output
Enter account number: 101
Enter account holder name: Shraddha Verma
Enter initial balance: 5000

=== BANK MENU ===
1. Deposit
2. Withdraw
3. Check Balance
4. Transaction History
5. Exit
Enter choice: 1
Enter deposit amount: 1000
✅ Amount deposited successfully!

Enter choice: 3
💰 Current Balance: 6000

---

## 📖 Concepts Used
- **Classes & Objects**
- **Encapsulation** (private variables, getters/setters)
- **ArrayList** (for transaction history)
- **Conditional Statements**
- **Loops**
- **User Input Handling with Scanner**



