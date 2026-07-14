# Fundamentals of APIs (Application Programming Interfaces)

---

## Overview

- **What it is:** API stands for **Application Programming Interface**. It is a set of rules and protocols that allows different software applications to communicate with each other.
- **Why it exists:** Before APIs, software systems were isolated. If an application needed a feature (like processing a credit card), developers had to build it from scratch. APIs exist to allow systems to share data and functionality easily and securely.
- **What problem it solves:** It solves the problem of **integration and interoperability**. It allows a mobile app (like an Uber app) to talk to a mapping service (like Google Maps) without needing to hold all the map data on your phone.

---

## The 3-Level Explanation

### Beginner (The Restaurant Analogy)
Imagine you are at a restaurant. You (the **Client**) are sitting at a table with a menu. The kitchen (the **Server/System**) fulfills your order. But how do you get your order to the kitchen? You need a waiter. The waiter is the **API**. You give your order (the **Request**) to the waiter, the waiter takes it to the kitchen, and then brings your food (the **Response**) back to you.

### Intermediate (The Technical View)
An API is a defined interface that allows independent software systems to exchange data over a network, typically using HTTP/HTTPS. It dictates the types of requests that can be made, how to make them, the data formats that should be used (like JSON or XML), and the conventions to follow. 

### Advanced (The Industry Architecture View)
In modern system architecture, APIs act as the crucial abstraction layer decoupling frontend interfaces (mobile, web, IoT) from backend microservices and databases. They enable modular development, CI/CD workflows, and business-to-business (B2B) integrations. By exposing specific endpoints, organizations can monetize their data and services while hiding complex internal backend logic.

---

## Core Concepts

- **Client:** The application making the request (e.g., your web browser, a mobile app, or another server).
- **Server:** The computer system that receives the request, processes it, and holds the data or business logic.
- **Endpoint:** A specific URL where an API can be accessed (e.g., `https://api.weather.com/v1/current`).
- **Request:** The message sent by the client asking for data or an action to be performed.
- **Response:** The answer sent back by the server, containing the requested data or a status message.
- **Payload:** The actual data transmitted in the request or response body (usually formatted as JSON).

---

## How It Works

Here is the step-by-step workflow of a standard API call:

1. **Client Action:** The user clicks a button (e.g., "Check Weather") on their mobile app.
2. **API Request Creation:** The mobile app formats an HTTP request containing the necessary parameters (like the user's city) and sends it to the API endpoint over the internet.
3. **Gateway / Server Reception:** The API Gateway or server receives the request.
4. **Processing:** The backend application reads the request, checks if the client is allowed to ask for this data (Authentication/Authorization), and queries the database.
5. **Database Retrieval:** The database sends the raw weather data back to the backend application.
6. **API Response Creation:** The server formats the data into a standardized format (like JSON).
7. **Client Reception:** The API sends the HTTP response back to the mobile app.
8. **UI Rendering:** The mobile app parses the JSON data and displays the sunny icon on your screen.

---

## Architecture Flow

```text
  [Client] (Web/Mobile App)
     │
     ▼  (HTTP Request)
     │
[API Gateway] (Routes request & checks security)
     │
     ▼
[Backend Server] (Business Logic)
     │
     ▼  (SQL/NoSQL Query)
     │
  [Database] (Retrieves Data)
     │
     ▼  (Data returned)
     │
[Backend Server] (Formats into JSON)
     │
     ▼  (HTTP Response)
     │
  [Client] (Displays data to user)
```

---

## Real World Examples

1. **E-commerce (Payment Gateways):** 
   When you buy something online, the store doesn't process your credit card. They use an API (like **Stripe** or **PayPal**). The store securely sends your card details via an API request to Stripe; Stripe processes the payment with the bank and sends an API response back saying "Success" or "Declined."
2. **Travel Aggregators (Expedia / Skyscanner):** 
   Skyscanner doesn't own any airplanes. When you search for a flight, Skyscanner makes hundreds of simultaneous API calls to different airlines (Delta, United, Emirates) asking for their current prices, and then aggregates the responses on your screen.
3. **Social Media Logins:** 
   When an app asks you to "Log in with Google" or "Log in with Facebook," it is using the Google/Facebook OAuth API to verify your identity without ever seeing your password.

---

## Security Perspective ⚠️

- **Why attackers target APIs:** Unlike a traditional web page that sends HTML to a browser, an API sends raw data (JSON/XML). APIs interact directly with databases and core business logic. If an attacker can figure out how the API works, they bypass the entire user interface and talk directly to the brain of the application.
- **Common Mistake:** Developers often assume that if a button is hidden on the mobile app, the user cannot access the feature. However, attackers can easily discover and manipulate the underlying API directly using tools like Postman or Burp Suite.
- **Impact:** Poorly secured APIs lead to massive data breaches, unauthorized financial transactions, and complete system compromise.

---

## Exam Notes for ACP 🎓

- **Understand the Shift:** The ACP exam heavily emphasizes that **APIs expand the attack surface**. In the past, security focused on firewalls and web applications (HTML). Today, security must focus on API endpoints.
- **UI vs. API:** Remember that API security is entirely independent of the UI. A secure frontend means nothing if the underlying API is vulnerable.
- **Data Exposure:** APIs are designed to share data, which intrinsically makes them a risk if not strictly controlled.

---

## Interview Notes

**If an interviewer asks: "What is an API and why do we use them?"**

**Your Answer:**
*"An API, or Application Programming Interface, is a set of rules and protocols that allows different software systems to communicate. We use them because they enable decoupling, scalability, and integration. Instead of building monolithic applications where every feature is built from scratch, developers can use APIs to connect microservices, integrate third-party tools like payment gateways, and allow multiple frontends—like iOS, Android, and Web—to share the same backend data."*

---

## Quick Revision

- **API:** Application Programming Interface.
- **Role:** Messenger between client and server.
- **Language:** Usually communicates via HTTP using JSON or XML.
- **Advantage:** Reusability, automation, and third-party integration.
- **Security Risk:** Direct pipeline to the database; bypasses frontend UI controls.

---

## Flashcards

**Q: What does API stand for?**
A: Application Programming Interface.

**Q: What is an API Endpoint?**
A: A specific URL where an API can be accessed to retrieve or modify data.

**Q: Why are APIs attractive targets for attackers?**
A: Because they bypass the graphical user interface (GUI) and provide a direct programmable interface to backend business logic and databases.

**Q: What is a Payload in the context of APIs?**
A: The actual data transmitted in an API Request or Response body, typically formatted as JSON.

---

## Things to Remember

1. APIs allow disparate systems to talk to each other.
2. The client makes a **Request**, the server returns a **Response**.
3. Modern APIs primarily use HTTP and JSON.
4. APIs separate the frontend (UI) from the backend (logic/data).
5. Securing the user interface does **not** secure the API.

---
