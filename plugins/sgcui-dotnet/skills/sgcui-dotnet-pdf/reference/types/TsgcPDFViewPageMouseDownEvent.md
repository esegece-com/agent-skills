# TsgcPDFViewPageMouseDownEvent

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPDFViewPageMouseDownEvent(object Sender, TsgcPDFViewMouseButton AButton, TsgcPDFViewShiftState AShift, int APageIndex, double X, double Y, ref bool AHandled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `AButton` | [TsgcPDFViewMouseButton](TsgcPDFViewMouseButton.md) |
| `AShift` | [TsgcPDFViewShiftState](TsgcPDFViewShiftState.md) |
| `APageIndex` | `int` |
| `X` | `double` |
| `Y` | `double` |
| `AHandled` | `bool` |

