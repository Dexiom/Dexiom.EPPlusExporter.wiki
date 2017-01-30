Quick customization can be accomplished by using the fluent interface like this:

```csharp
var excelPackage = EnumerableExporter.Create(employees) //create the exporter
	.DefaultNumberFormat(typeof(DateTime), "yyyy-MM-dd") //set default format for all DateTime columns
	.NumberFormatFor(n => n.DateOfBirth, "{0:yyyy-MMM-dd}") //set a specific format for the "DateOfBirth"
	.Ignore(n => n.UserName) //do not show the "UserName" column in the output
	.Ignore(n => n.Email) //do not show the "Column" column in the output
	.TextFormatFor(n => n.Phone, "Cell: {0}") //add the "Cell: " prefix to the value
	.StyleFor(n => n.DateContractEnd, style =>
	{
	    style.Fill.Gradient.Color1.SetColor(Color.Yellow);
	    style.Fill.Gradient.Color2.SetColor(Color.Green);
	}) //the cells in this columns now have a gradiant background
	.CreateExcelPackage();
```

* Available customizations:
 * **Ignore** is used to skip a column when generating the document
 * **DefaultNumberFormat** is used to specify a default display format for a specific type
 * **NumberFormatFor** is used to set a specific format (just like you would using Excel)
 * **TextFormatFor** is used to convert a value to text
 * **StyleFor** is used to alter the style for a specific column
