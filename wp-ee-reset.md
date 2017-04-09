The `wp ee reset` command is for resetting the Event Espresso plugin.  It is useful when Event Espresso is installed on a testing site and resetting the state of the plugin on that site is needed for testing.

There is one optional argument for use with this command, `type` and that is used to indicate what type of reset you want to do.  Usage of this command would be like this:

```
wp ee reset --type=full
```

Here's the various types of resets that are available.

| Type | Description |
|-----|-------------|
| full | This will remove all data, delete custom Event Espresso tables, and deactivate the Event Espresso plugin.
| fresh | This will restore all EE related data to its fresh activation state and leave the plugin active.
| reservations | `Default` This resets all ticket and datetime reservation counts to 0.
| caps | This resets all Event Espresso capabilities to their default.