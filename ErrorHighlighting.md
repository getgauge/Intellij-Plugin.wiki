Highlighting and annotating the code based on some specific rules are done by `Annotators` in IntelliJ. To know more about annotators refer [this](http://www.jetbrains.org/intellij/sdk/docs/reference_guide/custom_language_support/syntax_highlighting_and_error_highlighting.html#annotator).

IntelliJ provides [`Annotator`](https://upsource.jetbrains.com/idea-ce/file/idea-ce-d00d8b4ae3ed33097972b8a4286b336bf4ffcfab/platform/analysis-api/src/com/intellij/lang/annotation/Annotator.java) interface for it. A plugin can register more than one annotators.

This plugin uses two annotators for annotating `Spec` , `Concpet` and `Java Parameters`.
The annotator Classes [`StepAnnotator`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/annotator/StepAnnotator.java) and [`ParamAnnotator`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/annotator/ParamAnnotator.java) are registered in `plugin.xml` as `annotator` extension.
Class [`StepAnnotator`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/annotator/StepAnnotator.java) is used for annotating both `Spec` and `Concpets`.

##### Examples:

Annotating an unimplemented step -

![unimplemented](images/unimplemented.png)

Annotating paramter count mismatch in step definition and implementation-

![parameter count mismatch](images/parameter_count_mismatch.png)


##### StepAnnotator
The class [`StepAnnotator`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/annotator/StepAnnotator.java) implements IntelliJ `Annotator` class which provides a method `annotate`. This class creates two type of annotations -
* Blank Step
* Undefined Step

It checks if a step is empty then it annotate that line and shows a error `Step should not be blank`.
If a step is not implemented it creates a error saying `Undefined Srep` and register a quick fix for it. Quick fix for a step is described in [Quick fix of unimplemetned steps](Quickfix) section.

##### ParamAnnotator

The class [`ParamAnnotator`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/annotator/ParamAnnotator.java) annotates the java implemtation of step if there is a mismatch between step params ans implementation params.
It gets all step and matches the current steps parameters. 

 