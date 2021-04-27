# Setting MinimumLevel
```XML
<Serilog>
  <MinimumLevel>Debug</MinimumLevel>
</Serilog>
```

or 

```XML
<Serilog>
  <MinimumLevel Default="Debug" />
</Serilog>
```

# Overriding 
```XML
<Serilog>
  <MinimumLevel Default="Debug">
    <Override Namespace="Microsoft">Warning</Override>
    <Override Namespace="System">Warning</Override>
  </MinimumLevel>
</Serilog>
```

# Controlled by switch
```XML
<Serilog>
  <LevelSwitches>
    <Switch Name="MySwitch" Level="Information" />
  </LevelSwitches>
  <MinimumLevel ControlledBy="MySwitch" />
</Serilog>
```

or

```XML
<Serilog>
  <LevelSwitches>
    <Switch Name="MySwitch" Level="Warning" />
  </LevelSwitches>
  <MinimumLevel Default="Debug">
    <Override Namespace="Microsoft" ControlledBy="MySwitch" />
  </MinimumLevel>
</Serilog>
```