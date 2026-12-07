# TsgcHTMLFormField

kind: class
unit: sgcHTML_Component_Form

## Properties

| Delphi | Type |
| --- | --- |
| `AIFilled: Boolean` | `Boolean` |
| `FieldType: TsgcHTMLFieldType` | [TsgcHTMLFieldType](./TsgcHTMLFieldType.md) |
| `Name: string` | `string` |
| `FieldID: string` | `string` |
| `Label_: string` | `string` |
| `Placeholder: string` | `string` |
| `Value: string` | `string` |
| `HelpText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Disabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `CSSClass: string` | `string` |
| `Validation: TsgcHTMLFieldValidation` | [TsgcHTMLFieldValidation](./TsgcHTMLFieldValidation.md) |
| `Feedback: string` | `string` |
| `Options: TStringList` | `TStringList` |
| `MinValue: string` | `string` |
| `MaxValue: string` | `string` |
| `FloatingLabel: Boolean` | `Boolean` |
| `ColSpan: Integer` | `Integer` |
| `TextAreaRows: Integer` | `Integer` |
| `Rules: TsgcHTMLFormFieldRules` | [TsgcHTMLFormFieldRules](./TsgcHTMLFormFieldRules.md) |
| `Mask: string` | `string` |
| `MaskChar: Char` | `Char` |
| `ConditionField: string` | `string` |
| `ConditionCompare: TsgcHTMLFieldCompare` | [TsgcHTMLFieldCompare](./TsgcHTMLFieldCompare.md) |
| `ConditionValue: string` | `string` |

## Methods

```pascal
function GetHTML(aLayout: TsgcHTMLFormLayout; aLabelCol, aFieldCol: Integer; aValidate: Boolean = False; const aLiveAttrs: string = ''): string;
```

