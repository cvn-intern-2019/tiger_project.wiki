# Specification
## Prototype
![loginpage](https://i.imgur.com/CQh7N1e.jpg)
## Summary
This is the first page when user in website. User need to enter username or email and password then press Enter or click on Login button to login to the site. 

Besides, user can access to register page to register account and redirect to access password page by click "Forgot password?".
### Item descriptions
- Item-1: Login errors notify text.
- Item-2: Username input field.
- Item-3: Password input field.
- Item-4: Login button.
- Item-5: Link access to regain password page.
- Item-6: Register button.
### Operations
- When user access this page:
  - If user has not logged in yet, this page will be shown.
  - If user has logged in, user will be redirected to Lounge page.
- Item-1: when user has a fail login, item-1 will be shown to prompt user check to the login information.
- Item-4: When user click on, login information will be sent for authentication.
  - If username and password matched, user will be redirected to Lounge page.
  - If username and password mismatched, user will be ask to re-check and enter correct login information.
  - If user provide only 1 of 2 field or nothing, user will be prompted to add missing fields. 

  ![notify](https://i.imgur.com/ihp998g.png)
- Item-5: When user click on, user will be redirected to Regain password page.
- Item-6: When user click on, user will be redirected to Register page.

# Internal specification
## Schema, data
Updating...
## Parameters of request:
### List
- POST /login

| Change type | Parameters | Value | Note |
|---|---|---|---|
| Add | _token | String | Hidden CSRF token | 
| Add | username | String | Username of user |
| Add | password | String | Password of user |

# Restriction
None.

# Checklist

| Username | Password | Expectation response |
|---|---|---|
| _Empty_ | _Empty_ | Ask user to fill | 
| _Empty_ | Any | Ask user to fill |
| Any | _Empty_ | Ask user to fill |
| **Invalid** | Any | `Login` page with wrong format notification |
| Any | **Invalid** | `Login` page with wrong format notification |
| **Valid/Semi-valid** | **Mismatch** | `Login` page with mismatch notification |
| **Valid** | **Match** | Redirect to `Lounge page` |
