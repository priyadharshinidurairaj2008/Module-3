# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
~~~
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for word in items:
    if not re.search(r"e", word):
        l1.append(word)

print(l1)
~~~
## Output
<img width="307" height="197" alt="{3367DE6F-557F-4CAE-89DE-06ABC5B1332C}" src="https://github.com/user-attachments/assets/48885cf6-de92-438d-ad4f-e2e342d62c8e" />

## Result
Thus, the Python program that filters out and returns all elements from a list that do not contain the letter `'e'` using regular expressions (`regex`) was written and executed successfully.
