# Class Diagram
![image](https://user-images.githubusercontent.com/51875768/62590131-9488c380-b8f5-11e9-9809-5f9519010f1e.png)

# Tables
## User
```

username: { type: String, required: true, unique: true, max: 20, min: 5 },

password: { type: String, required: true, max: 20, min: 5 },

avatar: { type: String, required: false },

fullname: { type: String, required: false, max: 50, min: 5 },

gender: { type: Boolean, required: false, enum: [true, false] },

email: { type: String, required: false, unique: true, max: 100, min: 5 },

phone: { type: String, required: false, max: 10, min: 10 },

birthday: { type: Date, required: false },

friendId: [{ type: Schema.Types.ObjectId, ref: "User", required: false }]

```
### Description
This table stores values of user. Each user includes:
* username: username of user account, min length is 5 character, max length is 20 character.
* password: password of user account, min length is 5 character, max length is 20 character.
* avatar: avatar of user account.
* fullname: fullname of user account, min length is 5 character, max length is 50 character.
* gender: gender of user account, true is male, false is female.
* email: email of user account, min length is 5 character, max length is 100 character.
* phone: telephone of user account, min length is 10 number, max length is 10 number.
* birthday: birthday of user account.
* friendId: user _id of friends.
## Character
```

name: { type: String, required: true, max: 20, min: 1 },

describe: { type: String, required: false, max: 100, min: 1 },

team: { type: Number, required: true, enum: [0, 1] },

amount: { type: Number, required: true, min: 1 }

```
### Description
This table stores values of character. Each character includes:
* name: role of character, min length is 1 , max length is 20 number.
* describe: description skill of character
* team: team of character, 0 is werewolf team or 1 is villager team.
* amount: quality of character. 
## History
```

timeStart: { type: Date, required: true },

timeFinish: { type: Date, required: true },

result: { type: Number, required: true, enum: [0, 1] },

players: [
    {
      username: { type: String, required: false },
      character: { type: String, required: false },
      _id: false
    }
  ],
details: [
    {
      date: { type: Number, min: 1, required: false },
      pharse: { type: Number, enum: [0, 1], required: false },
      voter: { type: String, required: false },
      victim: { type: String, required: false },
      saveResult: { type: String, require: false, default: undefined },
      _id: false
    }
]

```
### Description
This table stores values of history. Each history includes:
* timeStart: time start game of account.
* timeFinish: time finish game of account.
* results: 0 is werewolf win, 1 is villager win, -1 is draw.
* players: id user and id character.
* details: view detail history playing game includes date, pharse, voter, victim, saveResult.
## Invitation
```

idSend: {type: Schema.Types.ObjectId, rel: "User", required: true},

idRec: {type: Schema.Types.ObjectId, rel: "User", required: true},

time: { type: Date, required: true },

isAccept: { type: Boolean, enum: [0,1]}

```

### Description
This table stores values of invitation. Each invitation includes:
* idSend: id of user send invite.
* idRec: id of user receiver.
* time: time send invite.
* isAccept: 0 is not accepted, 1 is accepted.