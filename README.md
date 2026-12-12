# Calculator

num1 = int(input("enter your first number :"))
num2 = int(input("enter your second number :"))

opretor = input("+", "-", "*", "/")

if opretor == "+" :
    
    choice = input("1. num1 + num2\n2.num2 + num1 :")
    if choice == "1" :
    print(num1 + num2)

    elif choice == "2" :
    print(num2 + num1)

elif opretor == "-" :

    choice = input("1.num1 - num2\n2.num2- num1 :")
    if choice == "1" :
    print(num1 - num2)

    elif choice == "2" :
    print(num2 - num2) 

elif opretor == "*" :

    choice = input("1.num1 * num2\n2.num2 * num1 :")

    if choice == "1" :
    print(num1 * num2)

    elif choice == "2" :
    print(num2 * num1)

elif opretor == "/" :

    choice = input(1.num1 / num2\n2.num2 / num1 :")

    if choice == "1" :
    print(num1 * num2)

    elif choice == "2" :
    print(num2 / num1) 

else :
print("invalid opretor ~~")
