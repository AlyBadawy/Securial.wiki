# 📦 Installation

Welcome to **Securial**! This guide will walk you through installing and setting up the engine in your Rails application.

---

## ✅ Requirements

- **Ruby** 3.4.1 or higher  
- **Rails** 8.0 or higher (API-only or full-stack)  
- Compatible with **PostgreSQL**, **MySQL**, or **SQLite**

> [!NOTE]
>
> No special UUID extensions are needed – Securial handles UUIDv7 as string-based IDs internally.

---

## 🚀 Creating a new Rails application with Securial Pre-Installed

To streamline the creation of new Rails apps with Securial ready out-of-the-box, you can use the securial new command.

Example usage:
```bash
$ gem install securial
$ securial new myapp
```

You can also pass rails parameters to Securial like:
```bash
$ securial new myapp --api --database=postgresql
```

This will:

- Create a new Rails app named myapp with the given Rails options (--api, --database=postgresql, etc.)
- Add gem "securial" to the new app's Gemfile
- Run `bundle install` inside the new app directory
- Run the `securial:install` generator to set up Securial files and configurations
- Run database migrations
- Mount Securial automatically in the app

This command simplifies bootstrapping new Rails projects that require authentication and access control powered by Securial.

## 🔧 Adding Securial to an existing Rails application:

### 🧩 Step 1: Add the Gem

Add Securial to your application's `Gemfile`:

```ruby
gem "securial"
```

Then install the gem:

```bash
bundle install
```

---

### ⚙️ Step 2: Run the Installer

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

### 🔀 Step 3: Mount the Engine

Open your `config/routes.rb` file and add the following inside the block:

```ruby
Rails.application.routes.draw do
  mount Securial::Engine => "/securial"
end
```

This mounts the Securial engine at `/securial`.

---

### 🗄️ Step 4: Run Migrations

Run your database migrations:

```bash
rails db:migrate
```

Securial uses **UUIDv7** primary keys, stored as **strings** for maximum compatibility. Read about UUIDv7 in [[Database]]

---

### 🧪 Step 5: Verify Installation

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
