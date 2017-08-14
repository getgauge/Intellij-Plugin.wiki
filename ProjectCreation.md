When IntelliJ is asked to create a new project it lists all the plugins which can create a project.

Example:
    ![new Project](images/new_project.png)

Each IntelliJ plugin which supports a new project implement IntelliJ's `ModuleType` class. This plugin has [`com.thoughtworks.gauge.module.GaugeModuleType`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/module/GaugeModuleType.java) class which implements `ModuleType<GaugeModuleBuilder>` class.
IntelliJ asks  plugin's modules type for a `ModuleBuilder` using that it setup a new Project. To know mpre about `ModuleType` and `ModuleBuilder` refer [this](http://www.jetbrains.org/intellij/sdk/docs/tutorials/project_wizard/module_types.html).

##### ModuleType

The class [`com.thoughtworks.gauge.module.GaugeModuleType`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/module/GaugeModuleType.java) is registered in this plugin's []`plugin.xml`](https://github.com/getgauge/Intellij-Plugin/blob/master/resources/META-INF/plugin.xml) file as a `moduleType` extension. It provides project Icon, module name and ModuleBuilder for Gauge project when asked by IntelliJ.

##### ModuleBuilder

The class [`com.thoughtworks.gauge.module.GaugeModuleBuilder`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/module/GaugeModuleBuilder.java) is the one who creates a new project  a new Gauge project in IntelliJ. When it is asked to create a new Gauge project it asks runs a `gauge init java` command as a process to create a new project.
Before running the `gauge` command it checks if `gauge` is installed or not, If it is not installed it throws [`GaugeNotFoundException`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/exception/GaugeNotFoundException.java).
While creating the project if does not find `gauge-java` plugin, it tries to install that and inform user about it. Once the project is created successfully it informs user about it.
uly   
