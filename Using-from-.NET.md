# Using from .NET

LOBridge is early-bound. Generate the interop assembly (see [[Building]]), reference it, and create objects with `new`:

```csharp
using Interop.LOBridge;

var app = new WriterAppClass();
IWriterDocument doc = app.NewDoc(false, 842f, 595f);   // A4 portrait, in points
IWriterParagraph paragraph = doc.AddNewParagraph();
paragraph.Text = "Hello from .NET 10";
doc.SaveAs(@"C:\temp\hello.docx");
doc.Close();
app.Dispose();
```

Read a spreadsheet:

```csharp
var calc = new CalcAppClass();
ICalcWorkbook workbook = calc.Open(@"C:\temp\data.csv", true);
ICalcWorksheet sheet = workbook.GetWorksheet(0);
ICalcRange used = sheet.UsedRange;
ICalcCell cell = used.GetCell(0, 0);
string text = cell.Text;
workbook.Close();
calc.Dispose();
```

## Release objects

Call `Dispose()` on the application objects, and `Close()` on documents and workbooks. Release COM references with `Marshal.FinalReleaseComObject` when you no longer need them, as the sample does.

## Late binding

The COM objects also work from `dynamic` and from ProgIDs, for example:

```csharp
var type = Type.GetTypeFromProgID("LOBridge.Writer.App");
dynamic app = Activator.CreateInstance(type);
```

---