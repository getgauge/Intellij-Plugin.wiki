# **Syntax Highlighting**

When a file is opened in IntelliJ it checks the extension of file an activate the coresponding plugin.

The class `com.thoughtworks.gauge.language.SpecFileTypeFactory` is registered in `plugin.xml` file of this plugin. It tells InteliJ about the supported file types by the plugin. This plugin supoorts `.spec`, `.md`, and `.cpt` extension. For more about IntelliJ file types Refer [this](http://www.jetbrains.org/intellij/sdk/docs/tutorials/custom_language_support/language_and_filetype.html).

**How it Works?**
