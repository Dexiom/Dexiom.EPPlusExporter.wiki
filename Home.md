Welcome to the Dexiom.EPPlusExporter wiki!

#Usage Examples


## The basic
Let's say you want to dump an array or a list of objects to Excel (without any specific formatting).
One line of code is all you need.

```cs
var excelPackage = new EnumerableExporter(data).CreateExcelPackage();
```

## Quick Customizations (using fluent interface)
Quick customization can be accomplished by using the fluent interface like this:

```cs
var excelPackage = new EnumerableExporter<Employee>(data)
	.Ignore(n => n.UserName) //do not show the "UserName" column in the output
	.Ignore(n => n.Phone) //do not show the "Phone" column in the output
	.DisplayFormatFor(n => n.DateOfBirth, "{0:yyyy-MM-dd}") //Set a specific format for the "DateOfBirth"
	.CreateExcelPackage();
```