### PlaceholderAPI Documentation

**Getting the Value of a Placeholder**

If you want to get the value of a placeholder, use the value of placeholder expression.
```
[the] ([value of] placeholder[s]|placeholder [value] [of]) %strings% [from %players%]
parse placeholder[s] %strings% [(for|as) %players%]

send "Your Ping: %placeholder ""player_ping"" from player%"
```

Note: If you don't specify the player(s), it will default to the player/executor.

**Registering Placeholders**

To register a placeholder, use the Placeholder Request Event.
```
[on] (placeholder[api]|papi) request with [the] prefix %string%
```

In a placeholder, there are two parts: the **prefix** and the **identifier**
The first part is the prefix, and the second part is the identifier (**PREFIX_IDENTIFIER**).

With the event, you declare the prefix, but you still need to set the identifier.
To do that, use the Placeholder Identifier expression.
```
[the] [(placeholder[api]|papi)] identifier
```

In the event, you can check for the identifier by writing:
```
if the identifier is "health":
```

Now that you have a prefix and an identifier, you are ready to set the result.
To set a result, you must use the Placeholder Result expression.
```
[the] [(placeholder[api]|papi)] result

set the result to "VALUE OF PLACEHOLDER"
```

Let's say that we want to make a placeholder for the player's health, we could do:

```
on placeholder request with prefix "skript":
	if the identifier is "health": # The placeholder would be skript_health
		set the result to player's health
```

Additionally, you can get the prefix if you ever need to with the Placeholder Prefix expression.
```
[the] [(placeholder[api]|papi)] (prefix|placeholder)
```

If you have any questions, feel free to ask here or in the Skript Chat discord.