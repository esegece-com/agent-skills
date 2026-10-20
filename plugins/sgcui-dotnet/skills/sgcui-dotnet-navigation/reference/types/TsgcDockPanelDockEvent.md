# TsgcDockPanelDockEvent

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcDockPanelDockEvent(object Sender, TsgcDockPanel aPanel, TsgcDockZone aZone, TsgcDockPanel aTarget, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aPanel` | [TsgcDockPanel](TsgcDockPanel.md) |
| `aZone` | [TsgcDockZone](TsgcDockZone.md) |
| `aTarget` | [TsgcDockPanel](TsgcDockPanel.md) |
| `aAllow` | `bool` |

