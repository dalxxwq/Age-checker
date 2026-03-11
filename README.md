## Age checker

Age Checker is a simple Python program that asks the user for their age and determines if the person is a child, teenager, or adult using if, elif, and else.

## Description

 A simple Python script that asks for your age and tells you if you're a child, teenager, or adult using basic `if-elif-else` statements.

## Getting Started

### Dependencies

- Python 3 (any version from 3.6 and up works great)
  - The program uses only built-in Python features — **no external libraries** needed!
- Works on:
  - Windows
  - macOS
  - Linux
  - Basically any OS that can run Python

No installation of extra packages required. Just Python itself.

### Installing

You don't need to "install" anything special — just download or copy the code.

Two easy ways:

1. **Quick copy-paste method** (recommended for beginners):
   - Create a new file called `age_checker.py` (or any name you like, ending with `.py`)
   - Paste the following code into it:

```python
age = int(input("Please enter your age: "))

if age <= 11:
    print("You a child!")
elif 12 <= age <= 17:
    print("You a teenager!")
else:
    print("You an adult!")
```

2. **Download from GitHub:**
    - Go to this repository
    - Click the green **Code** button → **Download ZIP**
    - Extract the ZIP file
    - Find the file `age_checker.py` (or whatever you named it)

### Executing program

Make sure you have Python installed (you can check by opening terminal/command prompt and typing `python --version` or `python3 --version`).

Then follow these steps:

1. Open a terminal / command prompt / PowerShell
2. Navigate to the folder where your `age_checker.py` file is saved
Example:
```bash
cd path/to/your/folder
```
(on Windows you can also just right-click inside the folder → "Open in Terminal" / "Open PowerShell here")

3. Run the program using one of these commands:
```bash
python age_checker.py
```
or (if the above doesn't work, try this one — common on macOS/Linux):
```bash
python3 age_checker.py
```

4. When it asks "Please enter your age:", type a number and press Enter

Example run:
```text
Please enter your age: 15
You a teenager!
```

That's it! Super simple 😄

Have fun — and feel free to play with the code (try adding more age groups, error handling for letters, etc.).

## Help

### Common problems & quick fixes

| Problem | What usually causes it | How to fix |
|--------|------------------------|------------|
| `SyntaxError: invalid syntax` | You copied the code with wrong indentation (Python is very strict about spaces/tabs) | Make sure every line under `if`, `elif`, `else` is indented with **4 spaces** (or consistently use Tab — but don't mix them) |
| `ValueError: invalid literal for int() with base 10` | User typed letters, spaces, or nothing instead of a number | For now the program crashes — that's normal for a first version. Later you can add `try/except` to handle this nicely (see ideas below) |
| Command `python age_checker.py` says "python is not recognized" | Python is not installed or not added to PATH | • Download & install Python from https://www.python.org<br>• During installation check "Add Python to PATH"<br>• After install, restart terminal / command prompt |
| `python` works but `python3` is needed (or opposite) | Some systems (especially macOS/Linux) use `python3` instead of `python` | Try the other command:<br>`python3 age_checker.py` |
| Program runs but shows strange age messages | You entered a negative number or very big number | The program accepts any integer right now. You can later add checks like `if age < 0:` |
| Nothing happens after I press Enter | You forgot to press Enter after typing the number | Just press Enter after typing your age |

### Want to make the program better? (easy next steps)

Here are a few very simple improvements beginners often add:

1. Prevent crash when typing letters:
```python
try:
    age = int(input("Please enter your age: "))
except ValueError:
    print("Please enter a number!")
    exit()   # or you can use a loop to ask again
```

2. Add check for negative age:
```Python
if age < 0:
    print("Age can't be negative!")
elif age <= 11:
    ...
```

3. Ask again if input is wrong (simple loop):
```Python
while True:
    try:
        age = int(input("Please enter your age: "))
        break
    except ValueError:
        print("That's not a number. Try again.")
```

Feel free to copy-paste any of these ideas — or experiment yourself!

If you're still stuck, just open an issue in this repository with:

- What you typed
- What error/message you see
- What OS you're using (Windows / macOS / Linux)

## Authors

- **xovren**  
  - GitHub: [@xovren](https://github.com/xovren)  
  - This is my first (or one of my first) Python projects — feel free to say hi or suggest improvements!
