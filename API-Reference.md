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

# Context/Objects

The context/objects part of the API reference shows adjusted context/objects from Hikari.

Hikari Duck adds the `say`, `send`, and `reply` features to certain objects.

## Command Context

Item | Description | Returns
----------------------------
`app` | App instance for this application. | `RESTAware`
`author` | User that sent the message. | `User`
`user` | 