# Strings: Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To check whether the string `"google"` is a palindrome.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string using slicing (`[::-1]`).
3. Compare the original string with the reversed string:
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```python
text = "google"
reversed_text = text[::-1]

if text == reversed_text:
    print(text, "is a palindrome.")
else:
    print(text, "is not a palindrome.")
```

## Output
```text
google is not a palindrome.
```

## Result
The program reverses `"google"` and compares it with the original string. Since they are different, `"google"` is not a palindrome.
