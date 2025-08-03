# Welcome to the Securial Wiki

<img align="right" width="400" height="400" alt="Securial Logo"  src="https://github.com/user-attachments/assets/0950aba1-de3e-467d-a335-55f2fa47a8ac" />

**Securial** is a modular, mountable Rails engine that provides a robust and extensible authentication and authorization system for API-only and full-stack Rails applications.

Designed with modern app development in mind, Securial includes secure session management, JWT-based flows, and full support for API token authentication — all with clean, JSON-formatted responses.

---

### 🔐 Key Features

- 🔑 **JWT Authentication** — Secure stateless login for mobile and frontend clients
- 🔁 **Refresh Token Support**
- 🧩 **Modular architecture** — Use only what you need
- 📜 **Simple JSON APIs** — Easy to consume in SPAs or native apps
- 🔧 **Customizable scaffolds** with Jbuilder templates
- 📋 **Role and permission management**
- 🪪 **UUIDv7 primary keys** — Time-ordered, database-agnostic IDs

---

### 📚 Documentation Overview

Explore the modules and usage in more detail:

| Section                   | Description                                                                       |
| ------------------------- | --------------------------------------------------------------------------------- |
| **Installation**          | Learn how to install and set up Securial in a new or existing Rails app.          |
| **Configuration**         | Adjust settings like session expiration, mailer options and password policies.    |
| **Usage**                 | Explore the API endpoints for login, registration, profile management and more.   |
| **Authentication**        | Understand how sessions work and how to handle session tokens and refresh tokens. |
| **User Management**       | Manage users, roles and permissions through admin endpoints.                      |
| **Identity Concern**      | See how Securial hooks into your controllers to load the current user.            |
| **Customization**         | Customize JSON responses and email templates with your own views.                 |
| **Database & Migrations** | Learn about the engine’s migrations and UUID support.                             |
| **Errors**                | See the types of errors Securial can raise and how to handle them.                |
| **Testing & Development** | Tips for running tests and developing with the engine.                            |
| **Release Workflow**      | Understand the branching strategy for contributing to Securial.                   |
| **FAQ**                   | Answers to common questions about Securial.                                       |
| **Tips & Best Practices** | Helpful guidance for using Securial securely and effectively.                     |

---

### 🧠 When to Use Securial

Securial is ideal if you're:

- Building an API-only app and want secure JWT authentication
- Creating a hybrid (web + mobile) system with shared user logic
- Looking to replace Devise with something leaner and easier to extend
- Interested in mounting authentication as a plug-and-play engine

---

👉 Check the [Authentication](https://github.com/AlyBadawy/Securial/wiki/Authentication) and [Usage in Host App](https://github.com/AlyBadawy/Securial/wiki/Usage) pages to get started.

---
