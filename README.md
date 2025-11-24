# ATM-BANK-Management
# Bank Management System

This is my Python project where I tried to build a simple Banking System using OOP (Object Oriented Programming). I made this to practice concepts like Classes, Inheritance, and how to keep data private.

## Project Overview
It is a console-based program (runs in the terminal). You can create an account, put money in, and take it out.
Right now, I am using a Python Dictionary to store the account details while the program is running.

**Note:** Since I haven't added a database yet, all data will be lost when you close the program.

## What I used in this code
* **Python** (Core logic)
* **OOPs Concepts:**
  * Created a parent class `Bank` and child class `Savings`.
  * Used `__bal` (private variable) so that balance cannot be changed directly.
* **Random Module:** To generate a random 4-digit account number automatically.
* **Error Handling:** I used `try-except` blocks so the program doesn't crash if someone enters text instead of numbers.

## Features
1. **Open Account:** Takes your name and gives you a unique Account Number.
2. **Deposit & Withdraw:** Simple menu to add or remove money. It checks if you have enough balance before withdrawing.
3. **Interest:** For Savings accounts, it calculates 4% interest.

## How to use
1. Download the `main.py` file.
2. Run it in VS Code or Terminal using `python main.py`.
3. Choose options 1 to 5 from the menu.

### Output Screenshot / Example

Here is how the program looks when running:

```text
=== MY BANK PROJECT ===
1. Open Account
2. Deposit Money
3. Withdraw Money
4. Check Info
5. Exit

Enter option: 1
Enter Name: Vishw
Account Created!
Your Acc Number is: 4521

Enter option: 4
Enter Acc Num: 4521
Name: Vishw
Balance: 0
Interest (4%): 0.0
