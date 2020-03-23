To register a placeholder, use the MVdW Placeholder Request Event.
```
[on] mvdw[ ](placeholderapi [placeholder]|placeholder) request (for|with) [the] placeholder %string%
```

Placeholders from MVdWPlaceholderAPI only have one part, so there is no need to check for any sort of identifier.

Once you have the main event down, you must set the result for the placeholder to have a value.
To set a result, you must use the MVdW Placeholder Result Expression.
It also possible to reset/clear the result by doing ``reset the result``.
```
[the] [mvdw[ ][placeholder[api]]] result

set the result to "VALUE OF PLACEHOLDER"
```

Let's say that we want to make a placeholder for the player's health. We could do:
```
on mvdw placeholder request for placeholder "custom_health": # The placeholder would be custom_health
	set the result to player's health
```

Additionally, you can get the placeholder if you ever need to with the MVdW Placeholder Expression.
```
[the] [mvdw[ ][placeholder[api]]] placeholder
```

If you have any questions, feel free to ask here or in the Skript Chat discord.