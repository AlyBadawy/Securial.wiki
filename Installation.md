# 📦 Installation

Welcome to **Securial**! This guide will walk you through installing and setting up the engine in your Rails application.

---

## ✅ Requirements

- **Ruby** 3.4.1 or higher
- **Rails** 8.0 or higher (API-only or full-stack)
- Works with **PostgreSQL**, **MySQL**, or **SQLite**

> No special UUID extensions are needed – Securial handles UUIDv7 as string-based IDs internally.

---

## 🧩 Step 1: Add the Gem

Add Securial to your application's `Gemfile`:

```ruby
gem "securial"
```

Then install the gem:

```bash
bundle install
```

---

## ⚙️ Step 2: Run the Installer

Run the install generator:

```bash
rails generate securial:install
```

This will:

- Create an initializer at `config/initializers/securial.rb`
- Copy all required migration files to your app
- Set up the Securial log file at `log/securial.log`
- Automatically include `Securial::Identity` in your `ApplicationController`

---

## 🛠 What You Get

After running the installer, your app will include:

- A namespaced, mountable engine (default path: `/securial`)
- A powerful authentication system using JWT, sessions, and tokens
- Configurable logging, session settings, role management, and mailer options

> Learn more about customization in the [Configuration](Configuration) page.

---

## 🗄️ Step 3: Run Migrations

Run your database migrations:

```bash
rails db:migrate
```

Securial uses **UUIDv7** primary keys, stored as **strings** for maximum compatibility.

---

## 🧪 Step 4: Verify Installation

Start your Rails server:

```bash
rails server
```

Test the engine by visiting:

```
GET /securial/status
```

A successful JSON response means Securial is ready to go.

---

## 📘 Next Steps

- Customize settings in the initializer
- Set up routes and permissions
- Review [Authentication](Authentication) and [User Management](User-Management)
- Learn how to use the [Securial::Identity Concern](Securial::Identity-concern)

---

Need help? Visit the [FAQ](FAQ) or open an [issue](https://github.com/AlyBadawy/Securial/issues).

---
