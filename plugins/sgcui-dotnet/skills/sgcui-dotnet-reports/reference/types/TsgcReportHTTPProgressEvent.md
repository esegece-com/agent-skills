# TsgcReportHTTPProgressEvent

namespace: esegece.sgcReports
assembly: esegece.sgcReports.HTML

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcReportHTTPProgressEvent(object Sender, string aName, TsgcReportEngine aEngine, int aPageCount, int aRecordCount, ref bool aCancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aName` | `string` |
| `aEngine` | `TsgcReportEngine` |
| `aPageCount` | `int` |
| `aRecordCount` | `int` |
| `aCancel` | `bool` |

