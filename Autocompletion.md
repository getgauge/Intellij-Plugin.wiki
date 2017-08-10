```
<completion.contributor language="Specification" 
                  implementationClass="com.thoughtworks.gauge.autocomplete.StepCompletionContributor"
                  order="first,before liveTemplates"/>
<completion.contributor language="Concept"
                  implementationClass="com.thoughtworks.gauge.autocomplete.StepCompletionContributor"
                  order="first,before liveTemplates"/>
```

This registers `StepCompletionContributor` class for providing autocomplete. When this action is performed plugin request `gauge` for all the steps and concepts then it provide the appropriate completions according to the current prefix.

`StepCompletionContributor`  extends other provider to get completions.
* StepCompletionProvider
* StaticArgcomletionProvider
* DynamicArgCompletionProvider
* ConceptStaticArgcomletionProvider
* ConceptDynamicArgCompletionProvider