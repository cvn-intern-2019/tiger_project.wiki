# Specification

# View profile
![image](https://user-images.githubusercontent.com/51875768/61841902-82a02d00-aec0-11e9-87a2-ec67b8f7c5f6.png)
## Summary
When a logged in user accesses url '/profile', server will get id from request session. Then searching for information from database and render the page.It contains basic personal infomation

In this screen, you can view you register information. For user's security, password will be hidden.

**Item descriptions**

* Item 1 : User's account(dropdown button)
* Item 2 : Personal profile button
* Item 3 : History of personal account button
* Item 4 : Logout button
* Item 5 : Notifications friend's request
* Item 6 : List friend's request
* Item 7 : Button change avatar
* Item 8 : Avatar
* Item 9 : Field username
* Item 10 : Tab profile
* Item 11 : Field fullname
* Item 12 : Field birthday
* Item 13 : Field gender
* Item 14 : Field phone
* Item 15 : Field email

**Operations**

* Item 1 : A dropdown will be shown(item 2,3,4)
* Item 2 : User profile page will be shown
* Item 3 : History of rounds participated in
* Item 4 : User will be logout, login page will be shown
* Item 5 : Notification friend's request show list friend's on item 6
* Item 7 : Click button change avatar to choose another image 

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
![image](https://user-images.githubusercontent.com/23550412/61725359-debc6180-ad99-11e9-924c-9fe1680a3a14.png)

### Summary
This is screen when user click on edit button(profile page). And now user can edit some personal infomation(email, phone, dob, image..)

**Item description**
Item 1. User actions dropdown
Item 2. View profile option
Item 3. View history option
Item 4. Sign out option
Item 5. Avatar area
Item 6. Username
Item 7. Email
Item 8. Phone
Item 9. Birthday
Item 10 Current password input
Item 10 New password input
Item 12 Retype new password input
Item 13 Apply change button
Item 14 change image button.(only appear when hovering at Item 5 
Item 15 error panel.( only appear when having errors.
Item 16. footer

**Operations**

* When user click on Item 14, user will choose avatar from his PC, and Item 14 will be updated
* When user change any input(8,9,10,,11,12,13)
  * Phone: must contains number only. If not, browser will announce error 
  * Birthday: is a date
  * Current password: required. If not browser will announce error by itself.
  * New Password: must be a string contains 8 to 15 characters. If not, browser will announce error on 
  * Retype password: this input only appear when user change on Password input. Value of this input must match with password input. If not, browser will announce error 
* When user click on Item 13,if there is no errors, all inputs  will be submit. 
  * If there is any error new info, redirect back with errors.
  * If the update process is successful, you will be redirect to ‘/profile’.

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