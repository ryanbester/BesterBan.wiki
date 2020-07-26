This page will show you how to install and set up the BesterBan plugin.

# The database

Before installing BesterBan, it is recommended that you have a MySQL database set up, with a table to store the banned players. This table nedes to contain the following columns:

| Column name | Type                  |
|:------------|:----------------------|
| uuid        | TEXT NOT NULL         |
| date_banned | DATETIME NOT NULL     |
| expiry_date | DATETIME DEFAULT NULL |
| type        | TEXT NOT NULL         |
| server      | TEXT                  |
| reason      | TEXT NOT NULL         |
| appeal_id   | VARCHAR(8) NOT NULL   |
| banned_by   | TEXT NOT NULL         |

# The plugin

To install the BesterBan plugin, place the BesterBan JAR file into the plugins directory of your BungeeCord server. Run BungeeCord to generate the required BesterBan files, then stop it and move on to [configuration](../configuration). The configuration step is required to connect BesterBan to your database.