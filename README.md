# expensetracker-
expenses = []

while True:
    choice = input("\n1.Add  2.Show  3.Exit: ")

    if choice == "1":
        item = input("Item: ")
        amount = float(input("Amount: "))
        expenses.append((item, amount))

    elif choice == "2":
        total = 0
        for item, amount in expenses:
            print(item, "-", amount)
            total += amount
        print("Total:", total)

    elif choice == "3":
        break

    else:
        print("Enter 1, 2 or 3")
