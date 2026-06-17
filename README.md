# Day-29-Reverse-Number
Day 29/100 - Python Program to Reverse of a Number

# Reverse a Number
A program to reverse the digits of a given integer by utilizing Python's powerful string slicing capabilities.

## 📝 Description

This program takes an integer inputted by the user and mathematically flips its digits so that it reads backwards. Instead of using a mathematical `while` loop with modulo (`% 10`) and floor division (`// 10`), this script takes a more "Pythonic" and concise shortcut.

It first converts the integer into a string data type. Then, it uses Python's extended slice syntax `[::-1]` to step through the string backwards, effectively reversing the characters. Finally, it converts the reversed string back into an integer before returning the result.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A single positive integer value.

### Output:

* A formatted string stating: "The reverse of [number] is [reversed_a_num]."

### Rules:

1. The program must accept an integer input from the user.
2. The program must use a function (e.g., `reverse_a_number`) to process the data.
3. Inside the function, cast the integer to a string using `str()`.
4. Reverse the string using the slicing method `[::-1]`.
5. Cast the reversed string back into an integer using `int()` to drop any leading zeros that may have formed.
6. Return the reversed integer and print the formatted output.

---

## 💡 Examples

### Example 1 (Standard Integer)

**Input:**

```
12345


```

**Output:**

```
The reverse of 12345 is 54321.


```

**Explanation:** The number is converted to `"12345"`, sliced backwards into `"54321"`, and converted back into the integer `54321`.

### Example 2 (Different Digits)

**Input:**

```
9876


```

**Output:**

```
The reverse of 9876 is 6789.


```

**Explanation:** The string representation `"9876"` is reversed perfectly to `"6789"` and returned as an integer.

### Example 3 (Trailing Zeros)

**Input:**

```
120


```

**Output:**

```
The reverse of 120 is 21.


```

**Explanation:** The number `120` is converted to `"120"`. Reversing it yields `"021"`. When `"021"` is cast back into an integer using `int()`, Python automatically drops the leading zero, resulting in `21`.

### Example 4 (Edge Case Limitation: Negative Numbers)

**Input:**

```
-45


```

**Output:**

```
ValueError: invalid literal for int() with base 10: '54-'


```

**Explanation:** This specific implementation does not handle negative numbers. Converting `-45` to a string yields `"-45"`. Reversing it gives `"54-"`. Attempting to cast `"54-"` back to an integer causes a `ValueError` because the minus sign is no longer at the front of the string.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script)

```bash
git clone https://github.com/adiaryaz/Day-29-Reverse-Number.git
cd reverse-number


```

2. **Run the program**:

```bash
python main.py


```

Enter a positive integer when prompted to see its digits completely reversed.
