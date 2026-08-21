# TsgcHTMLFormField

kind: class
unit: sgcHTML_Component_Form

## Properties

| Delphi | Type |
| --- | --- |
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

## Methods

```pascal
function GetHTML(aLayout: TsgcHTMLFormLayout; aLabelCol, aFieldCol: Integer): string;
```

