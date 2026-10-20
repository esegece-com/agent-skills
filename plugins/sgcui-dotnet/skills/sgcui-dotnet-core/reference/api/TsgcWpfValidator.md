# TsgcWpfValidator

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Wpf
host: Wpf
delphi: TsgcVCLValidator, TsgcFMXValidator (unit sgcUICore_Validation_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoDiscover { get; set; }` | `bool` |
| `FrameworkElement Container { get; set; }` | `FrameworkElement` |
| `TsgcUIValidationDisplays Display { get; set; }` | [TsgcUIValidationDisplays](../types/TsgcUIValidationDisplays.md) |
| `int ErrorCount { get; }` | `int` |
| `IReadOnlyList<KeyValuePair<object, string>> Errors { get; }` | `IReadOnlyList<KeyValuePair<object, string>>` |
| `bool FocusFirstInvalid { get; set; }` | `bool` |
| `TsgcUIValidationIconAlignment IconAlignment { get; set; }` | [TsgcUIValidationIconAlignment](../types/TsgcUIValidationIconAlignment.md) |
| `bool IsValid { get; }` | `bool` |
| `Collection<TsgcWpfValidationRule> Rules { get; }` | `Collection<TsgcWpfValidationRule>` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcUIValidationTrigger Trigger { get; set; }` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnErrorChange` | [TsgcUIValidationErrorEvent](../types/TsgcUIValidationErrorEvent.md) |
| `OnGetValue` | [TsgcUIValidationGetValueEvent](../types/TsgcUIValidationGetValueEvent.md) |
| `OnValidateRule` | [TsgcUIValidationRuleEvent](../types/TsgcUIValidationRuleEvent.md) |
| `OnValidated` | [TsgcUIValidatedEvent](../types/TsgcUIValidatedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearErrors()` | `void` |
| `string ErrorOf(object aControl)` | `string` |
| `void SetError(object aControl, string aMessage)` | `void` |
| `bool Validate()` | `bool` |
| `bool ValidateControl(object aControl)` | `bool` |

