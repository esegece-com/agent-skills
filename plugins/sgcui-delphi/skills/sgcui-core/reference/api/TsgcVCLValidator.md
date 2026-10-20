# TsgcVCLValidator

unit: sgcUICore_Validation_VCL

Add `sgcUICore_Validation_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Errors: TStrings (read-only)` | `TStrings` | `__property TStrings * Errors /* read-only */;` |
| `IsValid: Boolean (read-only)` | `Boolean` | `__property bool IsValid /* read-only */;` |
| `Container: TWinControl` | `TWinControl` | `__property TWinControl * Container;` |
| `Rules: TsgcUIValidationRules` | [TsgcUIValidationRules](../types/TsgcUIValidationRules.md) | `__property TsgcUIValidationRules * Rules;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `AutoDiscover: Boolean` | `Boolean` | `__property bool AutoDiscover;` |
| `Trigger: TsgcUIValidationTrigger` | [TsgcUIValidationTrigger](../types/TsgcUIValidationTrigger.md) | `__property TsgcUIValidationTrigger Trigger;` |
| `Display: TsgcUIValidationDisplays` | `TsgcUIValidationDisplays` | `__property TsgcUIValidationDisplays Display;` |
| `IconAlignment: TsgcUIValidationIconAlignment` | [TsgcUIValidationIconAlignment](../types/TsgcUIValidationIconAlignment.md) | `__property TsgcUIValidationIconAlignment IconAlignment;` |
| `FocusFirstInvalid: Boolean` | `Boolean` | `__property bool FocusFirstInvalid;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnValidateRule: TsgcUIValidationRuleEvent` | [TsgcUIValidationRuleEvent](../types/TsgcUIValidationRuleEvent.md) | `__property TsgcUIValidationRuleEvent OnValidateRule;` |
| `OnGetValue: TsgcUIValidationGetValueEvent` | [TsgcUIValidationGetValueEvent](../types/TsgcUIValidationGetValueEvent.md) | `__property TsgcUIValidationGetValueEvent OnGetValue;` |
| `OnErrorChange: TsgcUIValidationErrorEvent` | [TsgcUIValidationErrorEvent](../types/TsgcUIValidationErrorEvent.md) | `__property TsgcUIValidationErrorEvent OnErrorChange;` |
| `OnValidated: TsgcUIValidatedEvent` | [TsgcUIValidatedEvent](../types/TsgcUIValidatedEvent.md) | `__property TsgcUIValidatedEvent OnValidated;` |

## Methods

Delphi

```pascal
function Validate: Boolean;
function ValidateControl(aControl: TControl): Boolean;
procedure ClearErrors;
procedure SetError(aControl: TControl; const aMessage: string);
function ErrorOf(aControl: TControl): string;
function ErrorCount: Integer;
```

C++Builder

```cpp
bool __fastcall Validate();
bool __fastcall ValidateControl(TControl * aControl);
void __fastcall ClearErrors();
void __fastcall SetError(TControl * aControl, const UnicodeString aMessage);
UnicodeString __fastcall ErrorOf(TControl * aControl);
int __fastcall ErrorCount();
```

