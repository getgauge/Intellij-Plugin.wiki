Welcome to the Gauge IntelliJ-Plugin wiki! Here we keep technical informations and concepts about Gauge IntelliJ-Plugin. To know more about IntelliJ plugins refer to this [link](http://www.jetbrains.org/intellij/sdk/docs/basics/types_of_plugins.html).

Every IntelliJ plugins contains a [`plugin.xml`](https://github.com/getgauge/Intellij-Plugin/blob/master/resources/META-INF/plugin.xml) file which contains all the meta info and configurations about the plugin. To know more refer [this](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_configuration_file.html). All the [extensions](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_extensions_and_extension_points.html) and [actions](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_actions.html) are registered in this file.

## Components of Plugin

* [Project Component](ProjectComponent)
* [Module Component](ModuleComponent)
* [Registering File Type](RegisterFileType)
* [Syntax Highlighting](SyntaxHighlighting)
* [Error Highlighting](ErrorHighlighting)
* [Formating Specification](SpecFormating)
* [Autocomplete Steps and concepts](Autocompletion)