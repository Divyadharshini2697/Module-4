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

count = 0

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count += 1

f.close()

print(count)


## Output
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d2b596e3-83fd-4a0d-856a-89c273f843d8" />



## Result
Thus, the Python program to count the number of lines that do not start with the letter 'T' in a text file was successfully executed, and the output obtained was 3.
