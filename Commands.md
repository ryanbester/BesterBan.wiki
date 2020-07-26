Below are the commands you can use to ban or unban players with BesterBan.

# Commands

## `/networkban`

Bans a player from the whole network permanently.

**Usage:** `/networkban <player> <reason>`

**Permission:** `besterban.networkban`

## `/serverban`

Bans a player from a server permanently.

**Usage:** `/serverban <player> <server> <reason>`

**Permission:** `besterban.serverban`

## `/tempnetworkban`

Bans a player from the whole network temporarily.

**Usage:** `/tempnetworkban <player> <duration> <reason>`

**Permission:** `besterban.tempnetworkban`

## `/tempserverban`

Bans a player from a server temporarily.

**Usage:** `/tempserverban <player> <server> <duration> <reason>`

**Permission:** `besterban.tempserverban`

## `/unban`

Unbans a player from the whole network, or from a certain server if a server is specified.

**Usage:** `/unban <player> [server]`

**Permission:** `besterban.unban`

# Parameters

## Player

The player can either be specified by their username, or by their XUID for Bedrock players. The username will work for Java players at all times, and for Bedrock players while they're online. To specify a Bedrock player that is offline, use the XUID format (`x:[hex XUID]`).

## Duration

The duration is specified as a number followed by a letter, with the letter denoting the unit. The following units can be used:

| Letter | Unit       |
|:-------|:-----------|
| s      | Seconds    |
| m      | Minutes    |
| h      | Hours      |
| d      | Days       |
| w      | Weeks      |
| f      | Fortnights |
| y      | Years      |
| c      | Centuries  |