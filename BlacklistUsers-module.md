# BlacklistUsers module
> -> located in /src/modules/blacklistusers.py
***
***
***

![Admin command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/blacklistusercommands.png)

***
## About
***

The user blacklist is different from the blacklist because it doesn't restrict users in any severe way, but rather ignores them and prohibits them from being capable of interacting with the bot. This only applies within the group that the user blacklist takes place in, meaning that if the user runs certain commands in a private chat then the bot will be able to interact with them.

The user blacklist module is good for very specific scenarios in which you don't mind other users interacting with the user however you don't want that user to be capable of interacting with the bot within a group.

***
## Commands explanation:
***

### `[ignore]`

The `/ignore` command will ignore the user specified within the group that the command was called in. They can be viewed by running the `/ignorelist` command. All commands will contain a specific decorator that checks whether the chat type is a group/supergroup and whether the user running that command is blacklisted.

***

### `[notice]`

The `/notice` command will remove a user from the user blacklist within the group. Before when the user was blacklisted the bot will simply ignore them and refuse to interact with them in any way when inside the group. However once they are noticed again then interaction occurs as normal with the bot. Note that this command will only apply to users that are noticed so it's important to check which users are blacklisted with `/ignorelist` beforehand.

***

### `[ignorelist]`

This command provides a list of all the ignored users within a chat. If there are no ignored users then it will return that no ignored users are in the chat.
