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