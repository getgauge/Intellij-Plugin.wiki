IntelliJ provides a extension `completion.contributor` to enhance autocompletion for languages.
Read more about code completion [here](http://www.jetbrains.org/intellij/sdk/docs/reference_guide/custom_language_support/code_completion.html#contributor-based-completion).

This plugin provides auto completions for steps, concepts and parameters.

##### Completion Contributor

The class [` com.thoughtworks.gauge.autocomplete.StepCompletionContributor`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionContributor.java) is registered in the `plugin.xml` file as `completion.contributor` extension. This class implements IntelliJ's `CompletionContributor` class which provides a method to extend one or more `CompletionProvider`.

##### Completion Provider

The class [` com.thoughtworks.gauge.autocomplete.StepCompletionContributor`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionContributor.java) extends these following Completion provider classes :-
* [`StepCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionProvider.java)
* [`StaticArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StaticArgCompletionProvider.java)
* [`DynamicArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/DynamicArgCompletionProvider.java)
* [`ConceptStaticArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/ConceptStaticArgCompletionProvider.java)
* [`ConceptDynamicArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/ConceptDynamicArgCompletionProvider.java)   

###### StepCompletionProvider

This class implements IntelliJ's `CompletionPrivder` class. It adds completions to `ComplitionContributor` which finally provides that completions to IntelliJ.
Finding all steps and concepts in project happens in two parts :

* To get all the steps and concepts it makes a request to gauge for all available steps and concepts.
* To get implemented but not used steps it scans all `java` source files for `Step` annotation.

After getting all the steps and concepts It replaces the prefix, adds InsertHandler to change parameters name add completions in resultSet.

###### StaticArgCompletionProvider

To provide static args completion it finds all static parameters used in that spec file and adds it to resultSet.

###### DynamicArgCompletionProvider

To provide dynamic args completion it gets the table from spec and adds all headers of table in resultSet.

###### ConceptStaticArgCompletionProvider

To provide ConceptStatic args completion it finds all ConceptStatic parameters used in that concept file and adds it to resultSet.

###### ConceptDynamicArgCompletionProvider

To provide ConceptDynamic args completion it finds all ConceptDynamic parameters used in that concept file and adds it to resultSet.