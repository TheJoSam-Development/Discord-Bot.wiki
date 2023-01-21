# Command Loader Module

## How to Use
This Module is important for all command developers.
You don't really need to go into detail how this works in the current version
all you need is to know commands must be in an specified python file and need everything so that PyCord can load it.

If you need detailed information if you doesn't know what to do:

First you need to import the Discord Module  
```
import discord
from discord.ext import bridge
```

next you can write your command in an async function  
_prefix based command_
```
@bridge.command()
async def your_command_name(ctx):
    # your command features
```
_slash based command_
```
@bridge.slash_command()
async def your_command_name(ctx):
    # your command features
```
_prefix and slash at the same time_
```
@bridge.bridge_command()
async def your_command_name(ctx):
    # your command features
```
  
the last part is the most important, it is responsible for making it work in Discord
```
def setup(bot):
    # This is run when the file is loaded by the bot
    bot.add_command(your_command_name)
```