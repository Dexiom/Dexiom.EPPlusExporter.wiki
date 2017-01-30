#Export IEnumerable

---

## Example #1:
A very basic demonstration.
```csharp
//create fake data
var data = new[]
{
	new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1},
	new { TextValue = "Text #2", DateValue = DateTime.Now, DoubleValue = 10.2, IntValue = 2},
	new { TextValue = "Text #3", DateValue = DateTime.Now, DoubleValue = 10.3, IntValue = 3},
	new { TextValue = "Text #4", DateValue = DateTime.Now, DoubleValue = 10.4, IntValue = 4}
};

//create the document
var excelPackage = EnumerableExporter.Create(data).CreateExcelPackage();

//save it!
excelPackage.SaveAs(new FileInfo($"example1.xlsx"));
```
### Output:
![Enumerable1](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Enumerable1.png)

---

## Example #2 
Samething with a few customizations.
```csharp
//create fake data
var data = new[]
{
	new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1},
	new { TextValue = "Text #2", DateValue = DateTime.Now, DoubleValue = 10.2, IntValue = 2},
	new { TextValue = "Text #3", DateValue = DateTime.Now, DoubleValue = 10.3, IntValue = 3},
	new { TextValue = "Text #4", DateValue = DateTime.Now, DoubleValue = 10.4, IntValue = 4}
};

//create and customize the document
var exporter = EnumerableExporter.Create(data)
	.TextFormatFor(n => n.TextValue, "Prefix: {0}")
	.NumberFormatFor(n => n.DateValue, "yyyy-MM-dd")
	.DefaultNumberFormat(typeof(double), "0.00 $")
	.Ignore(n => n.IntValue);

exporter.WorksheetName = "MyData"; //set tab name
exporter.TableStyle = TableStyles.Medium2; //set table style

//create the document
var excelPackage = exporter.CreateExcelPackage();

//same it!
excelPackage.SaveAs(new FileInfo($"example2.xlsx"));
```
### Output:
![Enumerable2](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Enumerable2.png)