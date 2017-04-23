If you haven't yet, you can read more about installing this package via the [README.md file](https://github.com/nerrad/wp-cli-event-espresso).

If you are not familiar with `WP_CLI` then [head on over here first](https://wp-cli.org).

Before you get started with this package its important to note that it requires Event Espresso to be installed (and active) on the WordPress site you are running these commands in the context of.  If you don't already have Event Espresso installed, no worries, here's a command to get you going.

```shell
wp plugin install https://github.com/eventespresso/event-espresso-core/archive/master.zip --activate
```

> Note: in the example above we're using the master branch, but you can do the same from a release tag or specific branch as well.

Here's a list of commands available to you.  Each main command is its own page and subcommands will be listed on that page.

| Command | Subcommands | About
|--------|------------|---------|
[`wp ee scaffold`](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold) | [addon](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold) | Generates a scaffold for an EE addon.
|  | [admin_pages](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-admin_pages) | Generates the scaffold for EE Add-on Admin Pages.
|  | [config](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-config) | Generates the scaffold for the EE Add-on config class.
|  | [tests](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-tests) | Generates the scaffold for the EE add-on tests boilerplate.
|  | [module](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-module) | Generates the scaffold for the EE Add-on modules.
|  | [widget](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-widget) | Generates the scaffold for the EE Add-on widgets.
|  | [shortcode](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold-shortcode) | Generates the scaffold for EE Add-on shortcodes.
| [`wp ee reset`](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-reset) |  | This performs a variety of different types of resets on Event Espresso data and state.