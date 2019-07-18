# Specification
## Prototype
![Lounge](https://i.imgur.com/111tO7V.png)
## Summary
This is screen when user successfully login.
Now, user can create new room or join to fixed room if this room is not full of number player.
Beside, user can enter the ID's room to find the fixed room
###  Item descriptions
* Item 1 : user's account(profile in the left and username in the right)
* Item 2 : Search bar (search ID's room)
* Item 3 : Fixed room card
* Item 4 : Room's name
* Item 5 : Room's ID
* Item 6 : Room's author
* Item 7 : Join button(valid)
* Item 8 : Maximum number player
* Item 9 : Join button(invalid)
* Item 10 : Paging
* Item 11 : Create new room button

### Operations
* Item 1: User can manage profile/view history/ logout 
* Item 2 : User enter ID's room
  * If ID is exist, the Room card will be shown, else the result is empty
* Item 7 : User will be join to this room, the waiting room screen will be shown(screen when game has not started yet)
* Item 10 : Paging by click on page's index or next/prev icon
  * If current page is 1, user can't click on prev icon as well as if current page is max, next icon is invalid. When successfully paged, other room card will be shown.
* Item 11 : Create new room
  * Waiting room screen will be shown with the default setting(number of player & character).
  * In this time, room is available to join, user also setting number of player

![waiting room](https://i.imgur.com/hoGkrF2.png)
# Internal specification
## Schema, data
### Schema
“Users” collection

### Description
none

### Data
Operations on “Users” collection FindById(user_id)
FindAndModify({user_information})
## Parameters of request:
### List
* GET /lounge

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           |  Search             | String   |      ID's room                |
| Add           |  Page               | Integer  |      Page number              |

* GET /profile

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           |  User's ID          | String   |      ID of user               |
* GET /viewHistory
* GET /waitingRoom

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           | Room's ID           | String   |      ID of room               |
* PUT /profile/edit

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           | username            | String   |      new username             |
                           ...
# Restriction
None
# Checklist





