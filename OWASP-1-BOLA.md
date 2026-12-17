# Chapter 02: OWASP API #1 – Broken Object Level Authorization (BOLA)

---

## 1. Overview & Core Definition

*   **Identifier:** OWASP API Security Top 10 — **API1:2019** & **API1:2023** (Ranked **#1** in both editions).
*   **Definition:** Broken Object Level Authorization (BOLA) occurs when an API endpoint accepts an object identifier from a client request and accesses/manipulates the corresponding object without validating whether the authenticated user actually owns or has permission to access that specific object.
*   **The Core Question:** 
    *   *Can User A access or manipulate User B's data?*
    *   *Can a user perform an unauthorized action on an object they do not own?*
*   **Why It Ranks #1:**
    *   It is the most prevalent, severe, and dangerous API flaw found in production.
    *   It leads directly to massive data leaks, unauthorized access, and financial/transactional fraud.
    *   It is **extremely difficult to detect at runtime** using traditional Web Application Firewalls (WAFs) because the incoming HTTP requests appear completely syntactically valid and originate from authenticated users.

> 💡 **Bug Bounty / Security Rule of Thumb:**
> $$\text{User A's Valid Token} + \text{User B's Object ID} = \text{Unauthorized Access (BOLA)}$$

---

## 2. Real-World Case Studies

### Case Study 1: The Coinbase Trading Engine Exploit (Financial BOLA)

<img width="897" height="584" alt="image" src="https://github.com/user-attachments/assets/bb34db42-8c92-4125-9a8f-6b3656e5df96" />


*   **Background:** A security researcher was exploring the Coinbase platform to identify potential business logic and authorization flaws.
*   **Methodology:**
    1. Registered a valid account, passed verification, and deposited legitimate funds.
    2. Exercised normal trading functions across the platform while intercepting background API calls with a web proxy.
    3. Analyzed the legitimate trade request payload:
       *   **Product ID:** The asset being transacted (e.g., selling Ethereum (`ETH-EUR`) on the European market).
       *   **Quantity & Price:** Defined order limits.
       *   **Source / Destination Account IDs:** Tied to the user's valid wallet.
*   **The Attacker Technique (Error-Message Probing):**
    *   Attackers intentionally submit malformed or illogical requests to trigger detailed backend error messages that leak implementation details.
    *   The researcher took the valid sell request, removed the `ETH-EUR` Product ID (which he owned), and replaced it with `BTC-USD` (Bitcoin on the US market, which he did **not** own).
*   **The Outcome:**
    *   The backend did **not** return an error.
    *   Instead, it processed the request and issued a trade confirmation: **$1,060 worth of Ethereum was settled as $43,000 worth of Bitcoin.**
    *   The researcher immediately halted testing, alerted Coinbase leadership via X (formerly Twitter) regarding a "market-nuking" vulnerability, and the CEO responded directly. Coinbase halted trading on that market and patched the flaw within ~24 hours.
*   **The Root Cause:**
    *   Coinbase disclosed that the flaw was a **"missing logic validation check"** in their Brokerage API endpoint.
    *   The endpoint verified that the user had an active session, checked the price, and validated the quantity, but **failed to validate whether the transacting user owned the asset object referenced by the `product_id` parameter**. The API simply assumed the user owned whatever asset ID was supplied in the request body.
*   **Key Lesson:** **The UI is not a security boundary.** The web and mobile user interfaces never offered an option to sell unowned Bitcoin. However, when the researcher bypassed the UI and altered the raw API payload directly, the backend accepted it because it lacked server-side authorization checks.

---

### Case Study 2: The Peloton 4-Million User Leak (AuthN vs. AuthZ)

<img width="893" height="586" alt="image" src="https://github.com/user-attachments/assets/430d66bb-4276-4f6c-8408-be6e600690ce" />


*   **Background:** A researcher investigated Peloton’s connected fitness APIs and identified multiple unauthenticated endpoints exposing user data.
*   **Initial Flaw:** An unauthenticated API endpoint allowed completely anonymous users to query and dump the entire database of **4 million user records**.
*   **The Flawed "Fix" by Peloton:**
    *   Peloton responded by requiring authentication on the vulnerable API endpoint.
    *   Anonymous queries were blocked: users now had to supply valid login credentials (a session token) to query the endpoint.
*   **The Residual Vulnerability:**
    *   Anyone could still create a free, standard Peloton account, authenticate, and use their new credentials to query the endpoint.
    *   Once authenticated, the endpoint still allowed that single user to query and access all 4 million other user profiles in the database.
*   **The Fundamental Lesson: Authentication (AuthN) vs. Authorization (AuthZ):**

```text
┌─────────────────────────────────────────────────────────────┐
│                     AUTHENTICATION (AuthN)                  │
│                    "Who are you?"                           │
│  - Verifies identity (e.g., username, password, MFA, token).│
│  - Peloton's Fix: "Yes, Dan is a valid, logged-in user."    │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                     AUTHORIZATION (AuthZ)                   │
│               "What are you allowed to do?"                 │
│  - Validates permissions on a specific object/resource.     │
│  - Peloton's Failure: "Can Dan access Bob's private data?"  │
└─────────────────────────────────────────────────────────────┘
```

> **Takeaway:** Authentication validates identity; Authorization validates resource permissions. Resolving AuthN does not fix a BOLA vulnerability.

---

## 3. Technical Breakdown & Testing Methodology

<img width="618" height="394" alt="image" src="https://github.com/user-attachments/assets/9f9f4ac2-2aed-4525-82c6-daaf5c6dc4aa" />


### Simple Example
*   **Alice's User ID:** `101`
*   **Bob's User ID:** `102`
*   Alice performs a legitimate profile lookup:
    ```http
    GET /api/users/101 HTTP/1.1
    Host: target.com
    Authorization: Bearer <Alice_JWT_Token>
    ```
*   Alice intercepts the request and changes the URI identifier to Bob's ID:
    ```http
    GET /api/users/102 HTTP/1.1
    Host: target.com
    Authorization: Bearer <Alice_JWT_Token>
    ```
*   **Result:** If the API responds with `200 OK` and returns Bob's private profile details, BOLA is confirmed.

---

### Step-by-Step BOLA Testing Procedure (Burp Suite)

1. **Setup Accounts:** Create two distinct user accounts with identical privilege tiers (e.g., User A: `Alice`, User B: `Bob`).
2. **Traffic Capture:** Log in as `Alice` and intercept legitimate API requests using a proxy (e.g., Burp Suite).
3. **Identify Object IDs:** Identify parameters that reference objects/resources in the URL path, query strings, or JSON request body (e.g., `user_id`, `account_id`, `order_id`, `doc_id`).
4. **Identify Target IDs:** Log in as `Bob` in a separate private container/browser and extract his corresponding object IDs.
5. **Parameter Substitution:** In Burp Repeater, take an authenticated request generated by `Alice` and replace her object ID with `Bob`'s object ID.
6. **Maintain Session Context:** Keep `Alice`'s authentication headers/tokens completely unchanged.
7. **Execute Request:** Transmit the manipulated HTTP request via Burp Repeater.
8. **Evaluate Response:** Determine whether `Alice`'s token allowed her to read, update, or delete `Bob`'s object.

---

### How to Formally Prove BOLA

To prove an exploit is a true BOLA vulnerability, three distinct conditions must be verified:

1. **User A is authenticated:** The request uses a valid, low-privilege session token belonging to User A.
2. **The object belongs to User B:** The object ID referenced in the request is strictly owned by User B.
3. **User A accesses or modifies the object:** The server processes the request without permission checks.

> ⚠️ **Critical Rule:** A `200 OK` status code alone **does not** prove BOLA. 
> *   The endpoint might return `200 OK` with a generic message (e.g., `{"status": "success", "data": null}`).
> *   The endpoint might return public, unclassified data.
> *   You must prove that private, sensitive, or unauthorized data belonging to User B was returned or modified.

---

## 4. Remediation & Prevention Strategies

### 1. Server-Side Object-Level Authorization
Every controller or database query must validate that the currently authenticated user owns the requested record.

*   ❌ **Vulnerable Query (Relies solely on input parameter):**
    ```sql
    SELECT * FROM orders 
    WHERE id = 2002;
    ```
    *Flaw: Any user requesting order `2002` will receive it.*

*   ✅ **Secure Query (Enforces session context ownership):**
    ```sql
    SELECT * FROM orders 
    WHERE id = 2002 
      AND user_id = 101;
    ```
    *Fix: The database ensures the order belongs to the currently logged-in user (`user_id = 101`).*

---

### 2. Architectural Best Practices

*   **Shift Left (Design-Phase Security):**
    *   Bring security into whiteboard architecture sessions before writing code.
    *   Map which data objects each API will touch.
    *   Design explicit controls to prevent cross-account data contamination.
*   **Enforce Access Control Frameworks:** Implement centralized Role-Based Access Control (**RBAC**) or Attribute-Based Access Control (**ABAC**) engines.
*   **Continuous Authorization Checks:** Validate access permissions on **every single request**, including nested objects and child resources.
*   **Automated Security Testing:** Integrate automated tools in the CI/CD pipeline that specifically simulate cross-tenant/cross-user requests.
*   **Audit Logging:** Log all access attempts where an authenticated user attempts to access an object ID not associated with their session.

---

### 3. The UUID Misconception

> ⚠️ **Common Trap:** Replacing sequential integers (`/orders/1`, `/orders/2`) with randomly generated UUIDs (`/orders/a3f89b2c-...`) **does NOT fix BOLA**.
> 
> *   UUIDs only provide **obscurity**, not security.
> *   UUIDs can be leaked through browser history, referrer headers, API responses, or shoulder surfing.
> *   If an attacker acquires a victim's UUID and the server fails to validate ownership, the endpoint remains fully exploitable.

---

### 4. Why WAFs Cannot Prevent BOLA
*   Traditional Web Application Firewalls inspect traffic for signatures like SQL injection (`' OR 1=1`), Cross-Site Scripting (`<script>`), or malformed protocol requests.
*   A BOLA attack consists of a valid user sending a standard HTTP request with clean data (e.g., a simple integer change: `101` $\rightarrow$ `102`).
*   Because the request contains no malicious syntax, WAFs and runtime signature filters pass the request through to the backend. BOLA must be solved directly in application business logic.

---

## 5. Technology Stack Scope

BOLA is an architectural and logical flaw, not a language bug. It manifests identically across all backend frameworks:

*   **Python:** Flask, Django, FastAPI
*   **Java:** Spring Boot, Jakarta EE
*   **PHP:** Laravel, Symfony
*   **JavaScript / TypeScript:** Express.js, Nest.js, Fastify
*   **C#:** ASP.NET Core
*   **Go:** Gin, Fiber, Echo

---

## 6. Distinguishing Between Related API Vulnerabilities

| Vulnerability | OWASP Classification | Definition / Scope |
| :--- | :--- | :--- |
| **BOLA** | **API1:2023** | Accessing or modifying another user's **data/object** (e.g., viewing Bob's receipt). |
| **BOPLA** | **API3:2023** | Accessing or modifying unauthorized **object properties** (e.g., modifying `is_admin: true` on your own object). |
| **BFLA** | **API5:2023** | Accessing unauthorized **administrative functions/endpoints** (e.g., a normal user calling `/api/admin/delete_user`). |

---

## 7. Key Takeaways for ACP Revision

1. **BOLA is #1** on both the 2019 and 2023 OWASP API Security Top 10.
2. **Root Cause:** Missing or incorrect server-side authorization checks comparing user identity to object ownership.
3. **UI vs. API:** UI restrictions mean nothing; attackers hit APIs directly and modify object identifiers.
4. **AuthN != AuthZ:** Authenticating a user does not mean they are authorized to touch any requested resource.
5. **UUIDs != Protection:** Obscuring IDs with GUIDs/UUIDs does not replace proper access control validation.
6. **Remediation:** Enforce server-side ownership checks (`WHERE id = ? AND user_id = session.user_id`) on every data transaction.
