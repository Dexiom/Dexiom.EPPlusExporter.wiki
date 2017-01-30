#Export object (class, struct, anonymous, etc.)

---

## Example #1:
A very basic demonstration.
```csharp
//create fake data
var data = new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1 };

//create the document
var excelPackage = ObjectExporter.Create(data).CreateExcelPackage();

//save it!
excelPackage.SaveAs(new FileInfo($"example1.xlsx"));
```
### Output:
![Object1](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Object1.png)

---

## Example #2 
Samething with a few customizations.
```csharp
//create fake data
var data = new { TextValue = "Text #1", DateValue = DateTime.Now, DoubleValue = 10.1, IntValue = 1 };

//configure the exporter
var exporter = ObjectExporter.Create(data)
	.TextFormatFor(n => n.TextValue, "Prefix: {0}")
	.NumberFormatFor(n => n.DateValue, "yyyy-MM-dd")
	.DefaultNumberFormat(typeof(double), "0.00 $")
	.Ignore(n => n.IntValue);

exporter.WorksheetName = "MyData"; //set tab name
exporter.TableStyle = TableStyles.Medium2; //set table style

//create the document
var excelPackage = exporter.CreateExcelPackage();

//save it!
excelPackage.SaveAs(new FileInfo($"example2.xlsx"));
```
### Output:
![Object2](https://github.com/Dexiom/Dexiom.EPPlusExporter/raw/master/Docs/screenshots/Object2.png)