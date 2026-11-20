# API Reference

The full list of methods, with parameters and behaviour, is in the repository's `docs/API.md`. Summary:

## Writer

| Interface | Purpose | Main members |
| --- | --- | --- |
| `IWriterApp` | Application | `NewDoc`, `Open`, `ActiveDocument`, `Dispose` |
| `IWriterDocument` | Document | `AddNewParagraph`, `GetParagraph`, `SaveAs`, `Export` (`pdf`, `docx`, `doc`, `rtf`, `xml`), `Close`, `PageSetup`, `GetTable`, `GetStyle`, `GetShape` |
| `IWriterParagraph` | Paragraph | `Text`, `GetRawText`, `Font` |
| `IWriterFont` | Character formatting | `Name`, `Size`, `Bold`, `Italic`, `Underline`, `Color`, `Hidden` |
| `IWriterPageSetup` | Page layout | `PaperSize`, `PageWidth`, `PageHeight`, margins |
| `IWriterStyle` | Paragraph or page style | `Name`, `Font` |
| `IWriterRange` | Text range | `Start`, `End`, spacing, `GetVerticalPositionRelativeToPage` |
| `IWriterTable`, `IWriterTableRow`, `IWriterTableColumn`, `IWriterTableCell` | Tables | Rows, columns, cells, padding, text, alignment |
| `IWriterShape` | Text frames and shapes | Size, position, `Text` |

## Calc

| Interface | Purpose | Main members |
| --- | --- | --- |
| `ICalcApp` | Application | `Open`, `Dispose` |
| `ICalcWorkbook` | Workbook | `WorksheetCount`, `GetWorksheet`, `Save`, `Close` |
| `ICalcWorksheet` | Worksheet | `Name`, `UsedRange` |
| `ICalcRange` | Cell range | `RowCount`, `ColumnCount`, `GetCell` |
| `ICalcCell` | Cell | `Text`, `value`, `Color` (ARGB), `RowHeight`, `RowIsHidden` |

## Known gaps

- `CreateShape` and `GetRangeHeight` return `E_NOTIMPL`.
- `WriterTable.SetTabStops` writes positions in points, but LibreOffice expects 1/100 mm.

---
