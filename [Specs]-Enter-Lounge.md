# Specification
## Prototype
![image](https://user-images.githubusercontent.com/51875768/62181765-9cd58180-b37e-11e9-8063-6823a3e7f338.png)
## Summary
This is screen when user successfully login.
Now, user can create new room or join to fixed room if this room is not full of number player.
Beside, user can enter the ID's room to find the fixed room
###  Item descriptions
* Item 1 : User's account(profile in the left and username in the right)
* Item 2 : Create new room button
* Item 3 : Search bar (search host name or room name)
* Item 4 : Room's ID
* Item 5 : Room's name
* Item 6 : Room's status
* Item 7 : Host name
* Item 8 : Maximum number player
* Item 9 : Join button

### Operations
* Item 1: User can manage profile/logout 
* Item 2 : Create new room
  * Waiting room screen will be shown with the default setting(number of player & character).
  * In this time, room is available to join, user also setting number of player
* Item 3 : User enter host name or room name
  * If host name or room name is exist, the room card will be shown, else the result is empty.
* Item 9 : User will be join to this room, the waiting room screen will be shown(screen when game has not started yet)
  * If room is full player then button join will disable.

![image](https://user-images.githubusercontent.com/51875768/62181911-0fdef800-b37f-11e9-9423-37dc8a680f69.png)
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





