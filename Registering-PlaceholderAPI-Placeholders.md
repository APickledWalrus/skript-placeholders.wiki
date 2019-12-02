# Registering PlaceholderAPI Placeholders

To register a placeholder, use the PlaceholderAPI Placeholder Request Event.
```
[on] (placeholderapi|papi) [placeholder] request (with|for) [the] prefix %string%
```

In a placeholder, there are two parts: the **prefix** and the **identifier**
The first part is the prefix, and the second part is the identifier (**PREFIX_IDENTIFIER**).
It is possible for the identifier to contain underscores, so you could have a placeholder like **user_hasrank_admin**.

With the event, you are checking for the prefix, but you still need to check for the identifier.
To do that, use the PlaceholderAPI Placeholder Identifier Expression.
```
[the] [(placeholder[api]|papi)] identifier
```

In the event, you can check for the identifier by doing:
```
if the identifier is "health":
```

Now that you have a prefix and an identifier, you are ready to set the result.
To set a result, you must use the PlaceholderAPI Placeholder Result Expression.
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

Additionally, you can get the prefix if you ever need to with the PlaceholderAPI Placeholder Prefix Expression.
```
[the] [(placeholder[api]|papi)] (prefix|placeholder)
```

If you have any questions, feel free to ask here or in the Skript Chat discord.