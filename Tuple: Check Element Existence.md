# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
x = ("p", "y", "t", "h", "o", "n", 5, 8, 12)

has_n = "n" in x
has_8 = 8 in x

print("Tuple:", x)
print("Does 'n' exist in tuple?", has_n)
print("Does 8 exist in tuple?", has_8)
## Output
Tuple: ('p', 'y', 't', 'h', 'o', 'n', 5, 8, 12)
Does 'n' exist in tuple? True
Does 8 exist in tuple? True
## Result
The Python program successfully checked the tuple ('p', 'y', 't', 'h', 'o', 'n', 5, 8, 12) using the in operator and confirmed that both 'n' and 8 exist in the tuple (True for both).
