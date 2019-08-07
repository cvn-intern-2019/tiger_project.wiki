# Specification
## Prototype
![image](https://user-images.githubusercontent.com/51875768/62602337-bac25980-b91d-11e9-96a7-895e7d94397b.png)

## Summary
This is screen allow player view playing history after login successfully.
### Items descriptions
* Item 1: Tab view history played game.
* Item 2: Search form.
* Item 3: Time start game.
* Item 4: Time finish game.
* Item 5: Result (werewolf team win or villager team win).
* Item 6: Open model view detail history played game.
## Operations
When user click on item 1 will display table play history include:

* #: Numerical order.
* Time start game: Time start game of account.
* Time finish game: Time finish game of account.
* Result: if villager win then line is color green else werewolf win then line is color red.
* View detail: When user click on button item 6 then system will open model view detail for view list friends played together and result game.

![image](https://user-images.githubusercontent.com/51875768/62600977-784b4d80-b91a-11e9-9f6c-e31589c4b4b4.png)
  Item 1: Label werewolf win or villager win.

  Item 2: Roles includes player is the character.

  Item 3: Event details includes date, pharse and event.

  Item 4: Numerical order field.

  Item 5: Player field.

  Item 6: Character field.

  Item 7: Date field.

  Item 8: Pharse field (Day and Night).

  Item 9: Event occurred field.

# Internal specification
## Schema, data
Collection "History"

## Parameters of request
### List 
* GET/profile