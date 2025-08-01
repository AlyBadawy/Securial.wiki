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

To streamline the creation of new Rails apps with Securial ready out‑of‑the‑box, you can use the `securial new` command:

1. Install the gem (if not already installed):

   ```bash
   gem install securial
   ```

2. Create a new Rails app with Securial:

   ```bash
   securial new my_app
   # or API‑only with a specific database
   securial new my_api --api --database=postgresql
   ```

   This command wraps `rails new`, adds Securial to your Gemfile, installs dependencies and runs the installer.

3. Change into your new app and create the database:

   ```bash
   cd my_app
   bin/rails db:create
   bin/rails db:migrate
   ```

4. Start the server (`bin/rails s`) and visit `/securial/status`. A JSON response of `{ status: 'ok' }` confirms Securial is running.

## 🔧 Adding Securial to an existing Rails application:

1. Add Securial to your `Gemfile`:

   ```ruby
   gem 'securial', '~> 2.1.6'
   ```

   Run `bundle install`.

2. Run the installer:

   ```bash
   bin/rails generate securial:install
   ```

   This copies migrations, seeds a default admin role, creates an initializer (`config/initializers/securial.rb`) and sets up default JSON and mailer views.

3. Mount the engine in `config/routes.rb` (adjust the path to your liking):

   ```ruby
   Rails.application.routes.draw do
     mount Securial::Engine => '/securial'
     # … other routes …
   end
   ```

4. Run migrations (`bin/rails db:migrate`) and restart your server. Verify the `/securial/status` endpoint works.

---

## 📘 Next Steps

- Customize settings in the initializer
- Set up routes and permissions
- Review [Authentication](Authentication) and [User Management](User-Management)
- Learn how to use the [Securial::Identity Concern](Securial::Identity-concern)

---

Need help? Visit the [FAQ](FAQ) or open an [issue](https://github.com/AlyBadawy/Securial/issues).

---
