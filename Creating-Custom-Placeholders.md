> [!CAUTION]
> This page is not yet complete, and further details will be added.

skript-placeholders provides the ability to create custom placeholders that can be used with other plugins with placeholder support.

## Creating a Custom PlaceholderAPI Placeholder

For this addon, PlaceholderAPI placeholders are broken up into two parts: the `prefix` and the `identifier`. These two parts are separated by the first underscore in a placeholder. The `prefix` also represents the name of expansion that will appear in PlaceholderAPI. Given a placeholder like `skriptplaceholders_name`, `skriptplaceholders` is the prefix, and `name` is the identifier.

To create a custom PlaceholderAPI placeholder, you must use the following structure pattern to declare the prefix:
```applescript
pattern here
```

## Creating a Custom MVdWPlaceholderAPI Placeholder
