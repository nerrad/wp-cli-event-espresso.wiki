The `wp ee scaffold` command is for generating files and code to serve as a base for building a new Event Espresso Add-on.  Event Espresso has a rich add-on api that makes extending its functionality easier for developers but it's nice to be able to save the time building the necessary files.

You can read more about the Event Espresso Add-on api [here](https://github.com/eventespresso/event-espresso-core/tree/master/docs/D--Addon-API).

In order to use this command you need to include one of the following subcommands:

| Subcommand | Usage | Description|
|------------|-------|------------|
`addon` | `wp ee scaffold addon slug-for-your-addon` | Generates the files and code for an entire add-on scaffold.
`admin_pages` | `wp ee scaffold admin_pages slug-for-your-addon` | Generates the files and code for admin pages to add to an already existing `eea-slug-for-your-addon` EE add-on.
`config` | `wp ee scaffold config slug-for-your-addon` | Generates the files and code for the config class for an already existing `eea-slug-for-your-addon` EE add-on.
`tests` | `wp ee scaffold tests slug-for-your-addon` | Generates the tests boilerplate for an already existing `eea-slug-for-your-addon` EE add-on.
`module` | `wp ee scaffold module slug-for-your-addon` | Generates the files and code for the modules on an already existing `eea-slug-for-your-addon` EE add-on.
`widget` | `wp ee scaffold widget slug-for-your-addon` | Generates the files and code for the widgets on an already existing `eea-slug-for-your-addon` EE add-on.
`shortcode` | `wp ee scaffold shortcode slug-for-your-addon` | Generates the files and code for the shortcodes on an already existing `eea-slug-for-your-addon` EE add-on.