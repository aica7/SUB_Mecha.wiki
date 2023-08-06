# Blacklist module
> -> located in /src/blacklist.py
***
***
***

![Admin command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/blacklistcommands.png)

***
## About
***

The blacklist module will restrict users upon them sending messages containing a certain trigger. A trigger is defined as any word added to a list which a user in a group shouldn't be saying. By default a group will have no triggers added to them. However a trigger can be added using the `/addblacklist` command. You're then able to view all the current triggers in a group by running the `/getblacklist` command. Restrictions for the blacklist are also able to be changed in order to specify what consequence the user can face for sending a blacklisted word. Blacklist triggers are removed using `/unblacklist` with the trigger and is removed if it exists in the blacklist.

Another important point to note is that multiple triggers can be added/removed from the blacklist by separating them out with commas. When removing from the blacklist even one trigger specified in this list of triggers are incorrect then this could cause issues so it's important to check that the triggers definitely exist in the blacklist before removing them.

***
## Commands explanation:
***

### `[getblacklist]`

This gets the blacklist for the group. If any triggers are added then it will show all the triggers separated per line. If there are currently no blacklisted words then it will clearly state it.

***

### `[addblacklist]`

When this command is run with trigger(s) provided, it will add them to the blacklist. The trigger can then be viewed by running `/getblacklist` and will now restrict any user that mentions the trigger word. If you want to add multiple triggers then they must be separated by commas. Note that adding a whitespace or not after the comma doesn't matter as each trigger will be stripped and any recurring whitespace will be removed.

***

### `[unblacklist]`

When this command is run with trigger(s) provided, it will remove the triggers accordingly from the blacklist. The change can be viewed by running `/getblacklist` and the specified triggers will now be removed. This means that if the user now mentions the trigger word then they will no longer be restricted. If you want to add multiple triggers then they must be separated by commas. Note that adding a whitespace or not after the comma doesn't matter as each trigger will be stripped and recurring whitespace will be removed. Also, this command differs from adding the blacklist as you must ensure that the trigger(s) specified actually exists. This becomes even more of an issue when removing multiple blacklisted words because it's more error prone. 

***

### `[blacklistmode]`

The blacklistmode command specifies the restriction that is applied to a user upon them violating the blacklisted by mentioning a trigger word. The different options are `off/del/warn/ban/kick/mute/tban/tmute`. When off is specified nothing will occur, delete will delete the message and tell the user not to send the blacklisted word again, warn will warn the user using the warns module, ban will remove the user, kick will ban and then instantly unban and reinvite the user to the group, and tban/tmute apply the same as ban/mute except only for a specified amount of time. If the restriction is set to either one of `tban/tmute` then a time value must be specified. Note that the time values can't be combined together and can only be one type. The accepted types are m/h/d, so for example you could set 5m = 5 minutes, 3h = 3 hours or 6d = 6 days.