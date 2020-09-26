# Registering Placeholders through PlaceholderAPI

_Note: In this section, PlaceholderAPI will commonly be referred to as PAPI_

To register a placeholder through PAPI, you can listen to the `PlaceholderAPI Request Event` in your scripts.
The syntax for that event is as follows:
```yaml
(placeholder[ ]api|papi) [placeholder] request (for|with) [the] prefix[es] %strings%
```

Every PAPI placeholder has two parts: a prefix and an identifier. Together, they look like `PREFIX_IDENTIFIER`.
In most cases, the prefix is of the purpose of the placeholder (e.g. `skript_` or `player_`).

```yaml
on placeholderapi placeholder request for the prefix "custom":
```

TIP: If you want, you can listen to multiple prefixes in the same event.

In the above snippet, we're listening for a prefix, but we also need to check the identifier.
We can do so by using the `placeholder identifier expression`. The syntax for that expression is as follows:
```yaml
[the] [[event(-| )]placeholder] identifier
```

```yaml
on placeholderapi placeholder request for the prefix "custom":
  if the identifier is "message": # The placeholder would be 'custom_message'
```

Now that we're checking the prefix and the identifier, we can return a result for that placeholder.
To return a result for a placeholder, you can use the `placeholder result expression`. The syntax for that expression is as follows:
```yaml
[the] [[event(-| )]placeholder] result
```

```yaml
on placeholderapi placeholder request for the prefix "custom":
  if the identifier is "message": # The placeholder would be 'custom_message'
    set the result to "Hey there %player%!"
```

In the above snippet, we're registering a PAPI placeholder named `custom_message`. When used, that placeholder will return the result "Hey there %player%!" (where %player% is replaced with the name of player the placeholder is being requested for).

## Checking a player's online status

In some cases, you might want to return a different result for a placeholder whether the player is online or offline.
Really, it's quite simple. All you need to do is use the `is online` condition.

```yaml
on placeholderapi placeholder request for the prefix "status":
  if the identifier is "online": # The placeholder would be 'custom_message'
    if the player is online:
      set the result to "%player% is online!"
    else:
      set the result to "%player% is offline!"
```

# Registering Placeholders through MVdWPlaceholderAPI

Registering placeholders through MVdWPlaceholderAPI is a bit simpler than PlaceholderAPI. This is because MVdW's placeholders only have one part.
To register a placeholder, you can listen to the `MVdWPlaceholderAPI Request Event`. The event syntax is as follows:

```yaml
mvdw[ ](placeholder[ ]api [placeholder]|placeholder) request (for|with) [the] placeholder[es] %strings%
```

TIP: If you want, you can listen to multiple placeholders in the same event.

There is no need to check the identifier since, like said before, these placeholders only have one part.

```yaml
on mvdw placeholder request for the placeholder "custom_hey": # The placeholder would be '{custom_hey}'
```

Now that you're listening to the placeholder, all you need to do is set a result. This can be done through the `placeholder result expression`.
The syntax for that expression is as follows:
```yaml
[the] [[event(-| )]placeholder] result
```

```yaml
on mvdw placeholder request for the placeholder "custom_hey":
  set the result to "Hey there %player%!"
```

In the above snippet, we're registering a MVdW placeholder named `custom_message`. When used, that placeholder will return the result "Hey there %player%!" (where %player% is replaced with the name of player the placeholder is being requested for).

# Additional Information

The result of a placeholder request can also be reset. All you need to do is run `reset the result`.

Two other expressions to get the `placeholder` and `placeholder prefix` exist too. These may not be super useful, but they are there if you need them. The syntax for these expressions is as follows:
```yaml
[the] [event(-| )]placeholder
[the] [[event(-| )]placeholder] prefix
```

### If you have any questions, feel free to ask here or in the Skript Chat discord.


