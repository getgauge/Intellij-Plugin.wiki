IntelliJ provides a extension `completion.contributor` to enhance autocompletion for languages.


This plugin provides auto completions for steps, concepts and parameters.

##### Completion Contributor

The class [` com.thoughtworks.gauge.autocomplete.StepCompletionContributor`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionContributor.java) is registered in `plugin.xml` file as `completion.contributor` extension. This class implements IntelliJ's `CompletionContributor` class which provides a method to extend one or more `CompletionProvider`.

##### Completion Provider

The class [` com.thoughtworks.gauge.autocomplete.StepCompletionContributor`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionContributor.java) extends these following Completion provider classes :-
* [`StepCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StepCompletionProvider.java)
* [`StaticArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/StaticArgCompletionProvider.java)
* [`DynamicArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/DynamicArgCompletionProvider.java)
* [`ConceptStaticArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/ConceptStaticArgCompletionProvider.java)
* [`ConceptDynamicArgCompletionProvider`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/autocomplete/ConceptDynamicArgCompletionProvider.java)   
