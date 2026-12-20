
# 07 - Web Application Security

## Introduction

Web Application Security focuses on identifying, understanding, preventing, and testing vulnerabilities in websites, web applications, and APIs.

Web applications are common targets because they expose functionality and data through HTTP/HTTPS interfaces.

This phase introduces the technologies behind web applications, common security vulnerabilities, testing methodologies, and secure development practices.

**Important:** Web security is a specialization within cybersecurity. You do not need to master every web technology or vulnerability to work in cybersecurity. However, understanding web security is valuable for penetration testing, application security (AppSec), bug bounty hunting, and some areas of security engineering.

Only test applications that you own or have explicit permission to assess. Use intentionally vulnerable labs for practice.

## Learning Objectives

By the end of this phase, you should be able to:

- Explain how web applications communicate.
- Understand HTTP and HTTPS.
- Inspect HTTP requests and responses.
- Understand cookies, sessions, and authentication.
- Identify common web vulnerabilities.
- Use Burp Suite to inspect and modify requests in authorized labs.
- Understand basic API security.
- Explain how developers can prevent common vulnerabilities.
- Complete beginner-level web security exercises.

## 1. How the Web Works

Learn the basic architecture of a web application.

### Topics

- Client-server architecture
- Frontend and backend
- Web browsers and web servers
- HTML, CSS, and JavaScript fundamentals
- Databases and application logic
- DNS and domain names
- HTTP and HTTPS
- TLS basics
- URLs, query parameters, and URL encoding
- Static and dynamic websites

### Practical Exercises

- Inspect a website using browser Developer Tools.
- Identify the frontend resources loaded by a page.
- Observe requests made when navigating a website.
- Identify the domain, path, query parameters, and HTTP method of a request.

## 2. HTTP Fundamentals

HTTP is the main protocol used for communication between web clients and servers.

### Topics

- HTTP request structure
- HTTP response structure
- HTTP methods:
  - GET
  - POST
  - PUT
  - PATCH
  - DELETE
  - HEAD
  - OPTIONS
- HTTP status codes:
  - 200 OK
  - 301 / 302 Redirect
  - 400 Bad Request
  - 401 Unauthorized
  - 403 Forbidden
  - 404 Not Found
  - 500 Internal Server Error
- Request and response headers
- Request bodies
- Cookies
- Sessions
- Content types
- Authentication headers
- HTTPS and TLS
- Same-Origin Policy
- CORS basics

### Practical Exercises

- Inspect HTTP requests using browser Developer Tools.
- Send requests using curl.
- Compare GET and POST requests.
- Examine response headers and status codes.
- Observe how cookies are created and sent.

## 3. Web Authentication and Access Control

Understand how applications identify users and control access to resources.

### Topics

- Authentication vs authorization
- Password-based authentication
- Multi-factor authentication (MFA)
- Session management
- Cookies and session identifiers
- Password storage and hashing
- Password reset mechanisms
- Role-based access control (RBAC)
- Broken access control
- Insecure Direct Object References (IDOR)
- Authentication weaknesses
- JWT fundamentals
- OAuth 2.0 and OpenID Connect basics

### Practical Exercises

- Analyze authentication flows in a legal training lab.
- Identify session cookies.
- Understand how applications distinguish users and roles.
- Study access-control mistakes in intentionally vulnerable applications.

## 4. Common Web Application Vulnerabilities

Study the most important vulnerability classes and understand their causes, impact, detection, and prevention.

### Topics

- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
  - Reflected XSS
  - Stored XSS
  - DOM-based XSS
- Cross-Site Request Forgery (CSRF)
- Server-Side Request Forgery (SSRF)
- Path Traversal
- File Upload Vulnerabilities
- Security Misconfiguration
- Information Disclosure
- Insecure Deserialization
- Server-Side Template Injection (SSTI)
- Command Injection
- Broken Access Control
- Server-side authentication and authorization weaknesses
- Vulnerable and outdated components

### Important Note

Do not just memorize vulnerability names or payloads.

For every vulnerability, understand:

1. What causes it?
2. Where can it appear?
3. What is its potential impact?
4. How can it be identified safely?
5. How can developers prevent it?
6. How can a security tester document it?

## 5. OWASP Resources and Methodology

OWASP provides widely used resources for application security.

### Topics

- OWASP Top 10
- OWASP Web Security Testing Guide (WSTG)
- OWASP Application Security Verification Standard (ASVS)
- OWASP API Security Top 10
- Secure development lifecycle
- Threat modeling fundamentals
- Vulnerability classification
- Security testing methodology

**Note:** OWASP Top 10 is an awareness document, not a complete penetration-testing methodology. Use the WSTG for more detailed testing guidance. Check the official OWASP website for the current versions.

## 6. Web Security Tools

Learn what these tools do and when to use them.

### Burp Suite

- Proxy
- HTTP history
- Repeater
- Intruder fundamentals
- Decoder
- Comparer
- Scope configuration

### Other Tools

- OWASP ZAP
- Browser Developer Tools
- curl
- Postman
- Nmap for authorized service discovery
- ffuf for authorized content discovery
- Git and source-code review tools

