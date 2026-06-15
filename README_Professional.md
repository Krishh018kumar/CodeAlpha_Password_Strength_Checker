# Password Strength Checker

## Project Objective
The objective of this project is to evaluate the strength of a user's password by analyzing important security parameters such as length, uppercase letters, lowercase letters, numbers, and special characters. The program helps users create more secure passwords and improve account security.

---

## Description
This Python-based Password Strength Checker determines whether a password is Weak, Medium, or Strong based on commonly accepted password security standards.

---

## Features
- Checks minimum password length
- Detects uppercase letters (A-Z)
- Detects lowercase letters (a-z)
- Detects numbers (0-9)
- Detects special characters (!, @, #, $, etc.)
- Classifies password strength
- Fast and lightweight
- No external libraries required

---

## Technologies Used
- Python 3
- Built-in string module

---

## Security Criteria

| Security Check | Requirement |
|---------------|-------------|
| Length | At least 8 characters |
| Uppercase Letter | A-Z |
| Lowercase Letter | a-z |
| Numeric Digit | 0-9 |
| Special Character | !@#$%^&* etc. |

---

## Source Code

```python
import string

def check_password_strength(password):
    score = 0

    if len(password) >= 8:
        score += 1

    if any(char.isupper() for char in password):
        score += 1

    if any(char.islower() for char in password):
        score += 1

    if any(char.isdigit() for char in password):
        score += 1

    if any(char in string.punctuation for char in password):
        score += 1

    if score <= 2:
        return "Weak Password"
    elif score <= 4:
        return "Medium Password"
    else:
        return "Strong Password"

password = input("Enter Password: ")
result = check_password_strength(password)

print("Password Strength:", result)
```

---

## How to Run

1. Install Python 3.
2. Save the program as `password_checker.py`.
3. Open terminal or command prompt.
4. Navigate to the project directory.
5. Run:

```bash
python password_checker.py
```

---

## Sample Outputs

### Example 1

Input:
```
12345
```

Output:
```
Password Strength: Weak Password
```

### Example 2

Input:
```
abc12345
```

Output:
```
Password Strength: Medium Password
```

### Example 3

Input:
```
Abc@12345
```

Output:
```
Password Strength: Strong Password
```

---

## Project Structure

```
Password-Strength-Checker/
│
├── password_checker.py
├── README.md
└── screenshots/
    ├── output1.png
    └── output2.png
```

---

## Screenshots

Add screenshots of program execution inside the `screenshots` folder and display them here.

Example:

```
screenshots/output1.png
screenshots/output2.png
```

---

## Future Enhancements

- Graphical User Interface (GUI) using Tkinter
- Password Strength Score (0-100)
- Password Generator
- Password Suggestions
- Dark Mode Interface
- Password History Analysis

---

## Learning Outcomes

Through this project, the following concepts are demonstrated:

- Functions in Python
- Conditional Statements
- Loops and Iteration
- String Handling
- Cybersecurity Fundamentals
- Password Security Standards

---

## Internship Information

**Domain:** Cyber Security

**Organization:** CodeAlpha

**Task:** Password Strength Checker

---

## Author

Krishh
