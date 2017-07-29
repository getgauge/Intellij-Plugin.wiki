```
<module-components>
    <component>
        <implementation-class>com.thoughtworks.gauge.GaugeModuleComponent</implementation-class>
    </component>
</module-components>
```

This code snippet in plugin.xml part defines the type of module. It tells IntelliJ to define a Gauge module. The class [com.thoughtworks.gauge.GaugeComponent](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/GaugeComponent.java) tells IntelliJ that what it needs to do when a Gauge Module is added or removed. It holds the code to crete `Gauge Service`, validating `Gauge Module`.