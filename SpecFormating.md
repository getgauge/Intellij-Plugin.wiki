```
<action id="Gauge.Format"
    class="com.thoughtworks.gauge.formatter.SpecFormatter"
    text="Spec Format" description="Format spec files">
<keyboard-shortcut first-keystroke="ctrl alt shift l" keymap="$default"/>
```
It registers `SpecFormatter` class for formatting gauge specifications. When this action is performed the plugin 
 requests `gauge` to format specifications. `gauge` format the current specification.
