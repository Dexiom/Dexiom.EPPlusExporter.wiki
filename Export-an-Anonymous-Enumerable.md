There is not much to say, we made sure it was very simple ;-)

Here is how it goes:
```csharp
//get the data
var dataToExport = GetEmployees().Select(n => new
{
	Login = n.UserName,
	Mail = n.Email
});

//generate the document
var excelPackage = EnumerableExporter.Create(dataToExport).CreateExcelPackage(); 

//save the document
excelPackage.SaveAs(new FileInfo("AnonymousEnumerableExample.xlsx")); 
```