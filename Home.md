# Welcome
Welcome to the serilog-settings-xml wiki. Please see sub pages for examples.

# Common Rules
1. Configuration has to be in one root element
```XML
<Serilog>
   ...
</Serilog>
```

2. You can use these configuration elements:
 - [Using](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Usings)
 - [LevelSwitches](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-MinimumLevel#controlled-by-switch)
 - [FilterSwitches](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Filters#filter-with-switch)
 - [MinimumLevel](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-MinimumLevel)
 - [Enrich](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Enrichers-&-Properties)
 - [Property](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Enrichers-&-Properties#property)
 - [Filter](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Filters)
 - [Destructure](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Destructure) 
 - [WriteTo](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Sinks) 
 - [AuditTo](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Audit) 

3. You can mix all configuration elements in the root element
```XML
<Serilog>
  <Using>Serilog.Sinks.File</Using>
  <WriteTo Name="File">
    <Path>/logs/file.log</Path>
  </WriteTo>
  <Using>Serilog.Expressions</Using>
  <Filter Name="ByExcluding">
    <Expression>Prop = 42</Expression>
  </Filter>
</Serilog>
```

4. XML tags and attributes are case-insensitive
```XML
<serilog>
  <using>Serilog.Sink.File</using>
  <filter name="File">
    <path>/logs/file.log</path>
  </filter>
</serilog>
```

5. The `Name` attribute of `Filter`, `Enrich`, `WriteTo`, `AuditTo` and `Destructure` corelates to the extension method you would call to configure that extension
```XML
<Serilog>
  <Using>Serilog.Enrichers.Thread</Using>
  <Enrich Name="WithThreadId" />
</Serilog>
```

6. All parameters you would pass to an extension method are nested tags inside the `Filter`, `Enrich`, `WriteTo`, `AuditTo` and `Destructure` tag
```XML
<Serilog>
  <Using>Serilog.Sinks.File</Using>
  <WriteTo Name="File">
    <Path>/logs/FileLog.log</Path>
    <RestrictedToMinimumLevel>Warning</RestrictedToMinimumLevel>
    <RollingInterval>Day</RollingInterval>
  </WriteTo>
</Serilog>
```

7. You can use `static properties` as values. Pattern: `<Namespace.Class>::<StaticProperty>, <Assembly>`
```XML
<Serilog>
  <Using>Serilog.Enrichers.Thread</Using>
  <Enrich Name="WithProperty">
    <Name>Serilog.Enrichers.ThreadNameEnricher::ThreadNamePropertyName, Serilog.Enrichers.Thread</Name>
    <Value>DefaultThread</Value>
  </Enrich>
</Serilog>
```

8. You also define `List` and `Array` parameters.
```XML
<Serilog>
  <Using>MyAssembly</Using>
  <WriteTo Name="MySink">
    <ArrayParam>
      <Item>1</Item>
      <Item>2</Item>
      <Item>3</Item>
    </ArrayParam>
  <WriteTo>
</Serilog>
```
Per rule 6, the tag `<ArrayParam>` is the name of a parameter of a WriteTo extension method called MySink.
Each `<Item>` will be an item in the array/list. (The name of the `<Item>` tag actually doesn't matter)

9. You can even define simple `Object` bindings as parameters
```XML
<Serilog>
  <Using>MyAssembly</Using>
  <WriteTo Name="MySink">
    <ObjectParam>
      <PropA>1</PropA>
      <PropB>Test</PropB>
      <PropC>true</PropC>
    </ObjectParam>
  <WriteTo>
</Serilog>
```