# Warns module
***
***
***
> -> located in /src/modules/warns.py

![Warns command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/warncommands.png)

***
## About
***

The warns module contains all the features for warning a user. As mentioned for the admins module, the warns module is separated from the admins module even though it seems like an admin feature for the reason that there is a lot more functionality to warns compared to the other features as you can add triggers, warn users, view a users warns and change limits etc

The warn module is also featured as part of other modules such as Blacklist, when you can change the mode of the blacklist to a warn, meaning it has important functionality. 

***
## Commands explanation:
***

### `[warns]`

The `/warns` command is used to show the warns of a user. The user mention/username/id must be mentioned after this command and the user must be present in the group. If the user has no warns it will be said so but otherwise it will show all the users warns as well as providing the reason for the user's warns.

***

### `[warnlist]`

The warnlist provides a list of all the warn filters contained within a group. If there are no present warning filters then it will be specifically mentioned that no warning filters were found, otherwise the list of all the warning filters will be shown.

***

### `[warn, dwarn]`

The `/warn` and `/dwarn` command will warn a user within a group. It will be shown how many warns the user has out of a total. Once this total is reached the user will immediately be restricted in a certain way. Using the `/dwarn` command instead will delete the message that is replied to as well as warning the user of that message. When warning a user and not replying to a message then the user mention/username/id for the user and the user id will be extracted for it. A reason can also be provided for the warn which can be viewed when looking at a user's warns. Otherwise it will say None.

***

### `[resetwarn]`

The `/resetwarn` command will reset all the warns for a specific user. The user argument must be provided and the users must have warns previously given to them. When the warns are reset and the users warns viewed then it is shown that they have none left.

***

### `[addwarn]`

Add a warn filter to the group. If you would like to provide an argument for a warn as a phrase instead of a single word then you must enclose the phrase within double quotes. For example, you would need to write `/addwarn "warn phrase"` to add a warn phrase but then `/addwarn warn` if you only want to add one word.

***

### `[nowarn]`

You can remove a warning filter by using the `/nowarn` command. With this command, multiple filters can be provided by separating them with a comma. It's alright if there is a space or not between the commas because the trailing whitespace will be stripped. These warning filters will then no longer apply within the group and the user won't be warned for mentioning it.

***

### `[warnlimit]`

The `/warnlimit` command allows the warn limit to be set within the group. The warn limit is set to 3 at default however this can be changed to whatever you like to set it to. When a user is warned, their current number of warns over the total limit is shown, and once this new warn limit is reached then the user will be warned accordingly.

***

### `[strongwarn]`

The warn can either be a strong warn or a soft warn. If the warn is a soft warn then the user will be muted upon the warn limit being reached. Otherwise, if the warn is a strong warn then the user will be banned upon the limit being reached. The strongwarn will be set to off as default meaning that the user will be muted. However the argument `on/yes` can be provided if the strongwarn needs to be enabled. Otherwise `no/off` can be provided to set strongwarn as off.