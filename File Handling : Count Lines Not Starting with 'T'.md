# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
text = """The sun is shining.
Python is easy.
This is a beautiful day.
Learning coding is fun."""

count = 0

for line in text.split('\n'):
    if not line.startswith('T'):
        count += 1

print("Number of lines:", count)
```
## Output
<img width="1535" height="412" alt="image" src="https://github.com/user-attachments/assets/56b44782-b63b-437c-ac09-808c6fbae4c2" />

## Result
the output was verified sucessfully
