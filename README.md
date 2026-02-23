# # Lab 3a - Decision Statements
Joshua Vega CISC 179

## 1) ASCII Table Research
I used a loop to print all printable keyboard characters (ASCII 32 to 126).

```python
for code in range(32, 127):
    print(code, "->", chr(code))
```

```python
print(10 > 4 and 50 < 100)   # True
print(10 < 4 and 50 < 100)   # False

print(10 < 4 or 50 > 100)    # False
print(10 > 4 or 50 > 100)    # True
print(not (10 > 4))          # False
```

3) Bitwise Logical Operators

```python
x = 0b1110  # 14
y = 0b1011  # 11

result_or = x | y
print(result_or)        # decimal
print(bin(result_or))   # binary

result_and = x & y
print(result_and)
print(bin(result_and))

result_xor = x ^ y
print(result_xor)
print(bin(result_xor))
```
```python


Decision Statements
```python

number1 = int(input("Enter the first number: "))
number2 = int(input("Enter the second number: "))

if number1 > number2:
    larger_number = number1
else:
    larger_number = number2

print("The larger number is:", larger_number)
```

```python
x = 10

if x > 5:
    if x == 6:
        print("nested: x == 6")
    elif x == 10:
        print("nested: x == 10")
    else:
        print("nested: else")
else:
    print("else")
```


5a) Largest of three integers


```python

# I ask for 3 numbers
n1 = int(input("Enter number 1: "))
n2 = int(input("Enter number 2: "))
n3 = int(input("Enter number 3: "))

# I check which one is the biggest
if n1 >= n2 and n1 >= n3:
    print("The biggest is:", n1)
elif n2 >= n1 and n2 >= n3:
    print("The biggest is:", n2)
else:
    print("The biggest is:", n3)

```

5b) Even or odd

```python
number = int(input("Write a number: "))

if number % 2 == 0:
    print("It is even")
else:
    print("It is odd")

```

5c) CISC 179 grading scheme

```python
# Grades for the class
grade = int(input("What is your percent? "))

if grade >= 90:
    print("Grade: A - Very good work!")
elif grade >= 80:
    print("Grade: B - Good job.")
elif grade >= 71:
    print("Grade: C - You passed.")
elif grade >= 65:
    print("Grade: D - Low grade.")
else:
    print("Grade: F - You failed.")

```

5d) Truth table
```python
op = input("Type operator (and/or/not): ")

print("\nTruth Table")
print("-----------")

if op == "and":
    print("A       B       Result")
    print("False   False  ", False and False)
    print("False   True   ", False and True)
    print("True    False  ", True and False)
    print("True    True   ", True and True)

elif op == "or":
    print("A       B       Result")
    print("False   False  ", False or False)
    print("False   True   ", False or True)
    print("True    False  ", True or False)
    print("True    True   ", True or True)

```


6)
```python
name = input("Your name: ")
time = int(input("Time (example 1400): "))

if time < 1200:
    print("Hi", name, "good morning")
elif time < 1800:
    print("Hi", name, "good afternoon")
else:
    print("Hi", name, "good evening")

print("Bye bye")
```


7)

```python

x = 1
y = 1.0
z = "1"

if x == y:
    print("one")
if y == int(z):
    print("two")
elif x == y:
    print("three")
else:
    print("four")

```
my answer without run the code
```python
one , two
```

Challenges

I had some errors with the indentation in my if statements. Also it was hard to remember the difference between and and the & symbol. The truth table was the most difficult part for me but I finished it.
