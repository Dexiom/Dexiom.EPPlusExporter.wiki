Export IEnumerable
---

```csharp
var data = new[]
	{
		new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1},
		new { TextValue = "Text #2", DateValue = DateTime.Now, DoubleValue = 10.2, IntValue = 2},
		new { TextValue = "Text #3", DateValue = DateTime.Now, DoubleValue = 10.3, IntValue = 3},
		new { TextValue = "Text #4", DateValue = DateTime.Now, DoubleValue = 10.4, IntValue = 4}
	};

var excelPackage = EnumerableExporter.Create(data).CreateExcelPackage();
excelPackage.SaveAs(new FileInfo($"enumerable1.xlsx"));
```

![Enumerable1](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Enumerable1.png)



```csharp
var data = new[]
	{
		new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1},
		new { TextValue = "Text #2", DateValue = DateTime.Now, DoubleValue = 10.2, IntValue = 2},
		new { TextValue = "Text #3", DateValue = DateTime.Now, DoubleValue = 10.3, IntValue = 3},
		new { TextValue = "Text #4", DateValue = DateTime.Now, DoubleValue = 10.4, IntValue = 4}
	};

var excelPackage = EnumerableExporter.Create(data).CreateExcelPackage();
excelPackage.SaveAs(new FileInfo($"enumerable1.xlsx"));
```
![Enumerable2](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Enumerable2.png)