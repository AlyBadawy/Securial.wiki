# 💡 Tips & Best Practices

* Mount Securial at a descriptive path (e.g., `/auth`) to clarify its purpose.
* Keep your `session_secret` and other secrets in environment variables rather than hard‑coding them.
* Use secure, HTTP‑only cookies to store refresh tokens and avoid exposing them to JavaScript.
* Write request specs to cover custom controllers and ensure you aren’t accidentally leaking sensitive data.
