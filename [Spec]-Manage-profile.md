# Specification

# View profile
![image](https://user-images.githubusercontent.com/51875768/61697486-8cf7e500-ad61-11e9-9f04-8f350923254e.png)
## Summary
When a logged in user accesses url '/profile', server will get id from request session. Then searching for information from database and render the page.It contains basic personal infomation

In this screen, you can view you register information. For user's security, password will be hidden.

**Item descriptions**

* Item 1 : User's account(dropdown button)
* Item 2 : Personal profile button
* Item 3 : History of personal account button
* Item 4 : Logout button
* Item 5 : Avatar
* Item 6 : Username
* Item 7 : Email
* Item 8 : Phone
* Item 9 : DOB
* Item 10 : Password
* Item 11 : Edit info button
* Item 12 : Footer
* Item 13 : Notifications friends request
* Item 14 : List friends request

**Operations**

* Item 1 : A dropdown will be shown(item 2,3,4)
* Item 2 : User profile page will be shown
* Item 3 : History of rounds participated in
* Item 4 : User will be logout, login page will be shown
* Item 11 : User can edit personal info(Redirect to edit profile) 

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
![image]((https://user-images.githubusercontent.com/23550412/61725359-debc6180-ad99-11e9-924c-9fe1680a3a14.png)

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
**Schema**

“Users” collection

**Data**

Operations on “Users” collection
FindById
FindByIdAndUpdate()

### Parameters of request

GET /profile/edit

POST /profile/edit

| Change Type | Parameters | Value | Note |  |
|-------------|----------------|--------|------|---|
| Add | _token | string |  |  |
| Add | password | string |  |  |
| Add | newpassword | string |  |  |
| Add | retypeNewPassword | string |  |  |
| Add | birthday | date |  |  |
| Add | avatar | file |  |  |

## Check list

| _token  	| old password 	| new password 	| retypePassword 	| birthday 	| avatar  	| Expect                                                                             	|
|---------	|--------------	|--------------	|----------------	|----------	|---------	|------------------------------------------------------------------------------------	|
| Invalid 	| Valid        	| any          	| any            	| any      	| any     	| Force logout. Then redirect to login                                               	|
| Valid   	| Valid        	| Valid        	| Match          	| any      	| any     	| make request.                                                                      	|
| Valid   	| Valid        	| Invalid      	| any            	| any      	| any     	| generate errors. The number of characters of password must between 8 and 15        	|
| Valid   	| Valid        	| Valid        	| Mismatch       	| any      	| any     	| generate errors. Retype password must match with new password                      	|
| Valid   	| Valid        	| Valid        	| Match          	| any      	| invalid 	| generate errors: "Avatar must be a jpg,png  files whose size is smaller than 10MB  	|
| Valid   	| Valid        	| Empty        	| Empty          	| Empty    	| Empty   	| generate errors: "You must change at least 1 field.                                	|
| Valid   	| Invalid      	| Any          	| Any            	| Any      	| Any     	| redirect back with error. Wrong password.                                          	|
