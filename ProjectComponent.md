## Project Component

```
<project-components>
    <component>
        <implementation-class>com.thoughtworks.gauge.GaugeComponent</implementation-class>
    </component>
</project-components>
```

This code snippet in `plugin.xml` part defines the type of Project. It tells `IntelliJ` to define a `GaugeProject`. The class [`com.thoughtworks.gauge.GaugeComponent`](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/GaugeModuleComponent.java) tells IntelliJ that what it needs to do when a `GaugeProject` is opened or closed.