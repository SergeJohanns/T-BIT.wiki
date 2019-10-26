This page will walk you through setting up a basic bot with T-BIT. From getting a bot account from telegram to running it from T-BIT.

# Talking to the BotFather
To get a bot account you will need to talk to the [BotFather](https://telegram.me/BotFather), a bot account meant for creating new bots. With the command `/newbot` you can make a bot account, setting its name and user handle. Once you are done the botfather will give you an authentication token, which you will need to control the bot account. Store it safely, we'll need it later.

# Creating the personality core
To control the bot account T-BIT needs to know the authentication token, which it gets by loading a 'personality core'. This is a json (JavaScript Object Notation) file that has at least two entries, a name and a token. For more on json, see [this](https://json.org/) page. All we need to know for now is the syntax, which is `{"token":"ACTUALTOKENHERE", "name":"ACTUALNAMEHERE"}`. The example core in the repository also has a 'description' entry, but this is not used. Create a json file with this data, and place it in the directory under Cores/PersonalityCores. The name of the file will be used to load it from the T-BIT terminal.

# Creating the functionality core
The personality core is technically enough to create the bot, but it won't do anything yet. A bot that doesn't respond to any commands isn't all that useful, so we will now look at making a 'functionality core'. A functionality core is a python script with two predefined functions: `GetCommands`, `GetMessageHandlers`. `GetCommands` and `GetMessageHandlers` are used by the bot class to know what commands and message parsing that core adds. `SetBotInfo` is can also be used, and takes a reference to the bot class as an argument. This method is not needed, but it is included in the example functionality core `Test.py` under Cores/FunctionalityCores in the repository.

## A command function
Our functionality core will also be placed under Cores/FunctionalityCores, but we still need to define the functions. Let's first write the function for a command we will make, such as `hi`. Every function that is supposed to be bound to a command takes two arguments, usually called `update` and `context`. Update provides information about the command message, while context contains surrounding data. For a more general look at this, I would recommend looking at the [python-telegram-bot guide](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Extensions-%E2%80%93-Your-first-Bot), which contains more detailed information about this structure. For now, we define `def hi(update, context):` and then start work on the body.

For the body of the function we will reply to the command with a simple 'Hi!'. To send a message we will need `context.bot.send_message`, which expects a chat id and a body of text to send. The chat id will come from `update`, which can tell us the chat the command message came from, and the body of text will simply be 'Hi!'. This gives us the final product:
```python
def hi(context, update):
    context.bot.send_message(chat_id = update.effective_chat.id, text = "Hi!")
```

## Binding the function
Now we still need to bind this function to a command string. This is where `GetCommands` comes into play. `GetCommands` should return a list of pairs, the first element being the command string and the second being the function that commands is bound to. We don't need `GetMessageHandlers`, but it should still be defined, so it will return an empty list. This gives us the following:
```python
def GetCommands():
    return [("hi",hi)]

def GetMessageHandlers():
    return []
```
On a side note, we can assign multiple command strings to the same command by seperating them with spaces. Thus, using `"hi hello hya"` would bind all three greetings to the function `hi` individually.

The functionality core is now finished. Remember the name, which we will use to load the core later on.

# Starting the bot
Now that the functionality core is complete we can load the bot. To do this, run `BotManager.py`. This script works as a central bot management system and can also run multiple bots at once. Note that we can't run the *same* bot twice, since an authentication token can't be used twice at the same time.

To create a new bot, use the command `:b CORENAME FUNCTIONALITYCORES`, although `:bot` and `:newbot` instead of `:b` also work. The corename should be the entire filename, including extension (e.g. 'ExampleCore.json'), while the functionality core names should be the name without extension (e.g. 'Test'). Seperate everything by spaces, T-BIT recognises the first name as the personality core and everything after as a functionality core.

# Finished
After this everything should work, congratulations on your first T-BIT bot! Give it a try by sending your bot `/hi` on telegram. You can also check which bots are running in the T-BIT terminal. With the command `:i` you can see an overview of current bots, with their ID on the left, name in the middle and token on the right. To stop a bot, use `:k ID`. For an overview of all commands, use `:h`.