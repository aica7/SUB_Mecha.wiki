# Antiflood module
> -> located in /src/modules/antiflood.py
***
***
***

![Admin command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/antifloodcommands.png)

***
## About
***

The antiflood module consists of the operations that can set flood limits and prevent *floods*. In terms of a Telegram group, a flood can be defined as a spam of messages which are considered disruptive and can take up storage space within the group. 

This module contains the ability to set the limit for a flood - note that the flood limit has to be a number set to greater than 5 because this makes it the fairest and ensures that users don't get restricted for sending only a few messages in a row at one point in time.

As well as this you can customise the restriction type for a flood being violated. The different options in restrictions are *ban, kick, mute, tban and tmute*. Once the mode is set the certain restriction will be implemented upon a user violating the flood limit. The default restriction for a user is set to mute.

***
## Commands explanation:
***

### `[getflood]`

The getflood command will retrieve the current flood setting for the group. This involves a database call to the *FloodSettings* database that returns the severity and the limit. If the limit is 0 then it will be stated that there is currently no flood control enforced, however it will also show the current mode. If a limit is set then it will show both the limit and the current mode.

***

### `[setflood]`

This sets the flood limit in the group. If the flood limit wants to be disabled then either the arguments `off/no/0` can be supplied. Otherwise a `number` must be supplied that specifies the limit. The limit must be set at minimum to a number greater than 5. I would also recommend to not set the limit too high as otherwise it will be pretty useless and could only stop major spams. Therefore I would recommend that the spam limit is set between 5-10. 

***

### `[setfloodmode]`

The flood mode specifies the type of restriction that is implemented onto the user. By default the restriction is set to a mute. Otherwise the restriction can be set to either one of `ban/kick/mute/tban/tmute`. If the restriction is set to either one of `tban/tmute` then a time value must be specified. Note that the time values can't be combined together and can only be one type. The accepted types are `m/h/d`, so for example you could set 5m = 5 minutes, 3h = 3 hours and 6d = 6 days.