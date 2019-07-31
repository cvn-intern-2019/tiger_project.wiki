# Specification
## Prototype
![image](https://user-images.githubusercontent.com/51875768/62183870-0442ff80-b386-11e9-9148-ac13d9c8712b.png)

## Summary
This is screen when user create room or join to fixed room.
Now, user can text message to room's member as well as waiting to game begin(room's owner start)
###  Item descriptions
* Item 1 : User's account dropdown
* Item 2 : Start button (Only room's owner)
* Item 3 : Leave button
* Item 4 : Tab chat room/private
* Item 5 : Chat area
* Item 6 : Dropdown list player for chat
* Item 7 : Textfield input chat
* Item 8 : Send button
* Item 9 : ID room

### Operations
* Item 1: User can view profile/ logout 
* Item 2 : If user is room's owner, user can start game
  * In case number of room is unequal with maximum number player, game will be start or NOT(depend on number of current player)
* Item 3 : User can out of this room, number of players will reduce
* Item 6 : User can choose player for chat private
* Item 7 : User can text message and send to all players or private player
* Item 9 : User can click button or enter for send message for all players or private player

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

* GET /profile

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           |  User's ID          | String   |      ID of user               |
* GET /viewHistory
* GET /room
* GET /lounge
* PUT /profile/edit

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           | username            | String   |      new username             |
| Update        | csrfToken           | String   | Token prevent CSRF attack     |                           ...
# Restriction
None
# Checklist

