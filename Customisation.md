One of the core features of BesterBan is the ability to customise nearly every message. The files below contain the messages you can customise, all supporting Minecraft formatting codes with & or §, and parameters prefixed with $.

# Customisable messages

## banmessage.txt

This message will be displayed when a Java player has been disconnected after being banned.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $duration | The duration of the ban                       |
| $reason   | The reason for the ban                        |
| $appealID | The generated appeal ID for the ban           |

## banmessagechat.txt

This message will be displayed in chat when a player tries to connect to a server they've been banned from.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $duration | The duration of the ban                       |
| $reason   | The reason for the ban                        |
| $appealID | The generated appeal ID for the ban           |

## bedrockbanmessage.txt

This message will be displayed when a Bedrock player has been disconnected after being banned.

Since on some devices Bedrock will only display the first couple of lines of a ban message, it is recommended that you display important information, such as the appeal ID, at the top of the message.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $duration | The duration of the ban                       |
| $reason   | The reason for the ban                        |
| $appealID | The generated appeal ID for the ban           |

## messages.yml

This file contains short messages that do not usually need to span multiple lines.

### `ban-specify-player`

Displayed when no player is specified in a command.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |

### `ban-specify-reason`

Displayed when no reason is specified in a command.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |

### `ban-specify-server`

Displayed when no server is specified in a server ban command.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $player   | The player's username                         |

### `ban-specify-duration`

Displayed when no duration is specified in a temporary ban command.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |

### `ban-bedrock-player-offline`

Displayed when trying to ban a Bedrock player that is offline.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |

### `ban-invalid-duration-format`

Displayed when the specified duration is in an incorrect format.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |
| $duration | The duration specified                        |

### `ban-error-generate-appeal-id`

Displayed when an SQLException occurred generating an appeal ID.

Parameters:
| Param       | Description                                   |
|:------------|:----------------------------------------------|
| $type       | The type of the ban, either Network or Server |
| $player     | The player's username                         |
| $message    | The exception message                         |
| $stacktrace | The exception stacktrace                      |

### `ban-error-uuid`

Displayed when the UUID cannot be retrieved for the player. This could be because the player does
not exist, there is a network error when connecting to Mojang's servers, or Mojang's servers are 
down.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |

### `ban-error-adding`

Displayed when an error occurred adding the ban to the database.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |
| $uuid     | The player's UUID                             |

### `ban-error-sql`

Displayed when an SQLException occurred adding the ban to the database.

Parameters:
| Param       | Description                                   |
|:------------|:----------------------------------------------|
| $type       | The type of the ban, either Network or Server |
| $player     | The player's username                         |
| $message    | The exception message                         |
| $stacktrace | The exception stacktrace                      |

### `ban-permanently-banned`

Displayed when a player has been permanently banned.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |
| $uuid     | The player's UUID                             |
| $reason   | The reason for the ban                        |

### `ban-temporarily-banned`

Displayed when a player has been temporarily banned.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $type     | The type of the ban, either Network or Server |
| $player   | The player's username                         |
| $uuid     | The player's UUID                             |
| $reason   | The reason for the ban                        |
| $duration | The duration of the ban                       |

### `unban-specify-player`

Displayed when no player has been specified in an unban command.

No parameters.

### `unban-bedrock-player-offline`

Displayed when trying to unban a Bedrock player that is offline.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $player   | The player's username                         |

### `unban-error-uuid`

Displayed when the UUID cannot be retrieved for the player. This could be because the player does
not exist, there is a network error when connecting to Mojang's servers, or Mojang's servers are 
down.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $player   | The player's username                         |

### `unban-error-removing`

Displayed when an error occurred removing the ban from the database.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $player   | The player's username                         |
| $uuid     | The player's UUID                             |

### `unban-error-sql`

Displayed when an SQLException occurred removing the ban from the database.

Parameters:
| Param       | Description                                   |
|:------------|:----------------------------------------------|
| $player     | The player's username                         |
| $message    | The exception message                         |
| $stacktrace | The exception stacktrace                      |

### `unban-unbanned`

Displayed when a player has been unbanned.

Parameters:
| Param     | Description                                   |
|:----------|:----------------------------------------------|
| $player   | The player's username                         |
| $uuid     | The player's UUID                             |

### `error-checking-ban`

Displayed when a player tries to connect to the server, but their ban status cannot be verified 
with the database.

No parameters.

# Parameters

Parameters can be displayed in the above messages by using the $ prefix. These will be replaced by the parameter value when the message is displayed.

# Minecraft formatting codes

Standard Minecraft formatting codes can be used with the & or § characters.

Colour codes:
| Code | Colour          | Code | Colour          |
|:-----|:----------------|:-----|:----------------| 
| &0   | Black           | &8   | Dark Grey       |
| &1   | Dark Blue       | &9   | Light Blue      |
| &2   | Dark Green      | &a   | Light Green     |
| &3   | Dark Turquoise  | &b   | Light Turquoise |
| &4   | Dark Red        | &c   | Light Red       |
| &5   | Dark Purple     | &d   | Light Purple    |
| &6   | Gold            | &e   | Yellow          |
| &7   | Light Grey      | &f   | White           |

Formatting codes:
| Code | Format        |
|:-----|:--------------|
| &l   | Bold          |
| &o   | Italic        |
| &n   | Underline     |
| &k   | Obfuscated    |
| &m   | Strikethrough |
| &r   | Reset         |