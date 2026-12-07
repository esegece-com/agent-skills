# TsgcWpfReportPreviewExportEvent

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWpfReportPreviewExportEvent(object Sender, TsgcWpfReportPreviewExportFormat aFormat, Component aExport, ref string aFileName, ref bool aCancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aFormat` | [TsgcWpfReportPreviewExportFormat](TsgcWpfReportPreviewExportFormat.md) |
| `aExport` | `Component` |
| `aFileName` | `string` |
| `aCancel` | `bool` |

