The Wiki is closed.

See https://duckari.rtfd.io


***


# Duck

Duck provides everything you will need to run a basic bot.

## `duck.Bot(token:str, verbose:bool=False)`

A bot is used to create commands and connect to Discord.

### Arguments

#### `token`

**Type:** typings.AnyStr

**Description:** The token from the bot in the Discord Developer Dashboard.

#### `verbose`

**Type:** bool

**Default:** False

**Description:** Provide extra information on every step.

# Context

## Command Context

Item | Description | Returns
---- | ----------- | -------
`send` | Send a message. | Message
`reply` | Reply to the user. | Message
`say` | Send normally or reply based on the `reply` argument of the bot class. | Message