# 🔐 Password Security Tool

A **Password Security Tool** built using **Python, Flask, HTML, CSS, and JavaScript** that helps users evaluate the strength of their passwords and generate secure passwords. The application analyzes passwords based on security best practices and checks them against a list of commonly used passwords to reduce the risk of weak credentials.

---

# 📌 Features

* ✅ Password strength analysis
* ✅ Password scoring system
* ✅ Checks against common passwords
* ✅ Provides security feedback and suggestions
* ✅ Secure password generator
* ✅ Responsive and user-friendly interface
* ✅ REST API built with Flask
* ✅ Cross-Origin Resource Sharing (CORS) support

---

# 🛠️ Technologies Used

### Backend

* Python 3.x
* Flask
* Flask-CORS

### Frontend

* HTML5
* CSS3
* JavaScript

### Other

* JSON
* Common Password Dataset

---

# 📂 Project Structure

```text
password_checker_app/
│
├── app.py
├── password_checker.py
├── password_generator.py
├── common_passwords.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── README.md
```

---

# ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/password-security-tool.git
```

### 2. Navigate to the project folder

```bash
cd password-security-tool
```

### 3. Install dependencies

```bash
pip install flask flask-cors
```

### 4. Run the application

```bash
python app.py
```

---

# 🌐 Access the Application

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

# 🔍 Password Strength Evaluation

The application evaluates passwords using multiple security parameters:

* Password length
* Uppercase letters
* Lowercase letters
* Numbers
* Special characters
* Password uniqueness
* Common password detection

Based on these checks, passwords are classified as:

* Weak
* Moderate
* Strong
* Very Strong

---

# 🔐 Password Generator

The built-in password generator creates secure passwords with:

* Random uppercase letters
* Random lowercase letters
* Numbers
* Special characters
* Configurable password length

---

# 📡 API Endpoints

## Check Password

**POST** `/check`

### Request

```json
{
  "password": "MyPassword123!"
}
```

### Response

```json
{
  "strength": "Strong",
  "score": 85,
  "feedback": [
    "Good password length",
    "Contains special characters"
  ],
  "common_check": "Password is unique",
  "is_unique": true
}
```

---

## Generate Password

**GET** `/generate`

or

**POST** `/generate`

### POST Request

```json
{
  "length": 16
}
```

### Response

```json
{
  "password": "R@nd0m#P4ssw0rd",
  "strength": "Very Strong",
  "score": 100
}
```

---

# 🎯 Future Enhancements

* Password breach detection using Have I Been Pwned API
* Password history management
* User authentication
* Dark mode
* Password entropy calculation
* Password expiry reminders
* Multi-language support
* Downloadable password security report

---

# 🎓 Learning Outcomes

This project demonstrates knowledge of:

* Python Programming
* Flask Web Framework
* REST API Development
* Frontend Development
* Password Security Principles
* Client-Server Architecture
* Secure Password Generation
* JSON Data Handling

---

# 📷 Screenshots

Add screenshots of the following pages:

* Home Page
* Password Strength Checker
* Password Generator
* Strength Analysis Result

---

# 👩‍💻 Author

Keerthisri D.

B.E. Computer Science and Engineering (Cyber Security)

Rajalakshmi Engineering College

GitHub: https://github.com/keerthi418

---

# 📄 License

This project is developed for educational and learning purposes. You are free to use, modify, and enhance it for academic and personal projects.

---

⭐ If you found this project helpful, consider giving it a star on GitHub!
<img width="925" height="260" alt="image" src="https://github.com/user-attachments/assets/91c04157-3dbb-4c80-9ba5-7da5d7426237" />
