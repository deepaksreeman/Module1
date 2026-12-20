# Module 1 - Python Programs

This README contains five Python programs covering datatypes, boolean expressions, character literals, complex numbers, string input, and conditional statements.

## Table of Contents

1. [Even or Odd Checker](#1-even-or-odd-checker)
2. [Boolean Expression Evaluation](#2-boolean-expression-evaluation)
3. [Character Literal](#3-character-literal)
4. [Complex Number](#4-complex-number)
5. [Read and Print a String](#5-read-and-print-a-string)

---

## 1. Even or Odd Checker

### Aim

To write a Python program that checks whether a given number is even or odd using an `if...else` statement.

### Procedure

1. Read an integer from the user.
2. Store the integer in a variable named `a`.
3. Use the modulo operator `%` to find the remainder when `a` is divided by `2`.
4. If `a % 2 == 0`, print `EVEN`.
5. Otherwise, print `ODD`.

### Program

```python
a = int(input())

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

### Output

#### Input

```text
12
```

#### Result

```text
EVEN
```

#### Input

```text
17
```

#### Result

```text
ODD
```

### Result

The program executes successfully and produces the expected output.

---

## 2. Boolean Expression Evaluation

### Aim

To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

### Procedure

1. Store the result of `0 == True` in variable `a`.
2. Store the result of `False == False` in variable `b`.
3. Store the result of `True + True` in variable `c`. In Python, `True` is treated as `1`.
4. Store the result of `False + 9` in variable `d`. In Python, `False` is treated as `0`.
5. Print each variable along with a suitable label.

### Program

```python
a = 0 == True
b = False == False
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

### Output

```text
a is False
b is True
c: 2
d: 9
```

### Result

The program executes successfully and produces the expected output.

---

## 3. Character Literal

### Aim

To write a Python program that prints the character literals `'T'` and `'a'`.

### Procedure

1. Print the character literal `'T'`.
2. Print the character literal `'a'`.

### Program

```python
print('T')
print('a')
```

### Output

```text
T
a
```

### Result

The program executes successfully and produces the expected output.

---

## 4. Complex Number

### Aim

To write a Python program that reads two integers, creates a complex number using them, and prints the complex number with its real and imaginary parts.

### Procedure

1. Read the real part as an integer and store it in variable `a`.
2. Read the imaginary part as an integer and store it in variable `b`.
3. Create a complex number `x` using `complex(a, b)`.
4. Print the complex number.
5. Print `x.real`, the real part of the complex number.
6. Print `x.imag`, the imaginary part of the complex number.

### Program

```python
a = int(input())
b = int(input())

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

### Output

#### Input

```text
4
5
```

#### Result

```text
(4+5j)
4.0
5.0
```

### Result

The program executes successfully and produces the expected output.

---

## 5. Read and Print a String

### Aim

To write a Python program that reads a string from the user and prints it.

### Procedure

1. Declare a variable named `men_stepped_on_the_moon`.
2. Use the `input()` function to read a string and store it in the variable.
3. Print the value stored in the variable.

### Program

```python
men_stepped_on_the_moon = input()

print(men_stepped_on_the_moon)
```

### Output

#### Input

```text
Neil Armstrong
```

### Result

The program executes successfully and produces the expected output.

#### Result

```text
Neil Armstrong
```
