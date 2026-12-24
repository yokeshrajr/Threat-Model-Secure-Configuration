# Threat Model and Secure Configuration

## Project Description

This project demonstrates threat modeling and basic security
hardening for a small Flask feedback web application.

## Technologies

- Python
- Flask
- Flask-WTF
- HTML
- GitHub

## Project Features

- CSRF protection
- Input validation
- Request size restriction
- Security response headers
- Environment-based secret configuration
- Threat modeling using STRIDE
- Risk assessment
- Security hardening plan

## Requirements

- Python 3.10 or above
- pip

## Installation

Clone the repository:

git clone https://github.com/yokeshrajr/Threat-Model-Secure-Configuration.git

Move into the folder:

cd Threat-Model-Secure-Configuration

Create a virtual environment:

python -m venv .venv

Activate it on Windows:

.venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Create a .env file by copying .env.example.

Replace SECRET_KEY with a strong random secret.

Run the application:

python app.py

Open this address in your browser:

http://127.0.0.1:5000

Health check:

http://127.0.0.1:5000/health

## Documentation

- threat-model.md
- risk-assessment.md
- security-hardening-plan.md
- security-checklist.md
- assets/threat-model-diagram.svg

## Security Notice

This is an educational demonstration, not a production-ready
application. Authentication, rate limiting, HTTPS deployment,
monitoring, and further security testing are still required.

## Author

Yokesh Raj R

Cyber Security Department

Dhanalakshmi Srinivasan College of Engineering and Technology
