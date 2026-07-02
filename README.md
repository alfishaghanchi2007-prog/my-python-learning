# my-python-learning
"My personal coding diary to track my Python and data learning journey before starting B.Pharm."

print("hello world")

Name = "Alfisha Ghanchi"
Age = 19
price = 65.76

print(Name)
print(Age)
print(price)

print(type(Name))
print(type(Age))
print(type(price))

A = 435
B = 557

print(A > B)
print(A < B)
print(A >= B)
print(A <= B)
print(A != B)
print(A == B)

num = 80
num %= 20
print("num", num),

print(not(A <= B))

val1 = True
val2 = True

print("AND operator:", val1 and val2)
print("OR operator:", (A == B) or (A >=B))

str = "Today's $ currency is 97.99$ according $ india remains weak"
print(str.count("$"))

age = 19

if(age >= 18):
    print("can apply for vote and license")
else:
    print("cannot apply for vote and license")    

# Task 1: Find the largest of three numbers
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print("First number is largest:", a)
elif b >= a and b >= c:
    print("Second number is largest:", b)
else:
    print("Third is largest number:", c)

# Task 2: Check if a number is a multiple of 7
x = int(input("Enter the number: "))

if x % 7 == 0:
    print("Multiple of 7")
else:
    print("Not a multiple")


    
