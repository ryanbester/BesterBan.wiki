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