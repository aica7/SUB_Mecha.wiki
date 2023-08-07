# Pins module
***
***
***
> -> located in /src/modules/pins.py

![Pin command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/pincommands.png)

***
## About
***

The pin commands allow you to either pin or unpin a message. It's important that you have to reply to these messages in order to pin them.

***
## Commands explanation:
***

### `[pin]`

The pin command allows you to pin a message that you reply to. An important point about pins is that you can either make a silent pin or a loud/notifying pin. To make a silent pin you can reply to the message you want to pin and simply write `/pin`, and this will ensure that the message can be seen in chat but notifications will be disabled for everyone else. If you want to make a loud/notifying pin then you must reply to the message whilst providing the argument `loud/notify` like `/pin loud or /pin notify`. This will enable notifications so everyone else in the group will view a notification of the pinned message.

***

### `[unpin]`

The unpin command will unpin a message that is replied to. No arguments need to be provided as there is only one way to unpin a message. 