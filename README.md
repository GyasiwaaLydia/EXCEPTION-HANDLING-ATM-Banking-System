# Exception Handling – ATM Banking System

## Overview
This project implements a simplified ATM banking system as a case study
in exception handling. It defines a BankAccount class with deposit,
withdraw, and balance-check functionality, along with a custom exception
for insufficient funds.

## Features
- deposit(amount) — adds funds, rejects negative deposits (ValueError)
- withdraw(amount) — removes funds, validates the amount and raises
  InsufficientFundsError if the withdrawal exceeds the balance
- check_balance() — displays the current balance

## Custom Exception
Insufficient Funds Error is raised when a withdrawal amount is greater
than the available account balance.

## Usage
python bank_account.py


 Author:Gyasiwaa Lydia