## I want iroha-cli to support new command.

You should write command detail in commands in CommandList in this file
[iroha_cli/commands.py](https://github.com/MizukiSonoko/iroha-cli/blob/master/iroha_cli/commands.py)
```
CommandList:
    def __init__(self, printInfo=False):
        self.printInfo = printInfo
        self.commands
```

### What I should write?
Like this. 
```python
"Sample_Command": {
    "option": {
        "argument_1": {
            "type": str,
            "detail": "argument_1 is ***",
            "required": True
        },
        "arguments_2": {
            "type": int,
            "detail": "argument_2 is ###",
            "required": True
        },
        "arguments_3": {
            "type": float,
            "detail": "arguments_3 is ^^^",
            "required": True,
            "converter": lambda arguments_3: 30 * arguments_3 
        },
        "arguments_4": {
            "type": float,
            "detail": "arguments_4 is mmmm",
            "required": True,
            "command_arguments": False
        }
    },
    "function": self.generate("simple_command","Sample_Command"),
    "detail": "Sample_Command is _____"
}
```

#### "option"  

It is command's arguments, every item has this property  
- "type" is argument type like `str`, `int`, `float`... it's type  
- "detail" explains argument. this text is used by `-h` option, it's text  
- "required" shows this argument is required or not, it's bool.  
- "converter" is function before construction command. it's lambda  
Example:  
```
"converter": lambda arguments_3: 30 * arguments_3 
```
- "command_arguments" shows this argument is used by construction, if False. it's used by only cli. 
  
#### "function"
It is function generates Command(protobuf), first argument is valune name in proto. second value is message name in proto. 
```proto
message Sample_Command{
...
}
...
message Command {
  oneof command {
    Sample_Command simple_command = 1;
    ...
  }
}
```

```
"function": self.generate("simple_command","Sample_Command"),
```

#### "detail"
It explains this command. this text is used by `-h` option, it's text 