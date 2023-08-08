# Welcome module
***
***
***
> -> located in /src/welcome.py

![Welcome command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/welcomecommands.png)

***
## About
***

The welcome commands deal with how the user is greeted upon them entering or leaving a group and what the bot will send upon a new member joining or leaving the group. For example very specific welcome or goodbye messages can be sent to the group, otherwise they will be randomly selected from a list of options. The different types of welcomes are soft, strong and captcha with soft being a partial mute, strong being a simple verification and captcha a full captcha verification check.

The bot is also capable of replying with different types of media to the group. This can be in the form of text, button text, document, sticker, video or voice note.

***
## Commands explanation:
***

### `[welcome]`

The welcome command has a few different arguments that can be provided, this allows it to perform multiple different functions. Firstly, it can be supplied with the `on/off` for enabling or disabling welcome messages. If it's off then welcome messages won't be sent to the user upon them joining a chat, otherwise they will be sent. If no argument is provided then it will return the current welcome settings. The argument of `noformat` can also be supplied for returning the current welcome setting without formatting, and this is useful for recycling the welcome messages.

***

### `[goodbye]`

The goodbye command operates almost the exact same as the welcome command, but only for goodbye messages. If the `on/off` arguments are provided then this can control whether the welcome messages are enabled or disabled. If no arguments are provided then the current goodbye setting will be sent for the group. The argument of `noformat` can also be supplied for returning the current goodbye setting without formatting, and this is useful for recycling the goodbye messages.

***

### `[setwelcome, setgoodbye]`

The `/setwelcome` and `/setgoodbye` commands allow for custom welcome and goodbye messages to be sent to the chat. If a message isn't desired and other forms of media wish to be used, then the command must not have any argument (unless the media type supports it) and must reply to the desired media type, e.g replying to the sticker you wish to welcome with. The same applies for setting a goodbye.

***

### `[resetwelcome, resetgoodbye]`

This command resets to a default welcome or goodbye message. You can view the change from the custom to default goodbye message by running either the `/welcome` or `/goodbye` commands with no arguments respectively. Note that the default welcome or goodbye message might say only one single message such as "Hi {first} how are you?", but will actually select from the default list of welcome and goodbye messages.

***

### `[cleanwelcome, cleangoodbye]`

The clean commands can help to clean previous welcome or goodbye messages to prevent spamming inside of a chat. This will only apply once more than one welcome or goodbye messages have been sent to the chat. They can be enabled or disabled by supplying the `on/off` arguments to them respectively.

***

### `[cleanservice]`

Service messages can be thought of as the messages received inside the chat notifying of important chat events such as a user joining or leaving. By enabling or disabling the cleanservice with the arguments `on/off`, they can either be removed or kept upon an important user event such as joining or leaving. 