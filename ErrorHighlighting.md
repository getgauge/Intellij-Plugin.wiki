```
<annotator language="Specification" implementationClass="com.thoughtworks.gauge.annotator.StepAnnotator"/>
<annotator language="Concept" implementationClass="com.thoughtworks.gauge.annotator.StepAnnotator"/>
<annotator language="JAVA" implementationClass="com.thoughtworks.gauge.annotator.ParamAnnotator"/>
```
This code snippet register these classes as annotators. These classes annotates a step if it is not implemented.
It also annotates the implemented method if the number of parameters in step definition and implementation are not equal.
