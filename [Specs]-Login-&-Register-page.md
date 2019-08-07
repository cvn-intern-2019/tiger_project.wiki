# Specification
## Login
### Prototype
![image](https://user-images.githubusercontent.com/43347998/61618986-28248800-ac98-11e9-9285-71dba2e17ed8.png)
### Summary
This is the first page when user in website. User need to enter username and password then press Enter or click on Login button to login to the site. 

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
  - If user provide data, user will be prompted like this.  

![image](https://user-images.githubusercontent.com/43347998/61619033-425e6600-ac98-11e9-81f5-fda3578fc83f.png)

- Item-5: When user click on, user will be redirected to Regain password page.
- Item-6: When user click on, user will be redirected to Register page.
### Schema, data
- Users
### Parameters of request:
- List
  - POST /login

| Change type | Parameters | Value | Note |
|---|---|---|---|
| Add | username | String | Username of user |
| Add | password | String | Password of user |

## Register
![image](https://user-images.githubusercontent.com/43347998/61687133-caea0e80-ad4b-11e9-887c-3174c2eb6e16.png)
### Summary
This is the page (just change the form) when user click Register button. User need to enter username, password and confirm password then press Enter or click on Register button to register account. User can back to login page by click "Login" link.
### Item descriptions
- Item-1: Register errors notify text.
- Item-2: Username input field.
- Item-3: Password input field.
- Item-4: Confirm password input field.
- Item-5: Register button.
- Item-6: Link access to register page.
### Operations
- When user access this page:
  - If the user successfully registered, user will be redirected to login page.
- Item-1: when user has a fail register, item-1 will be shown to prompt user check to the register information.
- Item-6: When user click on, register information will be sent to server (use Ajax).
  - If username or email isn't existed and password matched with confirm password, user will be redirected to login page.
  - If username or email already exists or password not matched with confirm password, user will be ask to re-check and enter correct register information.
  - If user provide data, user will be prompted like this. 

![image](https://user-images.githubusercontent.com/43347998/61687160-e2c19280-ad4b-11e9-9840-a08d71d684e3.png)

- Item-7: When user click on, user will be redirected to login form.
### Schema, data
- Users
### Parameters of request:
- List
  - POST /register

| Change type | Parameters | Value | Note |
|---|---|---|---|
| Add | username | String | Username of user |
| Add | email | String | Email of user
| Add | password | String | Password of user |
| Add | confirmPassword | String | Confirm password of user |

# Restriction
## Login
Updating...
## Register
Updating...

# Checklist
## Login
| Username | Password | Expectation response |
|---|---|---|
| _Empty_ | _Empty_ | Ask user to fill | 
| _Empty_ | Any | Ask user to fill |
| Any | _Empty_ | Ask user to fill |
| **Invalid** | Any | `Login` page with `not exist account` notification |
| Any | **Invalid** | `Login` page with `not exist account` notification |
| **Valid** | **Mismatch** | `Login` page with mismatch notification |
| **Valid** | **Match** | Redirect to `Lounge page` |
## Register
| Username | Email | Password | Confirm password | Captcha | Expectation response |
|---|---|---|---|---|---|
| _Empty_ | _Empty_ | _Empty_| _Empty_ |Empty| `Register` form with `No catcha token in request. Please refresh the page.` notification | 
| Any| Any | Any | Any |Invalid | `Register` form with `Captcha is invalid. Please refresh page.` notification |
| _Empty_ | Any | Any | Any | Any | `Register` form with `invalid username` notification |
| Any | _Empty_ | Any | Any | Any |`Register` form with `invalid email` notification |
| Any | Any | _Empty_ | Any | Any |`Register` form with `invalid password` notification |
| Any | Any | Any | _Empty_ | Any |`Register` form with `invalid password` notification |
| **Invalid** | Any | Any | Any | Any |`Register` form with wrong format notification |
| Any | **Invalid** | Any | Any | Any |`Register` form with wrong format notification |
| Any | Any | **Invalid** | Any | Any |`Register` form with wrong format notification |
| Any | Any | Any | **Invalid** | Any |`Register` form with wrong format notification |
| **Valid** | **Valid** | **Valid** | **Mismatch** | Any |`Register` page with mismatch notification |
| **Valid** | **Valid** | **Match** | **Match** | Any |`Register` form with `successful` notification |