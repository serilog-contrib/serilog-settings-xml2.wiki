# Sink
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

# Nested Sink
```XML
<Serilog>
  <Using>Serilog.Sinks.File</Using>
  <MinimumLevel Default="Debug" />
  <WriteTo Name="Logger">
    <ConfigureLogger>
      <WriteTo Name="File">
        <Path>/logs/WarnLog.log</Path>
        <RestrictedToMinimumLevel>Warning</RestrictedToMinimumLevel>
      </WriteTo>
    </ConfigureLogger>
    <RestrictedToMinimumLevel>Warning</RestrictedToMinimumLevel>
  </WriteTo>
</Serilog>
```