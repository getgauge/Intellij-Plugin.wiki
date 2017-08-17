Welcome to the Gauge IntelliJ-Plugin wiki! Here we keep technical information and concepts about Gauge IntelliJ-Plugin. To know more about IntelliJ plugins refer to this [link](http://www.jetbrains.org/intellij/sdk/docs/basics/types_of_plugins.html).

Every IntelliJ plugins contain a [`plugin.xml`](https://github.com/getgauge/Intellij-Plugin/blob/master/resources/META-INF/plugin.xml) file which contains all the meta info and configurations about the plugin. To know more refer [this](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_configuration_file.html). All the [extensions](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_extensions_and_extension_points.html) and [actions](http://www.jetbrains.org/intellij/sdk/docs/basics/plugin_structure/plugin_actions.html) are registered in this file.

**Setup for development**

###### prerequisites
* Java 8
* IntelliJ-Idea CE/UL 2017
* Gradle

To know more about `gradle` integration refer [this](http://www.jetbrains.org/intellij/sdk/docs/tutorials/build_system.html).
###### Steps

* Install `Grammar Kit` , `PsiViewer` and `Jflex` plugins in IntelliJ.
* Open the `IntelliJ-Plugin`  project in idea. `gradle` will automatically resolve the dependencies.
* To run Idea with this plugin install run `IntelliJ-Plugin [runIdea]` run configuration. It will launch a new instance of Idea with this plugin installed.
* To debug this plugin put breakpoints where needed and run `IntelliJ-Plugin [runIdea]` run configuration in debug mode.




**What's there in this plugin ?**
* [Syntax Highlighting](SyntaxHighlighting)
* [Creating a new Project](ProjectCreation)
* [AutoCompletion of Steps and concepts](AutoCompletion)
* [Error Highlighting(Annotating)](ErrorHighlighting)
* [Quick fix of unimplemetned steps]()
* [Refactoring steps]()
* [Extract steps to concept]()
* [Browser preview of specs]()
* [Formating Specs]()
* [Execution of Specs and Scenarios]()
* [Find usages of Steps and concpets]()
* [Navigation from step to implementation]()
