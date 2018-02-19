# Welcome to the yaboli wiki!

`register_command(command_name, command_function, specific=False)`
* `command_name`: The name of the command. If this is `"cheese"`, for example, then the bot responds to the command `!cheese`.
* `command_function`: The (async) function to be called when someone uses the command. Further detail below.
* `specific`: Whether the @botname must follow the command in order for the bot to activate. Example for a specific command: `!cheese @CheeseBot Leerdammer`

The `command_function` is an asynchronous function that is called when a command is detected.
It is passed two parameters:  
`async def some_command(message, argstr)`
* `message`: The Message object representing the message which contains the command.
* `argstr`: The part of the message which is the argument to the command. This is basically the message without the `!cheese` part, and, if this is a specific command, without the `@botname` part too.

Here's some other [info on `__init__`](__init__)