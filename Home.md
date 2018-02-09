Welcome to the yaboli wiki!

When use register a command, the function passed should have three parameters; `function something(self, msg_object, arg_text)`  
`msg_object` contains the full message object, which contains the sender name, message id, and other goodies.  
`arg_text` contains the text after the `!command` and bot name (if applicable).  
`self` is simple there because python is weird