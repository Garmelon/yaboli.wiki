# Contents of `__init__`
This is python, so the class you should've created will be initialized all crazy-underscore-style.  
Let's take a look at this function's (possible) contents:


## Super Important Stuff

### `super().__init__("<Bot Name>")`
First up we got this lil' guy. Without 'em our bot wouldn't do much!  
This calls yaboli's Bot class so your bot can start. Note that you can change the `<Bot Name>` supplied later if need be, or even make it an empty string.


## Botrulez Customization 
Next up are some settings for convenience. Specifically, commands conforming to [the Botrulez](https://github.com/jedevc/botrulez). Provided for your laziness.  
By the way, if you want to override or quiet any of these, you'll want to set said attributes to `None`. Otherwise, the default message will be sent.

### `self.help_general` and `self.help_specific`
This attribute accept strings which will sent in chat whenever someone types `!help`, or `!help @<BotName>`, respectively. Sweet! Nice & simple.

### `self.killable` and `self.kill_message`
Set `self.killable` to a boolean indicating whether randos can use `!kill @<BotName>` shutdown your bot. (This might be a good idea if you're away a lot and/or have a spammy/buggy bot :P).  
Note that `self.kill_message` stores a string that will sent in response to said command, even if your bot isn't killable. Use this to your advantage and guilt-trip those who dare defy thee >:]

### `self.restartable` and `self.restart_message`
Same as the above, except for `!restart @<BotName>`. Restarting your bot will reset variables, and is a less drastic way to deal with bugs/spam.

### `self.ping_message`
This string is sent to a general or specific `!ping` command. Note that this is used to check if bots are up and running so you probably shouldn't make this anything super weird.

## Registering Commands
Finally you'll want register any commands or triggers you use here. 

[placholder]