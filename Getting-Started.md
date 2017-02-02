
## Download & Install

```
Install-Package Dexiom.EPPlusExporter
```

## Creating a new exporter
There are two ways to instantiate the exporter.
```csharp
var exporter1 = new EnumerableExporter<Employee>(employees) //#1 with the standard contructor
var exporter2 = EnumerableExporter.Create(employees) //#2 with the create method using type inference (recommended method)
```
Both methods are equivalent except when it comes to **anonymous types**, this is why **we recommend #2**.
It simplifies the exportation of anonymous types by removing the need to create an intermediate class to pass to the constructor's as a template. Thanks to the type inference, the fluent interface will work properly.