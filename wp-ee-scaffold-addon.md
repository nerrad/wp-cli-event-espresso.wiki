This is a **subcommand** for [`wp ee scaffold`](https://github.com/nerrad/wp-cli-event-espresso/wiki/wp-ee-scaffold).

This subcommand generates the files and code for an entire add-on scaffold.

## Required Arguments

| argument | description
| ----------- | ------------------ |
`addon-slug` | This is used to generate the filenames and references for your addon.

Example:

```
wp ee scaffold addon my-new-addon
```

## Optional Arguments

These arguments aren't required as there will be defaults used.  However, it means less work for you after the files and code is generated if you fill them out.

The number of arguments here can be intimidating, fortunately `wp-cli` has the ability to prompt you for values.  You can add the `--prompt` flag when executing this command and you'll be prompted for what you want to add to each value.  For example:

```
wp ee scaffold addon --prompt
```

### Associative Arguments

All the arguments listed below are associative arguments that can follow the usual wp-cli structure.  So as an example to indicate what you want to use as a title you'd do something like this:

```
wp ee scaffold addon my-addon-slug --addon_title="My Great EE Addon"
```

| argument |  description |
| ---------|  ------------|
`addon_title`| What is used to refer to the add-on as its official title.
|`addon_description` | What is used to describe the add-on and its purpose. This will be used in the add-ons plugin header.
|`addon_author` |  Don't be shy, let the world know you wrote this thing!  This will be used in phpdocs, the README.md file, the plugin header etc.)
|`addon_author_uri` | What to link the author name to.
|`addon_uri` | Where people can find out more information about your great add-on.
|`core_version_required` | This is the minimum required version of Event Espresso core for your add-on (eg 4.9.36). If you don't set this, then the minimum required version will be whatever the current version of Event Espresso is on the site you are running this command on.
|`namespace`| Request the registration of a namespace.  This will attach the namespace you give to the plugin directory as its root.  An example would be `--namespace="EventEspresso\\MyNewAddon"`

### Flag Arguments

All the arguments below are flags that don't have a value but their presence indicates you want the corresponding action.  So for example to use the `skip_tests` flag you'd do something like this:

```shell
wp ee scaffold addon my-new-addon --skip_tests
```

| Flag | Description|
|-----|--------------|
`skip_tests` | Will skip creating the tests folder.  By default this gets created.
`force` | This indicates to overwrite any existing files when creating the scaffold.
`include_config` | This indicates you want to include a config class for the add-on. 


### Component Arguments

The `wp ee scaffold addon` command is the command for building the entire add-on scaffold.  Although there are other scaffold command for building individual components on an _existing_ add-on, it is advantageous to request specific components to be built when building the initial add-on because then they will be registered correctly in the Add-on's main file and you won't have to add that yourself.  As components are built they will be added to this list.

Component arguments are registered the same as associative arguments

| component | argument | Description|
|-----------|----------|------------|
| Admin | `admin_pages`| A comma delimited list of slugs you want to serve as the base for building the admin pages scaffold for the add-on.
| Module | `module` | A comma delimited list of slugs you want to serve as the base for building a scaffold for modules in the add-on.
| Widget | `widget` | a comma delimited list of slugs you want to serve as the base for building a scaffold for widgets implemented by the add-on.
| Shortcode | `shortcode` | a comma delimited list of slugs you want to serve as the base for building a scaffold for shortcodes implemented by the add-on.


