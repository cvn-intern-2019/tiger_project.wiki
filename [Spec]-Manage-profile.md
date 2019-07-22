# Specification

# View profile
![](https://user-images.githubusercontent.com/23550412/61605093-32ca2780-ac6e-11e9-97ca-d00e2a513bef.png)
## Summary
When a logged in user accesses url '/profile', server will get id from request session. Then searching for information from database and render the page.

In this screen, you can view you register information. For user's security, password will be hidden.

**Item descriptions**

Item 1: Page header

Item 2: User actions dropdown

Item 3: Details information panel

Item 4: Details information

Item 5: Change information button

Item 6: Page footer

**Operations**

*When a logged in user click on option “profile” of Item-2, he will be redirected to this page. 

*When user click on Item-5, he will be redirected to “/profile/edit”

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
![](https://user-images.githubusercontent.com/23550412/61434899-6b61bc80-a961-11e9-8c48-201592f6a589.jpg)
### Summary
On this screen, a logged in user can edit their information (avatar, birthday, password)

**Item description**

Item 1: Details information panel

Item 2: Avatar image area

Item 3: Change avatar button

Item 4: Error panel

Item 5: User information update form

Item 6: Apply change inputs


**Operations**

* When user click on Item 3, he will choose avatar from his PC, and Item 2 will be updated
* When user change any input in Item 5.
  * Phone: must contains number only. If not, browser will announce error on item 4
  * Birthday: must be date. If not, browser will announce error on item 4
  * Password: must be a string contains 8 to 15 characters. If not, browser will announce error on item 4
  * Retype password: this input only appear when user change on Password input. Value of this input must match with password input. If not, browser will announce error on item 4
* When user click on Item 6,if there is no errors, all inputs of Item 2 and Item 5 will be submit. 
  * If there is any error when updating information you will be redirected back with error details appeared at Item 4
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
| Add | retypePassword | string |  |  |
| Add | birthday | date |  |  |
| Add | avatar | file |  |  |

##Check list

| avatar | password | retypepassword | birthday | phone | Expect |
|---------|----------|----------------|----------|---------|-----------------------------------------------------------------------------------------|
| Valid | Valid | Match | Valid | Any | redirect /profile |
| Any | Any | Mismatch | Any | Any | add error on Item 4:Retyped Password must match with password. |
| Invalid | Any | Any | Any | Any | generate error showed in Item 4: Avatar must be .png .jpeg image. |
| Any | Invalid | Any | Any | Any | generate error showed in Item 4: Number of characters in password must between 8 and 15 |
| Any | Any | Any | Any | Invalid | generate error showed in Item 4: All character in phone must be number. |

