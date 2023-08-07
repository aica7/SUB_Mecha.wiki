# Info module
***
***
***
> -> located in /src/modules/info.py

***
## About
***

The info module provides useful information about a user, a chat or the system (speedtest). The user and chat info operate very similarly to each other in which the information in a key:value format. The speedtest takes quite a bit longer to carry out and returns the download speed, upload speed and speedtest information to the user. If the userinfo has no user argument then it will return the userinfo for the current user and if the chatinfo has no argument provided then it will return the chatinfo for the current chat.

***
## Commands explanation:
***

### `[info]`

The `/info` command provides information about a user in a key/value format. The argument for the user must be provided and then the user id will be extracted to provide the user information. Otherwise, if no argument is provided then it will return the information on the current user. 

***

### `[chatinfo]`

The `/chatinfo` command provides information about a cha in a key/value format. The argument for the chat must be provided only as the chat id. Otherwise, if no argument is provided then it will return the information on the current chat.

***

### `[speedtest]`

The `/speedtest` command will run a speedtest on the bot system to determine the current download and upload speeds. As well as this, it will provide information on the website that the speedtest was carried out on.