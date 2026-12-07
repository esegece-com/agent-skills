# TsgcReportPreviewExportEvent

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcReportPreviewExportEvent(object Sender, TsgcReportPreviewExportFormat aFormat, Component aExport, ref string aFileName, ref bool aCancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aFormat` | [TsgcReportPreviewExportFormat](TsgcReportPreviewExportFormat.md) |
| `aExport` | `Component` |
| `aFileName` | `string` |
| `aCancel` | `bool` |

