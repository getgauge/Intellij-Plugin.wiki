This plugin uses `flex` to parse the gauge specification and concept files. The files [SpecLexer](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/lexer/_SpecLexer.flex) and [ConceptLexer](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/lexer/_ConceptLexer.flex) defines the grammar.
```
<lang.parserDefinition language="Specification"
                               implementationClass="com.thoughtworks.gauge.parser.SpecParserDefinition"/>
<lang.parserDefinition language="Concept"
                               implementationClass="com.thoughtworks.gauge.parser.ConceptParserDefinition"/>
```