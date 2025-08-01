# 🔐 Using `Securial::Identity` in the Host App

`Securial::Identity` is a Rails controller concern that provides authentication and session management to your application. Once included, it automatically handles:

- Verifying a valid JWT token
- Loading the `current_user`
- Enforcing authentication before actions
- Exposing helper methods for use in controllers and views

---

## 📦 What You Get

Once the concern is included:

- `before_action :authenticate_user!` runs by default
- `current_user` is available in controllers and views
- `skip_authentication!` helpers to allow access to public paths
- `authenticate_admin!` guards admin-only actions

---

## ✅ Getting Started

### 1. Automatic Inclusion (No Manual Setup Required)

The concern is auto-included in the ApplicationController of the host application. you don't need to manually include it.

---

### 2. Authentication in Actions

By default, all actions will require a valid JWT token. Tokens must be sent in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

---

### 3. Skip Authentication for Public Endpoints

Use `skip_authentication!` to allow access to unauthenticated routes:

```ruby
class PublicController < ApplicationController
  skip_authentication! only: [:index]

  def index
    render json: { message: "This route is public" }
  end
end
```

---

### 4. Restrict to Admins

```ruby
class Admin::DashboardController < ApplicationController
  before_action :authenticate_admin!

  def index
    # only admins get here
  end
end
```

`authenticate_admin!` will return a `403 Forbidden` response if the current user is not an admin.

> [!NOTE]
> Authentication is required to run on the actions where admin access is required.

> [!IMPORTANT]
> You can NOT hook an action with `before_action :authenticate_admin!, only: :admin_action` if you have already excluded this action from authentication with `skip_authentication! only: : admin_action`

---

## 🧪 Testing Tips

When writing specs, you will need to send the valid header for a user like this:

```ruby
before do
    signed_in_user = create(:securial_user)
    signed_in_session = create(:securial_session, user: signed_in_user)
    valid_token = Securial::AuthHelper.token_for(signed_in_session)
    valid_headers = { "Authorization" => "Bearer #{valid_token}", "User-Agent" => "Ruby/RSpec" }
end
```

Then you can test a controller action like:

```ruby
get "/a_valid_url", headers: valid_headers
```

Or skip authentication with:

```ruby
skip_authentication!
```

### 🧪 Testing

In request specs, create a session using `SessionCreator`, then encode it with `AuthEncoder.encode(session)` and include it in the `Authorization` header to simulate an authenticated request.

To test an admin role route, create the user like this:

```ruby
signed_in_user = create(:securial_user, :admin)
```

To test an invalid user session:

```ruby
invalid_headers = { "Authorization" => "Bearer bad_token" }
get "/a_valid_url", headers: invalid_headers
```
