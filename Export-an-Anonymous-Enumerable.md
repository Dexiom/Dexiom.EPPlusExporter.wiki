```csharp
var employees = TestHelper.GetEmployees().Select(n => new
{
	Login = n.UserName,
	Mail = n.Email
});

var exporter = EnumerableExporter.Create(employees);
var excelPackage = exporter.CreateExcelPackage();
```