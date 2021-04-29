# Audit
Works just like any [Sink](https://github.com/KhaosCoders/serilog-settings-xml/wiki/Configure-Sinks)
```XML
<Serilog>
  <AuditTo Name="File">
    <Path>/logs/audit.log</Path>
  </AuditTo>
</Serilog>
```