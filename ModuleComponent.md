```
<module-components>
    <component>
        <implementation-class>com.thoughtworks.gauge.GaugeModuleComponent</implementation-class>
    </component>
</module-components>
```

The class [com.thoughtworks.gauge.GaugeModuleComponent](https://github.com/getgauge/Intellij-Plugin/blob/master/src/com/thoughtworks/gauge/GaugeModuleComponent.java) tells IntelliJ that what it needs to do when a Gauge Module is added or removed. When a `GaugeModule` is added it creates a `GaugeService` for the module and stores that.