**Important:** Understand the purpose and limitations of each tool. A tool does not replace understanding HTTP, application behavior, and vulnerability causes.

## 7. API Security

Modern applications frequently communicate through APIs.

### Topics

- What is an API?
- REST fundamentals
- JSON
- HTTP methods and status codes
- API authentication
- API authorization
- API keys and tokens
- JWT
- Rate limiting
- Input validation
- Excessive data exposure
- Broken Object Level Authorization (BOLA)
- Broken Function Level Authorization (BFLA)
- API security testing

### Practical Exercises

- Inspect API requests in browser Developer Tools.
- Understand JSON request and response bodies.
- Use Postman or curl with a permitted API.
- Study API vulnerabilities in OWASP training labs.

## 8. Secure Coding and Prevention

Understanding how to exploit vulnerabilities is not enough. Learn how to prevent them.

### Topics

- Input validation
- Output encoding
- Parameterized SQL queries
- Secure session management
- Password hashing
- Access-control enforcement
- CSRF protection
- Secure file handling
- Security headers
- Error handling
- Dependency management
- Secrets management
- Logging and monitoring

### Practical Exercises

- Compare vulnerable and secure code examples.
- Identify unsafe input handling.
- Explain how parameterized queries prevent SQL injection.
- Review authentication and access-control logic.

## 9. Practice Labs and Learning Platforms

Use intentionally vulnerable applications and authorized training environments.

### Recommended Resources

1. PortSwigger Web Security Academy:
   https://portswigger.net/web-security

2. OWASP Juice Shop:
   https://owasp.org/www-project-juice-shop/

3. OWASP WebGoat:
   https://owasp.org/www-project-webgoat/

4. OWASP Web Security Testing Guide:
   https://owasp.org/www-project-web-security-testing-guide/

5. OWASP API Security:
   https://owasp.org/www-project-api-security/

6. MDN Web Docs:
   https://developer.mozilla.org/

7. Burp Suite Documentation:
   https://portswigger.net/burp/documentation

8. OWASP Cheat Sheet Series:
   https://cheatsheetseries.owasp.org/

**Learning recommendation:** Start with PortSwigger Web Security Academy. It provides structured lessons and hands-on labs. Complete the beginner topics before moving to more advanced vulnerability classes.

Check each platform's current free and paid features before planning around them.

## 10. Suggested Projects

Complete practical projects to reinforce what you have learned.

### Project 1: HTTP Traffic Analysis

- Capture web traffic in an authorized lab.
- Identify HTTP methods and status codes.
- Inspect headers, cookies, and request bodies.
- Document the communication flow.

### Project 2: Web Security Testing Report

- Select an intentionally vulnerable application.
- Identify a small number of vulnerabilities.
- Document their causes and impact.
- Provide evidence and remediation recommendations.

### Project 3: Secure Login Application

- Build a simple login application.
- Implement password hashing.
- Add session management.
- Implement basic authorization.
- Apply input validation and secure error handling.

### Project 4: API Security Review

- Use a local or authorized training API.
- Inspect authentication and authorization.
- Review input validation and error handling.
- Document potential security weaknesses.

## 11. Specialization Guidance

Web security knowledge can support several cybersecurity career paths.

### Web Penetration Testing

Focus on:
- HTTP and browser behavior
- OWASP vulnerabilities
- Burp Suite
- Authentication and access control
- API testing
- Penetration-testing reports

### Application Security (AppSec)

Focus on:
- Secure coding
- Code review
- Threat modeling
- Security requirements
- CI/CD security
- Vulnerability remediation

### Bug Bounty Hunting

Focus on:
- Web vulnerability discovery
- Reconnaissance within program scope
- Business logic flaws
- Access-control weaknesses
- Responsible disclosure
- Clear vulnerability reports

### AI and LLM Security

Focus on:
- Web application fundamentals
- API security
- Authentication and authorization
- Prompt injection
- Insecure output handling
- Sensitive information disclosure
- OWASP Top 10 for LLM Applications

**Important:** AI security is an additional specialization. You should first understand ordinary web applications and APIs before studying their AI-specific security risks.

## 12. Legal and Ethical Requirements

- Only test systems you own or have explicit permission to assess.
- Follow bug bounty program scopes and rules.
- Never access or disclose other people's private information.
- Avoid destructive testing.
- Do not perform denial-of-service testing unless explicitly authorized.
- Keep evidence limited to what is necessary.
- Report vulnerabilities responsibly.

## 13. Completion Checklist

Before moving to the next phase, make sure you can:

- [ ] Explain how a web application works.
- [ ] Understand HTTP requests and responses.
- [ ] Identify common HTTP methods and status codes.
- [ ] Explain cookies and sessions.
- [ ] Understand authentication and authorization.
- [ ] Explain the main OWASP vulnerability categories.
- [ ] Use Burp Suite to inspect requests in a lab.
- [ ] Understand basic API security.
- [ ] Explain how common web vulnerabilities are prevented.
- [ ] Complete beginner-level PortSwigger labs.
- [ ] Produce a basic web security assessment report.

## Next Phase

# 08 - Defensive Security and Blue Team
