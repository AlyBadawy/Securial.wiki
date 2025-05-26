# ❗ Custom Error Types

Securial defines custom error classes to handle various failure scenarios gracefully. These custom errors help you detect misconfigurations, authentication issues, or session problems with more clarity.

---

## 🛠️ Configuration Errors

📍 Defined in: `lib/securial/errors/config_errors.rb`

These errors are raised when invalid or missing configurations are detected in the `securial.rb` initializer.

| Error Class | Description |
|-------------|-------------|
| `Securial::ConfigErrors::ConfigAdminRoleError` | Raised if the `admin_role` configuration is missing or invalid|
| `Securial::ConfigErrors::ConfigSessionExpirationDurationError` | Raised if `session_expiration_duration` is not defined properly|
| `Securial::ConfigErrors::ConfigSessionAlgorithmError` | Raised when an unsupported or missing `session_algorithm` is provided|
| `Securial::ConfigErrors::ConfigSessionSecretError` | Raised if `session_secret` is not defined or is insecure|
| `Securial::ConfigErrors::ConfigMailerSenderError` | Raised if `mailer_sender` is not a valid email or is missing|
| `Securial::ConfigErrors::ConfigPasswordError` | Raised for issues related to password length, complexity, or missing values|

> 🔍 **Tip**: These errors often occur at boot time or when initializing Securial. Check your initializer file if you encounter one.

---

## 🔐 Session Errors

📍 Defined in: `lib/securial/errors/session_errors.rb`

These errors are raised during session validation and token handling.

| Error Class | Description |
|-------------|-------------|
| `Securial::SessionErrors::SessionRevokedError` | Raised when a session token has been explicitly revoked|
| `Securial::SessionErrors::SessionExpiredError` | Raised when the session token has expired based on configured duration|

> 🧠 **Note**: Each of these errors includes human-readable messages and symbolic error codes to support structured error handling in your controllers or API responses.

---

## 🧪 Handling Errors in Your Application

To gracefully handle Securial-specific errors, you can rescue from them in your controllers or globally in `ApplicationController`:

```ruby
rescue_from Securial::ConfigErrors::ConfigAdminRoleError, with: :handle_config_error

def handle_config_error(error)
  render json: { error: error.message }, status: :internal_server_error
end
```

---

For a full list of error classes and their details, refer to the source files under `lib/securial/errors`.
