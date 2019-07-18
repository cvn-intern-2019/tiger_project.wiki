# Specification
## Prototype
![waiting room](https://i.imgur.com/fdqYxgn.png)
## Summary
This is screen when user create room or join to fixed room.
Now, user can text message to room's member as well as waiting to game begin(room's owner start)
###  Item descriptions
* Item 1 : User's account(profile in the left and username in the right)
* Item 2 : Number player at this time
* Item 3 : Player's account(profile in the left and username in the right)
* Item 4 : Add new player
* Item 5 : Start game button(Only room's owner)
* Item 6 : Out game button
* Item 7 : Message of player
* Item 8 : TextArea to enter message
* Item 9 : Custom setting(Only room's owner)

### Operations
* Item 1: User can manage profile/view history/ logout 
* Item 3 : User can view player profile
* Item 4 : User can add new player by entering ID/Username
* Item 5 : If user is room's owner, user can start game
  * In case number of room is unequal with maximum number player, game will be start or NOT(depend on number of current player)
* Item 6 : User can out of this room, number of players will reduce
* Item 8 : User can text message to every players
* Item 9 : If user is room's owner, user can setting number of player
  * In case user choose number is lower than current players, the error will be shown

![custom setting](https://i.imgur.com/RJdmRkZ.png)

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
                           ...
# Restriction
None
# Checklist

