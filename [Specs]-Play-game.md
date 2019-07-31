# Specification
## Prototype

Pharse night
***
![image](https://user-images.githubusercontent.com/32201095/62112818-af4bae80-b2dd-11e9-9408-2e6bfaf14766.png)

Pharse day
***
![image](https://user-images.githubusercontent.com/32201095/62112871-c7233280-b2dd-11e9-91d0-ab50c0eb4817.png)

## Summary
Pharse night is screen when room owner starts game, players will be random one of character.
When round starts, it means players will go to sleep (phase night begin)
After pharse night finish, pharse day will be begin. After default time (phase day's time) result will be shown like that 

 ![image](https://user-images.githubusercontent.com/32201095/62112914-d7d3a880-b2dd-11e9-9e0c-fae47982fe40.png)

### Item descriptions
* Item 1 : Title of website
* Item 2 : Leave room button
* Item 3 : Current pharse : Night
It will be hide if current pharse is Day
* Item 4 : Current pharse : Day
It will be hide if current pharse is Night
* Item 5 : Username of owner account 
* Item 6 : Avatar of player
* Item 7 : Button contain player's username
It will be disable if this player died
* Item 8 : Room ID
* Item 9 : Chat room tab
* Item 10 : Chat private tab
* Item 11 : Chat box
* Item 12 : Time of each action(vote, discuss)
* Item 13 : Name of active character
* Item 14 : Description for players at this time 

Pharse day       
  *  Discuss (chat) to find the wolf to kill them (vote)
  *  After players chosen give the justification, players will vote again

Pharse night
  *  Describe about each character's rule

* Item 15 : Website footer
* Item 16 : Total votes of this player
* Item 17 : Player died
* Item 18 : Result notification

Begin of day pharse : show player died by wolfs

End of day pharse : show player died by votes

### Operations
* Item 1 : Player will be out of this round and move to lounge page (Home page)
* Item 2 : Player will be out of this round and move to lounge page (Home page)
* Item 5 : Drop down will be shown

![image](https://user-images.githubusercontent.com/32201095/62116519-867ae780-b2e4-11e9-8d9d-e0a9f68b1a9d.png)

  *  Logout : move to login page
  *  Profile : move to user's profile and out of this round
* Item 7 : 

Pharse day       
  *  Total votes of this player will be increase 

If end of this pharse, player has max votes, this player will died
Pharse night : It depend on each individual function of character

 * Wolf : Players will be die
 * Width: Players will be die/save
 * Hunter: Players will has the same status with hunter
 * Bodyguard : Players will be save

* Item 9 : Player can see all message of players
* Item 10 : Player can text message for one of players
* Item 11 : Player can choose type of chat (all/username) 

![image](https://user-images.githubusercontent.com/32201095/62117586-66e4be80-b2e6-11e9-8e99-74240e25816f.png)

# Internal specification

## Schema, data
### Schema
User, avatar collection 
Updating....
### Description
none

### Data
Updating....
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

* GET /room/:id

| Change type   |      Parameters     |  Value   | Note                          |
|---------------|:-------------------:|---------:|------------------------------:|
| Add           | Room's ID           | String   |      ID of room               |

# Restriction
None
# Checklist
Updating ..                 
