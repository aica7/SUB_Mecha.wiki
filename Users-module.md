# Users module
***
***
***
> -> located in /src/modules/users.py

![User command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/usercommands.png)

***
## About
***

The user module provides user specific functions, such as the ability to see all the users and chats as well as broadcasting to users/groups or both. The name can be misleading because it's not primarily about users but also about interacting with users, groups and handling user information.

***
## Commands explanation:
***

### `[chats]`

The `/chats` command will send a document containing the list of groups that the bot has currently stored in its database. The columns contain the chat name, chat id and the member count in the chat. It's an important command if you'd like to determine whether your own group is within the bots list of groups in case of a fault in other commands that require the database.

***

### `[broadcastall, broadcastgroups, broadcastusers]`

The `/broadcast` commands allow a specific message to be sent out to all the chats or users that the bot has interacted with. This command is strictly reserved for use for the developer only. This is because the only real use for sending out a broadcast is when there is a service message related to the development of the bot or something critical related to the development of the bot. When the `/broadcastgroups` and `/broadcastusers` command is called, they will only broadcast to groups and users respectively. However, when the `/broadcastall` command is supplied then it will broadcast to both groups and users. It's important to make sure an argument is provided after the broadcast command containing the message that you would like to broadcast.

***

As well as these two commands, the bot is constantly logging new users by checking every message that is sent and determining whether or not the user is currently stored in the users sql database. If they are then it's ignored but otherwise they are stored. Once the user is stored the bot can also use this module to extract the user's id from a mention or from sending their username as an argument from previous modules.