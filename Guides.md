# Bring Your Bot To Life

```py
from hikariduck import duck

bot = duck.Bot(prefix="!") # must be at the beginning of a message for it to be processed as a command

bot.run(token="Your magic token") # run the bot
```

# Add A Command

```py

@bot.command() # let the bot know that the following function is a command
async def ping(ctx): # the user runs the ping command
  await ctx.say("Pong!") # respond with "Pong!"
```