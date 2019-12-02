# Parsing Placeholders

If you want to get the value of a placeholder, use the value of placeholder expression.
This expressions parses placeholders for both PlaceholderAPI and MVdWPlaceholderAPI.
```
[the] ([value of] placeholder[s]|placeholder [value] [of]) %strings% [from %players%]
parse placeholder[s] %strings% [(for|as) %players%]

send "Your Ping: %placeholder ""player_ping"" from player%" # PlaceholderAPI Example
send "Your Ping: %placeholder ""{ping}"" from player%" # MVdWPlaceholderAPI Example

set {_pings::*} to placeholder "player_ping" and "{ping}" from all players 
# You can also get the values of multiple placeholders or just one placeholder from multiple players.
# This example would add each player's ping to the list twice.
```

Placeholders from **PlaceholderAPI** must be formatted like "player_ping" or "%%player_ping%%" (using no ends or using percent signs)

Placeholders from **MVdWPlaceholderAPI** must be formatted like "{ping}" (using curly brackets)

_Note: If you don't specify the player(s), it will default to the player/executor._

If you have any questions, feel free to ask here or in the Skript Chat discord.