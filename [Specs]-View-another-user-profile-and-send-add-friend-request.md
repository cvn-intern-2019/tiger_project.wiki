# Specification
## Prototype
![image](https://user-images.githubusercontent.com/32201095/61994405-0e25e380-b0a4-11e9-9c2f-26e060ebe218.png)
## Summary
This is screen when user access to another user profile. It contains basic info : username, avatar, email, phone ..
If user click on add friend button to follow this user, it will become like this (not contain addfriend button) :

![image](https://user-images.githubusercontent.com/32201095/61994606-e2f0c380-b0a6-11e9-8016-1fbf50082605.png)
### Item descriptions

**note**

1. user1, user : owner account 
1. user2 : another user(user that user 1 access to view profile)

* Item 1 : Title of website 
* Item 2 : Username of user1
* Item 3 : Profile item of user1
* Item 4 : Logout item
* Item 5 : Avatar of user2
* Item 6 : Username of user2
* Item 7 : Add friend button 
* Item 8 : Profile tab
* Item 9 : History tab
* Item 10 : User2's information (full name, birthday, phone, email, gender..)
* Item 11 : Footer of website

### Operations
* Item 1 : User can redirect to Lounge Page (Home page)
* Item 2 : Item 3, 4 will be shown or hide
* Item 3 : User can redirect to personal profile page
* Item 4 : User will be logout, login page will be shown
* Item 7 : User will be friend with user2 , user can follow user2's status
* Item 8 : User2's information will be shown
* Item 9 : User2's rounds history will be shown

![image](https://user-images.githubusercontent.com/32201095/61994614-01ef5580-b0a7-11e9-9194-33c43aaa7522.png)

* Item 11 : User can redirect to Lounge Page (Home page)
* Item 12 : User2's history information
* Item 13 : User can view detail of rounds history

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