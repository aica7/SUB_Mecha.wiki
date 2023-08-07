# Polls module
***
***
***
> -> located in /src/modules/polls.py

![Poll command list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/pollcommands.png)

***
## About
***

The poll module allows you to send polls and quizzes into the group. Before you send your poll or quiz you must first create one, and the reason this is implemented is because it allows you a poll/quiz to be stored per user that they can send again for later, otherwise you'd only be able to create a poll/quiz and send it once.

This is the first module that differs a lot from the others because the creation of the poll/quiz is run as a conversation with the ConversationHandler. This means that the user will be expected to give an input from a question provided by the bot. To create a poll you run the `/createpoll` and input is read and stored and then the bot will send another question which requires another set of input. In the case of the polls, the input is expected to be the poll question and the poll responses. When the `/poll` command is then run it will send the poll  to the group. You may find that the poll is unable to send after a certain point however this hasn't been confirmed yet.

The quiz is different to the poll in that it contains a correct answer. This means that not only does the quiz question and quiz answers need to be provided in the `/createquiz` command but also the correct answer. Due to the correct answer being important for the quiz and something that shouldn't be seen by the other group members, the bot will redirect you to quiz creation with it in a private chat to not reveal the answer, and then redirect you back to the group. This ConversationHandler contains one more response that is required compared to the poll creation.

***
## Commands explanation:
***

### `[preview]`

The preview command creates a preview for a poll to be displayed, This is different from having an actual poll itself because people are unable to properly answer. The poll preview can only be created within a private chat.

***

### `[createpoll]`

The `/createpoll` command will run a ConversationHandler in order to receive a poll question and poll answer from the user. This session is then stored per user so that it can be sent to the group at a later date. The input is expected to be the poll question and the poll answers, and this is able to be created in both a private chat or a group unlike the quiz which can only be created in a private chat. The ConversationHandler means that back and forth questioning and responses will occur between the user and the bot - simulating a conversation. This makes it a lot easier to deal with than regular arguments because they can often be quite long and inefficient to write.

***

### `[createquiz]`

The `/createquiz` command will run a ConversationHandler in order to receive the quiz question, quiz answer and correct quiz anwer. This session is also stored per user so that it can be sent to the group at a later date. As well as creating the quiz question and quiz answers, the correct quiz answer must also be provided which should be written the same way as the correct answer. When checking which answer is correct, the case will be lowered so as to avoid any case errors. The ConversationHandler is longer than `/createpoll` and goes back and forth three times to successfully create the quiz. Although, the quiz must be created in a private chat because otherwise the answer would be revealed.

***

### `[poll, quiz]`

This enables the poll or quiz to be sent to the group. They are capable of being sent multiple times as they are stored as user specific data, although it is unknown how long they would last for if the program is constantly running. 

***

### `[cancelpoll]`

Despite its name only saying cancelpoll, this cancel fallback function for the ConversationHandler will work with for both the poll and the quiz. This cancel command only applies in the modules that use ConversationHandlers because it prevents the user message from being read further when perhaps the user doesn't want the bot to do so.