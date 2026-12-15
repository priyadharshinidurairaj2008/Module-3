# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
~~~
string = "google"
rev_string = string[::-1]

if string == rev_string:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")
~~~

## Output
<img width="453" height="140" alt="{D24B809B-4F5C-4018-8E68-094AAFBBEBF0}" src="https://github.com/user-attachments/assets/bc0a1fd6-c362-45ed-a293-bc480cf99e4a" />

## Result
Thus, the Python program to check whether the string `"google"` is a palindrome or not without using built-in palindrome checking functions was written and executed successfully.
