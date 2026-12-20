# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters a list and returns all words that do not contain the letter `'e'`, using regular expressions.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store the results.
3. Define a list of words: `['goal', 'new', 'user', 'sit', 'eat', 'dinner']`.
4. Iterate through each word:
   - Use `re.search(r"e", i)` to check whether the word contains `'e'`.
   - If it does not, append the word to `l1`.
5. Print the filtered list.

## 🧾 Program
```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Words without 'e':", l1)
```

## Output
```text
Words without 'e': ['goal', 'sit']
```

## Result
The program uses regex to find and print the words that do not contain the letter `'e'`.
