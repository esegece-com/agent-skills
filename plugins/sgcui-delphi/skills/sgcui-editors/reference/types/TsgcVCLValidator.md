# TsgcVCLValidator

kind: class
unit: sgcUICore_Validation_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Errors: TStrings (read-only)` | `TStrings` |
| `IsValid: Boolean (read-only)` | `Boolean` |
| `Container: TWinControl` | `TWinControl` |
| `Rules: TsgcUIValidationRules` | [TsgcUIValidationRules](./TsgcUIValidationRules.md) |
| `Active: Boolean` | `Boolean` |
| `AutoDiscover: Boolean` | `Boolean` |
| `Trigger: TsgcUIValidationTrigger` | [TsgcUIValidationTrigger](./TsgcUIValidationTrigger.md) |
| `Display: TsgcUIValidationDisplays` | `TsgcUIValidationDisplays` |
| `IconAlignment: TsgcUIValidationIconAlignment` | [TsgcUIValidationIconAlignment](./TsgcUIValidationIconAlignment.md) |
| `FocusFirstInvalid: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnValidateRule: TsgcUIValidationRuleEvent` | [TsgcUIValidationRuleEvent](./TsgcUIValidationRuleEvent.md) |
| `OnGetValue: TsgcUIValidationGetValueEvent` | [TsgcUIValidationGetValueEvent](./TsgcUIValidationGetValueEvent.md) |
| `OnErrorChange: TsgcUIValidationErrorEvent` | [TsgcUIValidationErrorEvent](./TsgcUIValidationErrorEvent.md) |
| `OnValidated: TsgcUIValidatedEvent` | [TsgcUIValidatedEvent](./TsgcUIValidatedEvent.md) |

## Methods

```pascal
function Validate: Boolean;
function ValidateControl(aControl: TControl): Boolean;
procedure ClearErrors;
procedure SetError(aControl: TControl; const aMessage: string);
function ErrorOf(aControl: TControl): string;
function ErrorCount: Integer;
```

