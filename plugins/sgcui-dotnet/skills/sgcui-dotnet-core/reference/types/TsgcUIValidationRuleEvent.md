# TsgcUIValidationRuleEvent

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcUIValidationRuleEvent(object Sender, TsgcUIValidationRule aRule, object aControl, string aValue, ref bool aValid, ref string aMessage);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRule` | [TsgcUIValidationRule](TsgcUIValidationRule.md) |
| `aControl` | `object` |
| `aValue` | `string` |
| `aValid` | `bool` |
| `aMessage` | `string` |

