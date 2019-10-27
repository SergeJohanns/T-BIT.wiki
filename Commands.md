This page is an overview of all commands available in the command line. Every command starts with ':' and then a command string, possibly followed by space-separated arguments. Comma-separated values in curly brackets like so: {1, 2, 3} indicate that all values can be used and, unless mentioned otherwise, do not result in different behaviour. Values in square brackets like so [-c] indicate that the value is optional, and is likely a *flag*. Values in angle brackets are actually lists of values, and one can use as many arguments as is necessary here (including none).

### :{q, quit, exit, shutdown}
Exits T-BIT, first gracefully shutting down all bots and finalising logging.

### :{b, bot, newbot} [-c] PERSONALITYCORE \<FUNCTIONALITYCORES\>
Creates and immediately starts a new bot. The flag -c sets the bot to clear the update queue first, meaning all commands sent while it was not online are ignored. The personality core should be the entire filename, including extension. The functionality core names should omit the extension.

### :{k, kill, killbot} ID
Kills the bot with a given ID. The ID can be found under the info section.

### :{p, preset, botpreset} NAME [-c] PERSONALITYCORE \<FUNCTIONALITYCORES\>
The arguments match those of the new bot command except for the first. NAME gives the name of the preset which it will be loaded by later.

### :{l, load, loadpreset} NAME
Loads the bot preset with the given name and immediately starts it.

### :{h, help}
Brings up the command help in the command-line.

### :{i, info}
Shows info on all currently active bots. This info consists of ID, name, and token.

### :{c, credit, credits}
Shows a small message about the developer.