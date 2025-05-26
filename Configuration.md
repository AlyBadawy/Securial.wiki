# ⚙️ Configuration


### 1. Configure the Engine

You can configure Securial in the generated initializer:

```ruby
# config/initializers/securial.rb
Securial.configure do |config|
  config.log_to_file = true # Enable/disable logging to file
  config.log_to_stdout = false # Enable/disable logging to stdout
  config.log_file_level = :info # Set log level for file logging
  config.log_stdout_level = :info # Set log level for stdout logging

  config.admin_role = :admin # Set the role for admin users

  config.session_expiration_duration = 3.minutes # Set the session expiration duration
  config.session_secret = "secret" # Set the session secret
  config.session_algorithm = :hs256 # Set the session algorithm

  config.mailer_sender = "no-reply@example.com" # Set the mailer sender address

  # Set the password reset email subject
  config.password_reset_email_subject = "Securial: Password Reset Instructions" 
  ...
end
```