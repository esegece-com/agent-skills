# TsgcWinFormsValidator

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoDiscover { get; set; }` | `bool` |
| `Control Container { get; set; }` | `Control` |
| `TsgcUIValidationDisplays Display { get; set; }` | [TsgcUIValidationDisplays](TsgcUIValidationDisplays.md) |
| `int ErrorCount { get; }` | `int` |
| `IReadOnlyList<KeyValuePair<object, string>> Errors { get; }` | `IReadOnlyList<KeyValuePair<object, string>>` |
| `bool FocusFirstInvalid { get; set; }` | `bool` |
| `TsgcUIValidationIconAlignment IconAlignment { get; set; }` | [TsgcUIValidationIconAlignment](TsgcUIValidationIconAlignment.md) |
| `bool IsValid { get; }` | `bool` |
| `Collection<TsgcWinFormsValidationRule> Rules { get; }` | `Collection<TsgcWinFormsValidationRule>` |
| `ISite Site { get; set; }` | `ISite` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcUIValidationTrigger Trigger { get; set; }` | [TsgcUIValidationTrigger](TsgcUIValidationTrigger.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnErrorChange` | [TsgcUIValidationErrorEvent](TsgcUIValidationErrorEvent.md) |
| `OnGetValue` | [TsgcUIValidationGetValueEvent](TsgcUIValidationGetValueEvent.md) |
| `OnValidateRule` | [TsgcUIValidationRuleEvent](TsgcUIValidationRuleEvent.md) |
| `OnValidated` | [TsgcUIValidatedEvent](TsgcUIValidatedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginInit()` | `void` |
| `void ClearErrors()` | `void` |
| `void EndInit()` | `void` |
| `string ErrorOf(object aControl)` | `string` |
| `void SetError(object aControl, string aMessage)` | `void` |
| `bool Validate()` | `bool` |
| `bool ValidateControl(object aControl)` | `bool` |

