## Expression types
To keep things simple and avoid code repetition, EPPlusExporter support both **MemberExpression** and **NewExpression**

```csharp
MemberExpression: n => n.Prop1
NewExpression: n => new { n.Prop1, n.Prop2 }
```

### Usage example
```csharp
var data = new[]
{
	new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1},
	new { TextValue = "Text #2", DateValue = DateTime.Now, DoubleValue = 10.2, IntValue = 2},
	new { TextValue = "Text #3", DateValue = DateTime.Now, DoubleValue = 10.3, IntValue = 3},
	new { TextValue = "Text #4", DateValue = DateTime.Now, DoubleValue = 10.4, IntValue = 4}
};

//configure the exporter
var exporter = EnumerableExporter.Create(data)
	.NumberFormatFor(n => n.DateValue, "yyyy-mmm-dd") //using MemberExpression for single column
	.NumberFormatFor(n => new
	{
		n.DoubleValue,
		n.IntValue
	}, "0.00"); //using NewExpression to assign the same format to 2 columns

```
### Output:
![Enumerable2](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Enumerable3.png)