Developing additional commands and subcommands for this package is intended to be straightforward.  This gives a general overview of the structure.

## Overall structure/architecture.

The package has a main class namespaced as `Nerrad\WPCLI\EE\Loader` that has the following concerns:

1. Discovery of _base commands_ for the package in the `src/commands` folder.
2. Loading each discovered command class.
3. Invoking the base command `command` method which takes care of registering the command (and any subcommands) with `WP_CLI`

Classes and Logic are organized into the following structure:

## Base Commands

A "base command" is a top level command in the `wp ee` namespace.  An example of a base command is `wp ee scaffold`.  To create a new base command, you:

- create a class that at a minimum implements `\Nerrad\WPCLI\EE\interfaces\BaseCommandInterface`
- add the class to the `\Nerrad\WPCLI\EE\commands` namespace.
- add the class file to the `src/commands` folder.

An example base command class is `src/commands/AddonScaffold.php`

## Sub Commands

In this package, sub commands are derived from components that at a minimum implement `\Nerrad\WPCLI\EE\interfaces\CommandInterface`.

The registration of sub commands happens as a part of the logic invoked when a _base command_ extends the `\Nerrad\WPCLI\EE\abstracts\CommandWithComponents` abstract and implement any specific component types associated with that base command.

## Components

Components are the containers for logic related to execution of subcommands for a component type. They are auto-discovered by _base commands_ that implement the `CommandWithComponents` abstract and use the `ComponentManager` to discover, register and execute logic found in each component. 

Every component at a minimum:

- should be registered to the `Nerrad\WPCLI\EE\services\components` namespace.
- should implement `ComponentInterface`
- should implement `CommandInterface` if they provide subcommand logic.
- should import the `ArgumentParserTrait` for parsing any incoming arguments (if they are implementing the CommandInterface`

In addition to this, components may import traits and implement interfaces that are connected with the component type they represent.  For instance, the `AdminPages` component:

- implements `ComponentHasScaffoldInterface` which indicates its a scaffold component.
- implements `ScaffoldCommandInterface` which indicates it is a subcommand for the scaffold base command.
- imports `ComponentScaffoldTrait` methods that are for the scaffold command.
- imports `ScaffoldFiles` which contains methods for the logic pertaining to files for scaffolds.

Any other component that would be a scaffold type component would do the same as the `AdminPages` component.

## Component Type

One of the entities that helps the ComponentManager parse and invoke discovered components correctly is the `\Nerrad\WPCLI\EE\ComponentType` class. The class uses/exposes constants to define types (eg `\Nerrad\WPCLI\EE\ComponentType::SCAFFOLD`).  The component manager uses the methods in this class to correctly invoke component methods according to their type for any base command that interacts with components.
