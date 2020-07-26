BesterBan has a configuration file, config.yml, that is used to connect BesterBan to your MySQL database and provide other options. Below is a list of options that can be set.

## `fallback-server`

**Default value:** lobby

Specifies what server the players will be sent to if they have received a server ban on the server they are currently on.

## `database`

Options for connecting to a MySQL database.

### `host`

**Default value:** localhost

The IP address of the database server.

### `port`

**Default value:** 3306

The port of the database server. The default MySQL port is 3306.

### `database`

**Default value:** minecraft

The name of the database to connect to.

### `table`

**Default value:** banned_players

The table name at which the list of banned players is stored.

### `username`

**Default value:** username

The username for the database.

### `password`

**Default value:** Password

The password for the database

## `bedrock-prefix`

**Default value:** *

If your server is Java only, you can ignore this option.

This is used to add Bedrock support to BesterBan, when Geyser and Floodgate are used. Floodgate adds a prefix before Bedrock usernames to differentiate them from Java usernames; this is usually a character that is illegal in Java usernames. Since only Bedrock usernames will be prefixed with this character, this can be used to determine if a player is a Bedrock or Java player, and generate a UUID accordingly.

If you have not changed your Floodgate configuration, the default value of this option should suffice.