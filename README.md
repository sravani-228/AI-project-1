import datetime

print("=" * 50)
print("🤖 SMART AI CHATBOT")
print("Type 'help' to see commands.")
print("Type 'exit' to quit.")
print("=" * 50)

while True:
    user = input("\nYou: ").lower()

    if user in ["hi", "hello", "hey"]:
        print("Bot: Hello! How can I help you?")

    elif user == "how are you":
        print("Bot: I am fine. Thanks for asking!")

    elif user == "what is ai":
        print("Bot: AI stands for Artificial Intelligence.")

    elif user == "what is python":
        print("Bot: Python is a powerful programming language.")

    elif user == "time":
        current_time = datetime.datetime.now().strftime("%H:%M:%S")
        print("Bot: Current Time is", current_time)

    elif user == "date":
        current_date = datetime.datetime.now().strftime("%d-%m-%Y")
        print("Bot: Today's Date is", current_date)

    elif user == "joke":
        print("Bot: Why do programmers prefer Python?")
        print("Bot: Because it's easy to understand and fun to code!")

    elif user == "calculator":
        try:
            num1 = float(input("Enter first number: "))
            op = input("Enter operator (+,-,*,/): ")
            num2 = float(input("Enter second number: "))

            if op == "+":
                print("Result =", num1 + num2)
            elif op == "-":
                print("Result =", num1 - num2)
            elif op == "*":
                print("Result =", num1 * num2)
            elif op == "/":
                print("Result =", num1 / num2)
            else:
                print("Invalid Operator")
        except:
            print("Invalid Input")

    elif user == "help":
        print("\nAvailable Commands:")
        print("hi, hello, hey")
        print("how are you")
        print("what is ai")
        print("what is python")
        print("time")
        print("date")
        print("joke")
        print("calculator")
        print("exit")

    elif user in ["bye", "exit", "quit"]:
        print("Bot: Goodbye! Have a nice day 😊")
        break

    else:
        print("Bot: Sorry, I don't understand that command.")
