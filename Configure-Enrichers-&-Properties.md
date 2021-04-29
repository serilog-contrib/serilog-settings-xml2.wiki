# Enrich
Enricher with zero arguments
```XML
<Serilog>
  <Using>Serilog.Enrichers.Thread</Using>
  <Enrich Name="WithThreadId" />
</Serilog>
```

Enricher with simple argument types
```XML
<Serilog>
  <Enrich Name="WithProperty">
    <Name>MyProperty</Name>
    <Value>123</Value>
  </Enrich>
</Serilog>
```

Enricher using static values as arguments. Pattern: `<Namespace.Class>::<StaticProperty>, <Assembly>`
```XML
<Serilog>
  <Enrich Name="WithProperty">
    <Name>Serilog.Enrichers.ThreadNameEnricher::ThreadNamePropertyName, Serilog.Enrichers.Thread</Name>
    <Value>DefaultThread</Value>
  </Enrich>
</Serilog>
```

# Property
```XML
<Serilog>
  <Property Name="MyProperty" Value="Property-Value" />
</Serilog>
```

or

```XML
<Serilog>
  <Property Name="MyProperty">Property-Value</Property>
</Serilog>
```