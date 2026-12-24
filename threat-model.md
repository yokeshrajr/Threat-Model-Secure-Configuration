# Threat Model

## 1. Project Overview

Project Name: Secure Feedback Web Application

Technology: Python, Flask, HTML

Purpose: Demonstrate threat modeling and secure configuration.

## 2. Important Assets

1. Application secret key
2. User feedback
3. User browser session
4. Application availability
5. Application configuration

## 3. Users and Attackers

- Normal users: Submit feedback.
- Administrator: Maintains the application.
- Attackers: Attempt unauthorized access or disruption.

## 4. Entry Points

- Feedback form
- HTTP requests
- Application configuration
- Session cookies

## 5. STRIDE Threat Analysis

### Spoofing
An attacker may attempt to impersonate a legitimate user.

Mitigation: Secure session cookie settings.

### Tampering
An attacker may modify submitted form data.

Mitigation: Validate input and use CSRF protection.

### Repudiation
A user may deny submitting a request.

Mitigation: Add secure audit logging in a future version.

### Information Disclosure
An attacker may try to access confidential information.

Mitigation: Protect secret keys and avoid exposing errors.

### Denial of Service
An attacker may send excessive requests.

Mitigation: Limit request size and add rate limiting before deployment.

### Elevation of Privilege
An attacker may try to execute unauthorized actions.

Mitigation: Apply access control and secure coding practices.

## 6. Security Requirements

- Use CSRF protection.
- Validate user input.
- Protect secret keys.
- Use secure HTTP headers.
- Disable debug mode.
- Limit request size.

## 7. Conclusion

Threat modeling helps identify security risks before deployment.
This project demonstrates basic security controls for a small web application.
