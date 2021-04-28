# Filter
```XML
<Serilog>
  <Using>Serilog.Expressions</Using>
  <Filter Name="ByIncludingOnly">
    <Expression>Prop = 42</Expression>
  </Filter>
</Serilog>
```
For filters see [Serilog.Expressions](https://github.com/serilog/serilog-expressions) or [Serilog.Filters.Expressions](https://github.com/serilog/serilog-filters-expressions)

# Custom Filter
```XML
<Serilog>
  <Using>Your.Assembly</Using>
  <Filter Name="With">
    <Filter>Your.Namespace.YourFilter, YourAssembly</Filter>
  </Filter>
</Serilog>
```

# Filter with Switch
Requires [Serilog.Expressions](https://github.com/serilog/serilog-expressions) or [Serilog.Filters.Expressions](https://github.com/serilog/serilog-filters-expressions)
```XML
<Serilog>
  <Using>Serilog.Expressions</Using>
  <FilterSwitches>
    <Switch Name="MySwitch" Expression="Prop = 42" />
  </FilterSwitches>
  <Filter ControlledBy="MySwitch"/>
</Serilog>
```

or 

```XML
<Serilog>
  <Using>Serilog.Expressions</Using>
  <FilterSwitches>
    <Switch Name="MySwitch">Prop = 42</Switch>
  </FilterSwitches>
  <Filter Name="ControlledBy">
    <Switch>MySwitch</Switch>
  </Filter>
</Serilog>
```