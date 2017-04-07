This is a **subcommand** for [`wp ee scaffold`](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold).

This subcommand generates the files and code for the admin component of an existing Event Espresso add-on.

> **Note:** Be aware that currently, while this subcommand will generate the component files, it will not automatically register the related entries in the options array for the call to `EE_Addon::register` in the main addon class.  That is something that will have to be done manually.  However this command will printout what it is you need to add.

## Required Arguments

| argument | description
| ----------- | ------------------ |
`addon-slug` | This indicates what add-on you want the admin pages generated for. So if your EE add-on is located in the `eea-my-new-addon` directory, the slug would be `my-new-addon`.

Example:

```
wp ee scaffold admin_pages my-new-addon
```

## Optional Arguments

These arguments aren't required as there will be defaults used.  However, it means less work for you after the files and code is generated if you fill them out.

The number of arguments here can be intimidating, fortunately `wp-cli` has the ability to prompt you for values.  You can add the `--prompt` flag when executing this command and you'll be prompted for what you want to add to each value.  For example:

```
wp ee scaffold admin_pages --prompt
```

### Associative Arguments

All the arguments listed below are associative arguments that can follow the usual wp-cli structure.  So as an example to indicate what you want to use as the admin pages slugs you'd do this:

```
wp ee scaffold admin_pages my-addon-slug --admin_pages=settings, other-settings
```

| argument |  description |
| ---------|  ------------|
|`admin_pages`| A comma-delimited list of slugs representing admin pages you'd like to generate files and classes for. If you don't include this argument, then the admin pages will use the slug from the addon base.
|`addon_author` |  Don't be shy, let the world know you wrote this thing!  This will be used in the class header phpdocs.

### Flag Arguments

All the arguments below are flags that don't have a value but their presence indicates you want the corresponding action.  So for example to use the `force` flag you'd do something like this:

```shell
wp ee scaffold admin_pages my-new-addon --force
```

| Flag | Description|
|-----|--------------|
`force` | This indicates to overwrite any existing files when creating the scaffold.

