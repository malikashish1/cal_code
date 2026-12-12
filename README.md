
# =====================================
# Python Calculator
# Author: Ashish Malik
# Description: A simple calculator
# =====================================

def calculator():
    print("\n==============================")
    print("       PYTHON CALCULATOR")
    print("==============================")

    while True:
        print("\nSelect Operation:")
        print("1. Addition (+)")
        print("2. Subtraction (-)")
        print("3. Multiplication (*)")
        print("4. Division (/)")
        print("5. Modulus (%)")
        print("6. Power (**)")
        print("7. Exit")

        choice = input("\nEnter your choice (1-7): ")

        if choice == "7":
            print("Thank you for using Calculator!")
            break

        if choice not in ["1", "2", "3", "4", "5", "6"]:
            print("Invalid choice! Try again.")
            continue

        try:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))

            if choice == "1":
                result = num1 + num2
                operator = "+"

            elif choice == "2":
                result = num1 - num2
                operator = "-"

            elif choice == "3":
                result = num1 * num2
                operator = "*"

            elif choice == "4":
                if num2 == 0:
                    print("Error: Cannot divide by zero!")
                    continue
                result = num1 / num2
                operator = "/"

            elif choice == "5":
                if num2 == 0:
                    print("Error: Cannot use zero in modulus!")
                    continue
                result = num1 % num2
                operator = "%"

            elif choice == "6":
                result = num1 ** num2
                operator = "**"

            print("\n------------------------------")
            print(f"Result: {num1} {operator} {num2} = {result}")
            print("------------------------------")

        except ValueError:
            print("Please enter valid numbers!")

calculator()

