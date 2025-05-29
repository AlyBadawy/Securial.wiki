# ❓ Frequently Asked Questions (FAQ)

This page addresses common questions about using and configuring the **Securial** Rails engine.

---

### 💡 What is Securial?

Securial is a Rails engine that provides a complete, token-based authentication system with support for session management, role-based access, and password security out of the box.

---

### 🛠️ Does Securial work with any database engine?

Yes. Securial is database engine agnostic. It supports **PostgreSQL**, **MySQL**, **SQLite**, or any other ActiveRecord-compatible database.

---

### 🧩 How do I install Securial?

See the [Installation](./Installation) page for step-by-step instructions.

---

### ⚙️ Where do I configure Securial?

After installation, an initializer is created at:

```bash
config/initializers/securial.rb
```

This file allows you to configure logging, session handling, password policies, and more. See the [Configuration](./Configuration) page for details.

---

### 🗃️ How do I apply the database migrations?

When you install Securial, the migration files are **copied into your host app’s `db/migrate` directory**.

To apply the migrations:

```bash
bin/rails db:migrate
```

This sets up the necessary tables (users, roles, sessions, etc.) in your database.

---

### 🔐 How does authentication work?

Securial uses **JWT-based authentication** with session and refresh tokens. It supports configurable session expiration and renewal durations. See the [Authentication](./Authentication) page for more. details.

---

### 🔄 What happens when I change the session secret?

If you change the `session_secret` configuration value, **all existing session tokens will become invalid**. Users will need to re-authenticate.

---

### 👥 Can I define multiple admin roles?

Currently, the `admin_role` setting accepts **only one role**. You can create additional role-specific access controls within your application logic if needed.

---

### 📬 Does Securial handle password reset emails?

Yes. Securial supports password reset workflows out of the box, including:

- Email delivery using your configured mailer.
- Expiring reset tokens.
- Custom email subjects and token secrets.

See the [Authentication](./Authentication) and [Configuration](./Configuration) pages for more.

---

### 🚨 What happens if I misconfigure something?

Securial defines a set of **custom configuration errors**. If required values are missing or incorrect, it will raise meaningful exceptions (e.g., `ConfigSessionSecretError`). See the [Errors](./Errors) page for more.

---

### 🤝 How can I contribute?

We welcome contributions! Please open an issue or pull request on the [GitHub repository](../).

---

Have more questions? [Open an issue](../issues/new) or reach out through the repository!
