# Dice module
***
***
***
> -> located in /src/modules/dice.py

![Dice commands](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/dicecommands.png)

***
## About
***

The dice module has the function to send dice in a telegram group. The dice are six different emojis that can provide different values when rolled and can determine a specific outcome as mentioned in `/dicehelp`. The current options for dice emoji are `basketball/bowling/darts/dice/football/slot_machine`. The `/dice` command will allow you to choose a dice and then roll it.

***
## Commands explanation:
***

### `[dice]`

The dice function gives you an option of different dice to choose and run by sending the user an inline keyboard. Once they have chosen from the six options, a callback will be sent which is managed by a callback handler function and the animated dice emoji sticker is sent accordingly.

***

### `[dicehelp]`

The dicehelp function will provide information about the dice values. This is different from the dice module info because the information about the dice values is separate and defined by Telegram. It's important to understand the outcome of each of the six emojis because their outcomes are different and determine different events. This often depends on the value of the rolled dice emoji.