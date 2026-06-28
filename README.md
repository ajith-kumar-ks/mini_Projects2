# 🔐 Password Strength Checker

A simple command-line Password Strength Checker built with Python. It evaluates the strength of a password based on multiple security rules and provides feedback to help users create stronger passwords.

## 🚀 Features

* 🔠 Checks for uppercase letters
* 🔡 Checks for lowercase letters
* 🔢 Checks for digits
* 🔣 Checks for special characters
* 📏 Evaluates password length
* 🔁 Detects repeated characters
* 👤 Warns if the password contains the username
* 📊 Assigns a password strength score
* 💡 Provides suggestions for improvement

## 📂 Project Structure

```text
PasswordStrengthChecker/
│
├── main.py          # Main application
└── README.md        # Project documentation
```

## 🛠️ Technologies Used

* Python 3
* String manipulation
* Functions
* Dictionaries
* Built-in functions (`any()`, `count()`)
* Conditional statements

## ▶️ How to Run

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project folder:

```bash
cd PasswordStrengthChecker
```

3. Run the program:

```bash
python main.py
```

## 📋 How It Works

The program asks the user to enter:

* Username
* Password

It then analyzes the password based on:

* Presence of uppercase letters
* Presence of lowercase letters
* Presence of digits
* Presence of special characters
* Password length
* Repeated characters
* Username included in the password

Finally, it calculates a score and classifies the password strength.

## 📊 Password Strength Levels

| Score | Strength    |
| ----: | ----------- |
|   ≤ 2 | ❌ Very Weak |
| 3 – 4 | ⚠️ Weak     |
| 5 – 6 | 🟡 Medium   |
|   ≥ 7 | ✅ Strong    |

## 🔒 Validation Rules

The application checks whether the password:

* Contains at least one uppercase letter
* Contains at least one lowercase letter
* Contains at least one digit
* Contains at least one special character (`!@#$%^&*`)
* Has a minimum recommended length of 8 characters
* Avoids repeated characters
* Does not contain the username

## 💡 Sample Output

```text
PASSWORD STRENGTH CHECKER

Enter your username: ajith
Enter your password: Ajith@123

Your password includes the username. Please remove the username from your password

Your password strength score is 5
Strength: Medium 🟡
```

## 🎯 Learning Outcomes

This project helped practice:

* Python functions
* String manipulation
* Password validation
* Dictionary usage
* Conditional logic
* Scoring algorithms
* User input handling

## 🌱 Future Improvements

* Hide password while typing using `getpass`
* Support additional special characters
* Detect common or weak passwords
* Estimate password cracking time
* Generate strong password suggestions
* Build a GUI version using Tkinter or CustomTkinter
* Create a web version using Flask

## 📄 License

This project is created for learning and educational purposes.
