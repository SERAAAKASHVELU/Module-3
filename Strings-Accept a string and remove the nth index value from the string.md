# Module 3: Strings — Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes a string and an index as arguments.
2. Initialize an empty string `a` to store the new string.
3. Iterate over each index of the string using a `for` loop.
4. If the current index `i` is not equal to `n`, append the character at index `i` to `a`.
5. Return the modified string `a`.
6. Get the string and index from the user.
7. Call the function and print the result.

## 💻 Program
```python
def remove(text, n):
    a = ""

    for i in range(len(text)):
        if i != n:
            a += text[i]

    return a


text = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

print("String after removal:", remove(text, n))
```

## Output
```text
Enter a string: banana
Enter the index to remove: 2
String after removal: banna
```

## Result
The program removes the character at the specified index and prints the modified string. Indices start at `0`.
