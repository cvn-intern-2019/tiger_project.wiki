# Specification
## Prototype
![image](https://user-images.githubusercontent.com/51875768/61703910-cda92b80-ad6c-11e9-9c67-d68a0f6dfc3a.png)
## Summary
This is screen when user access to another friend's page. It contains basic info : username, avatar, email, phone ..
If the user and this user are not friend, user can send a request for this one if want to be friend. And screen at this time like : 

![image](https://user-images.githubusercontent.com/51875768/61703426-bc135400-ad6b-11e9-8e2d-23066b30aaa4.png)

### Item descriptions
* Item 1 : User's account(dropdown button)
* Item 2 : Personal profile button
* Item 3 : History of personal account button
* Item 4 : Logout button
* Item 5 : Friend's avatar
* Item 6 : Friend's username
* Item 7 : Friend's email
* Item 8 : Friend's phone
* Item 9 : Friend's DOB
* Item 10 : Footer
* Item 11 : Add friend button
* Item 12 : Notifications friends request
* Item 13 : List friends request
### Operations
* Item 1 : A dropdown will be shown(item 2,3,4)
* Item 2 : User profile page will be shown
* Item 3 : History of rounds participated in
* Item 4 : User will be logout, login page will be shown
* Item 11 : This friend will receive a invitation 
# Internal specification
## Schema, data
### Schema
User, Invitation, History collection
### Data
**User**  
 * Read info of user
 * Add friend's Id into list friend

**Invitation**
 * Add invitation into list(this info will be stored even procrastinating)

**History**
* Read info of user that is the same userID with this user

## Parameters of request:
### List
* GET /user/profile
* GET /user/viewHistory
* GET /login
* POST/user/profile

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           |  User's ID          | String   |      ID of user               |

# Restriction
# Checklist