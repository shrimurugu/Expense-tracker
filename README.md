# Expense-tracker
Project in python 
expenses = []

while True:
    print("\n1.Add Expense 2.View Total 3.Exit")
    ch = input("Choice: ")

    if ch == "1":
        amount = float(input("Amount: "))
        expenses.append(amount)

    elif ch == "2":
        print("Total Expense:", sum(expenses))

    elif ch == "3":
        break
