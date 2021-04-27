# Enricher
Enricher with zero arguments
```XML
<Serilog>
  <Using>Serilog.Enrichers.Thread</Using>
  <Enricher Name="WithThreadId" />
<\Serilog>
```

Enricher with simple argument types
```XML
<Serilog>
  <Enricher Name=""WithProperty"">
    <Name>MyProperty</Name>
    <Value>123</Value>
  </Enricher>
</Serilog>
```

Enricher using static values as arguments
Pattern: <Namespace.Class>::<StaticProperty>, <Assembly>
```XML
<Serilog>
  <Enricher Name=""WithProperty"">
    <Name>Serilog.Enrichers.ThreadNameEnricher::ThreadNamePropertyName, Serilog.Enrichers.Thread</Name>
    <Value>DefaultThread</Value>
  </Enricher>
</Serilog>
```

# Property
```XML
<Serilog>
  <Property Name="MyProperty" Value="Property-Value" />
<\Serilog>
```

or

```XML
<Serilog>
  <Property Name="MyProperty">Property-Value</Property>
<\Serilog>
```