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
# Create story.txt file
with open("story.txt", "w") as file:
    file.write("The sun is bright\n")
    file.write("A bird is flying\n")
    file.write("The sky is blue\n")
    file.write("Today is Monday\n")
    file.write("Python is easy\n")

# Count lines not starting with T
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with T:", count)

## Output
<img width="383" height="32" alt="image" src="https://github.com/user-attachments/assets/f40bd7c0-670e-48f0-9a40-00a36d4bbc2e" />

## Result
the program was successfully
