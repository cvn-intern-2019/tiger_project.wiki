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
![image](https://user-images.githubusercontent.com/23550412/61842561-d7dd3e00-aec2-11e9-9183-d1645739e081.png)

### Summary
This is screen for logged in users edit their own profile. This screen is showed when user click on Edit tab from User page("/user/")

**Item description**

Item 17. Edit tab button

Item 18. Error panel ( only appear when server response error)

Item 19. Fullname input.

Item 20. Phone number input

Item 21. Birthday input

Item 21. Email input

Item 22. Gender

Item 23. Submit Change button

Item 24. Reset button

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

