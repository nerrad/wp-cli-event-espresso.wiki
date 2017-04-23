This is a **subcommand** for [`wp ee scaffold`](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold).

This subcommand generates the files and code for the tests boilerplate of an existing Event Espresso add-on.

## Required Arguments

| argument | description
| ----------- | ------------------ |
`addon-slug` | This indicates what add-on you want the test boilerplate generated for. So if your EE add-on is located in the `eea-my-new-addon` directory, the slug would be `my-new-addon`.

Example:

```
wp ee scaffold tests my-new-addon
```

## Optional Arguments

These arguments aren't required as there will be defaults used.  However, it means less work for you after the files and code is generated if you fill them out.

Arguments can be hard to remember, fortunately `wp-cli` has the ability to prompt you for values.  You can add the `--prompt` flag when executing this command and you'll be prompted for what you want to add to each value.  For example:

```
wp ee scaffold tests --prompt
```

### Associative Arguments

All the arguments listed below are associative arguments that can follow the usual wp-cli structure.  As an example

```
wp ee scaffold tests my-addon-slug --addon_author="Your Name"
```

| argument |  description |
| ---------|  ------------|
|`addon_author` |  Don't be shy, let the world know you wrote this thing!  This will be used in the class header phpdocs.

### Flag Arguments

All the arguments below are flags that don't have a value but their presence indicates you want the corresponding action.  So for example to use the `force` flag you'd do something like this:

```shell
wp ee scaffold tests my-new-addon --force
```

| Flag | Description|
|-----|--------------|
`force` | This indicates to overwrite any existing files when creating the scaffold.

