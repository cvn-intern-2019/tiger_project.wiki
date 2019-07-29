# Specification

# View profile
![image](https://user-images.githubusercontent.com/51875768/62025702-282a0800-b203-11e9-8e1e-02f8a78ebda2.png)
## Summary
When a logged in user accesses url '/profile', server will get id from request session. Then searching for information from database and render the page.It contains basic personal infomation

In this screen, you can view you register information. For user's security, password will be hidden.

**Item descriptions**

* Item 1 : User's account(dropdown button)
* Item 2 : Personal profile button
* Item 3 : Logout button
* Item 4 : Avatar
* Item 5 : Button change avatar
* Item 6 : Field username
* Item 7 : Tab profile
* Item 8 : Field fullname
* Item 9 : Field birthday
* Item 10 : Field gender
* Item 11 : Field phone
* Item 12 : Field email

**Operations**

* Item 1 : A dropdown will be shown(item 2,3)
* Item 2 : User profile page will be shown
* Item 3 : User will be logout, login page will be shown
* Item 5 : Click button change avatar to choose another images 

## Internal specification
### Schema, data
**Schema**

“Users” collection

**Data**

Operations on “Users” collection
FindById(user_id)

### Parameters of request

GET /profile


# Edit profile
![image](https://user-images.githubusercontent.com/51875768/62026114-3cbad000-b204-11e9-9e45-dac0409be5a2.png)

### Summary
This is screen for logged in users edit their own profile. This screen is showed when user click on Edit tab from User page("/user/")

**Item description**

* Item 13. Edit tab button
* Item 14. Error panel ( only appear when server response error)
* Item 15. Fullname input.
* Item 16. Phone number input
* Item 17. Birthday input
* Item 18. Gender radio button
* Item 19. Submit change button
* Item 20. Reset button

**Operations**

* When user change any input(15,16,17,18)
  * Phone: must contains number only. If not, browser will announce error 
  * Birthday: is a date
  * Fullname: required. If not browser will announce error by itself.
  * Gender: true or false
* When user click on Item 19,if there is no errors, all inputs  will be submit. 
  * If there is any error new info, redirect back with errors.
  * If the update process is successful, you will be redirect to ‘/profile’.
* When user click on Item 20, any changes will be discard
## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

### Parameters of request

POST /user/edit

| Change Type | Parameters | Value | Note |
|-------------|----------------|--------|------|
| Update | csrfToken | String | Token prevent CSRF attack |
| Update | fullname | String | Fullname of user |
| Update | gender | Boolean | Gender of user (male: true, female: false) |
| Update | email| String | Email of user | 
| Update | phone | String | Phone number of user | 
| Update | birthday | Date | Day of birth of user |

## Check list

| CSRF Token | Fullname | Gender | Email | Phone | Birthday | Expect |
|-----|-----|-----|-----|-----|-----|-----|
| _Empty_/**Invalid** | Any | Any | Any | Any | Any | `Profile` page with `Edit` tab and invalid session notify |
| **Valid**| _Empty_ | _Empty_ | _Empty_ | _Empty_ | _Empty_ | `Profile` page with `Edit` tab and error (fullname field) notify |                                                                     	
| **Valid**| _Empty_/**Invalid** | Any | Any | Any | Any | `Profile` page with `Edit` tab and error (fullname field) notify |
| **Valid**| Any | _Empty_/**Invalid** | Any | Any | Any | `Profile` page with `Edit` tab and error (gender field) notify |
| **Valid**| Any | Any | _Empty_/**Invalid** | Any | Any | `Profile` page with `Edit` tab and error (email field) notify |
| **Valid**| Any | Any | Any | _Empty_/**Invalid** | Any | `Profile` page with `Edit` tab and error (phone field) notify |
| **Valid**| Any | Any | Any | Any |  _Empty_/**Invalid** | `Profile` page with `Edit` tab and error (birthday field) notify |
| **Valid**| **Valid** | **Valid** | **Valid** | **Valid** | **Valid** | `Profile` page with `Profile` tab |

# Edit profile
![image](https://user-images.githubusercontent.com/23550412/62025079-455dd700-b201-11e9-8560-84de4195b468.png)

### Summary
This is screen for logged in user to change their own password.

**Item description**

* Item: Change Password tab
* Item: Errors panel.
* Item: Current password input


**Operations**

* When user change any input(19,20,21,,22)
  * Phone: must contains number only. If not, browser will announce error 
  * Birthday: is a date
  * Fullname: required. If not browser will announce error by itself.
  * Gender: true or false
* When user click on Item 23,if there is no errors, all inputs  will be submit. 
  * If there is any error new info, redirect back with errors.
  * If the update process is successful, you will be redirect to ‘/profile’.
* When user click on Item 24, any changes will be discard
## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

### Parameters of request

POST /user/edit

| Change Type | Parameters | Value | Note |
|-------------|----------------|--------|------|
| Update | csrfToken | String | Token prevent CSRF attack |
| Update | fullname | String | Fullname of user |
| Update | gender | Boolean | Gender of user (male: true, female: false) |
| Update | email| String | Email of user | 
| Update | phone | String | Phone number of user | 
| Update | birthday | Date | Day of birth of user |

## Check list

| CSRF Token | Fullname | Gender | Email | Phone | Birthday | Expect |
|-----|-----|-----|-----|-----|-----|-----|
| _Empty_/**Invalid** | Any | Any | Any | Any | Any | `Profile` page with `Edit` tab and invalid session notify |
| **Valid**| _Empty_ | _Empty_ | _Empty_ | _Empty_ | _Empty_ | `Profile` page with `Edit` tab and error (fullname field) notify |                                                                     	
| **Valid**| _Empty_/**Invalid** | Any | Any | Any | Any | `Profile` page with `Edit` tab and error (fullname field) notify |
| **Valid**| Any | _Empty_/**Invalid** | Any | Any | Any | `Profile` page with `Edit` tab and error (gender field) notify |
| **Valid**| Any | Any | _Empty_/**Invalid** | Any | Any | `Profile` page with `Edit` tab and error (email field) notify |
| **Valid**| Any | Any | Any | _Empty_/**Invalid** | Any | `Profile` page with `Edit` tab and error (phone field) notify |
| **Valid**| Any | Any | Any | Any |  _Empty_/**Invalid** | `Profile` page with `Edit` tab and error (birthday field) notify |
| **Valid**| **Valid** | **Valid** | **Valid** | **Valid** | **Valid** | `Profile` page with `Profile` tab |

# Change password
![image](https://user-images.githubusercontent.com/23550412/62026914-8f958700-b206-11e9-9f9f-1d1b6f948167.png)

### Summary
This is screen for logged in user to change their own password.

**Item description**

* Item 22: Change Password tab
* Item 23: Errors panel.
* Item 24: Current password input
* Item 25: New password input
* Item 26: Confirm password input
* Item 27: Save password button
* Item 28: Reset password button

**Operations**

* When user change any input(24,25,26)
  * Current password: must match with password saved in the database.
  * New password: number of characters in password must between 5 and 20 characters.
  * Confirm password: must match with new password.
* When user click on Item 27
  * If there is no errors, new password will be saved and redirect to /user
  * If there is any erro, send back error contents to browser and update Item 23.
* When user click on Item 28, any changes will be discard
## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

## Internal specification

### Schema, data

- **Schema:** Users

- **Data:** Input of user

### Parameters of request

POST /user/password/update

| Change Type | Parameters | Value | Note |
|-------------|----------------|--------|------|
| Update | csrfToken | String | Token prevent CSRF attack |
| Update| currentpassword| String | Current password |
| Add| | newpassword| String | New password |
| Add| | confirmpassword| String | Comfirm new password |

## Check list

| csrfToken | Current password | New password | Confirm password | Expected |
|-----------|------------------|--------------|------------------|----------|
| match| match| valid| match | Save database and redirect to /profile |
| Mismatch  | any | any | any | Generate error: "Session is invalid" |
| any | mismatch | any | any | Generate eror: "The current password is wrong!"|
| any | any | invalid | any | Generate eror: "Number of characters in passwords must between 5 and 20"|
| any | any | any| mismatch | Generate eror: "Your new password and comfirm password mismatch!"|
| any | any | match with current password | match with new password | Generate eror: "The new password is not the same as the old password!"|



