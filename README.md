## 🚗 MotoMart
Secure Car Buy & Sell Web Application
MotoMart is a secure car buying and selling web platform built using Django and PostgreSQL.
It allows users to register, authenticate securely, list vehicles for sale, and purchase cars through a clean and structured web interface.

# 🚀 Features
🔐 Secure Authentication System

User Registration
Secure Login / Logout
Password hashing (Django default secure hashing)
Session management
CSRF protection enabled
Form validation & sanitization

# 🚘 Car Marketplace Features
Add car listings
Upload vehicle details
Browse available cars
View detailed car pages
Buy / Contact seller functionality
Dynamic database-driven content

# 🛡️ Security Features
MotoMart is built with security best practices:
Django ORM (prevents SQL Injection)
CSRF Middleware enabled
Secure password hashing
Server-side validation
PostgreSQL backend (robust relational DB)
Authentication required for sensitive actions
Form data validation

# 🏗️ Tech Stack
Backend: Python
Framework: Django
Database: PostgreSQL
Frontend: HTML / CSS(bootstrap)
Template Engine: Django Templates

# 📂 Project Structure
    MotoMart/
    │
    ├── manage.py
    ├── motomart/
    │   ├── settings.py
    │   ├── urls.py
    │
    ├── app/
    │   ├── models.py
    │   ├── views.py
    │   ├── forms.py
    │   ├── templates/
    │
    ├── static/
    ├── db.sqlite3 / PostgreSQL config
    └── README.md

⚙️ Installation Guide
1️⃣ Clone Repository
```bash
git clone https://github.com/rutikavhad/MotoMart.git
cd MotoMart
```
2️⃣ Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```
3️⃣ Install Requirements
```
pip install -r requirements.txt
```
4️⃣ Setup PostgreSQL Database
Make sure PostgreSQL is installed and running.
Update settings.py:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'motomart',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```
5️⃣ Run Migrations
```
python manage.py makemigrations
python manage.py migrate
```
6️⃣ Run Server
```
python manage.py runserver
```
Visit:
```
http://127.0.0.1:8000/
```
🧠 What This Project Demonstrates
Full-stack Django development
Database modeling
Secure authentication system
Secure backend architecture
Clean MVC pattern (MTV in Django)
Production-ready backend structure

🔮 Future Improvements
Payment gateway integration
JWT authentication
REST API (Django REST Framework)
Role-based access (Buyer / Seller / Admin)
Image optimization
Docker deployment
AWS deployment

# 👩‍💻 Author
Rutik :)
Backend & Security-Focused Developer
Interested in Web Security, WAF Systems, and Secure Web Applications.
