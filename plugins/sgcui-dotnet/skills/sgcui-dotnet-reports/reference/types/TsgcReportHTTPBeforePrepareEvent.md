# TsgcReportHTTPBeforePrepareEvent

namespace: esegece.sgcReports
assembly: esegece.sgcReports.HTML

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcReportHTTPBeforePrepareEvent(object Sender, string aName, TsgcReportEngine aEngine, TsgcStringList aParams, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aName` | `string` |
| `aEngine` | `TsgcReportEngine` |
| `aParams` | [TsgcStringList](TsgcStringList.md) |
| `aAllow` | `bool` |

