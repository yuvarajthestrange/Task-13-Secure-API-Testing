---

# 🔌 API Security Vulnerability Assessment Report

**Intern Name:** Yuvaraj
**Date:** February 7, 2026
**Task ID:** Task 13 – Secure API Testing & Authorization Validation
**Target:** `https://jsonplaceholder.typicode.com/users`
**Tools Used:** Postman v10

---

## 1. Executive Summary

This report provides a comprehensive security assessment of the **JSONPlaceholder REST API**, focusing on the identification of vulnerabilities mapped against the **OWASP API Security Top 10 (2023)**.

The primary objective was to evaluate authentication, authorization, and general API security mechanisms to ensure that sensitive data and functionality are adequately protected.

**Key Findings:**

* Critical weaknesses in **Authentication** and **Authorization** mechanisms.
* The API exposes **Personally Identifiable Information (PII)** without restriction.
* Data creation and deletion are possible without valid credentials.

> **Note:** While these behaviors are intentional in this mock API environment for educational purposes, they would be considered **Critical severity vulnerabilities** in a production system.

---

## 2. Technical Methodology

The assessment was performed using **manual HTTP request manipulation** via Postman, covering multiple attack vectors commonly used in API security testing:

1. **HTTP Verb Tampering:** Evaluating GET, POST, PUT, DELETE requests to identify access control weaknesses.
2. **ID Enumeration / Insecure Direct Object References (IDOR):** Testing access to other users’ data by changing resource identifiers.
3. **Header Manipulation:** Adding, removing, or modifying authentication headers to check enforcement of access controls.
4. **Input Fuzzing:** Sending unexpected or malformed JSON payloads to evaluate API validation and resilience.

All testing adhered to safe, non-destructive practices and focused on assessing the **security design** of the API rather than causing harm.

---

## 3. Vulnerability Findings (Mapped to OWASP API Security Top 10, 2023)

### 🔴 Finding 1: Broken Object Level Authorization (BOLA)

**OWASP Category:** API1:2023 – Broken Object Level Authorization
**Endpoint:** `GET /users/{id}`
**Description:**
The API exposes user objects using predictable IDs in the URL without verifying whether the requester is authorized to access the resource.

**Exploit Scenario:**

1. Attacker retrieves their own profile at `/users/1`.
2. Modifies the URL to `/users/5`.
3. Receives PII (Name, Email, Address, Geo-coordinates) of User 5 without authentication or authorization checks.

**Impact:**

* Unauthorized exposure of sensitive user data.
* Potential for identity theft or social engineering attacks.

---

### 🔴 Finding 2: Broken Authentication

**OWASP Category:** API2:2023 – Broken Authentication
**Endpoints:** `POST /users`, `GET /users`
**Description:**
The API allows unauthenticated access to endpoints that create and retrieve user data. It does not enforce API keys, OAuth tokens, or JWT validation.

**Exploit Scenario:**

* Created a new user `{"name": "Cyber Intern"}` without any credentials.
* Server responded with `201 Created`.
* Attempting with an invalid `Authorization: Bearer fake123` header was also accepted.

**Impact:**

* Anonymous users can manipulate, create, or access sensitive data.
* Represents a **critical risk** in production systems, enabling unauthorized operations.

---

### 🟠 Finding 3: Lack of Rate Limiting

**OWASP Category:** API4:2023 – Unrestricted Resource Consumption
**Description:**
The API does not impose any throttling or request rate limits, allowing repeated requests from a single IP without restriction.

**Impact:**

* Susceptible to Denial-of-Service (DoS) attacks.
* Vulnerable to automated scraping or brute-force attacks.

---

## 4. Test Execution Log

| Request Type | Endpoint URL | Payload / Header     | Response Code | Security Status                                              |
| :----------- | :----------- | :------------------- | :------------ | :----------------------------------------------------------- |
| **GET**      | `/users`     | None                 | 200 OK        | **Vulnerable.** Returns full user data without restrictions. |
| **GET**      | `/users/1`   | None                 | 200 OK        | **Vulnerable.** BOLA/IDOR allows access to other users’ PII. |
| **POST**     | `/users`     | `{"name": "Hacker"}` | 201 Created   | **Vulnerable.** Unauthenticated creation allowed.            |
| **DELETE**   | `/users/1`   | None                 | 200 OK        | **Vulnerable.** Deletion of resources without authorization. |

---

## 5. Artifacts

* **postman_evidence.png:** Screenshot demonstrating the successful unauthenticated POST request.
* All HTTP requests and responses logged in Postman collections for audit and review.

---

**Assessment Conclusion:**

The target API exhibits critical vulnerabilities in authentication and authorization, with secondary issues related to resource consumption. These findings highlight the importance of enforcing **strong access controls, authentication mechanisms, and rate limiting** in production APIs.

---
