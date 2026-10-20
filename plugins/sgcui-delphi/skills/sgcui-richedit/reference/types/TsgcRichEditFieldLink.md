# TsgcRichEditFieldLink

kind: class
unit: sgcRichEdit_Data

## Properties

| Delphi | Type |
| --- | --- |
| `CanModify: Boolean (read-only)` | `Boolean` |
| `Editing: Boolean (read-only)` | `Boolean` |
| `Field: TField (read-only)` | `TField` |
| `FieldName: string` | `string` |
| `IsModified: Boolean (read-only)` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDataChange: TNotifyEvent` | `TNotifyEvent` |
| `OnUpdateData: TNotifyEvent` | `TNotifyEvent` |
| `OnActiveChange: TNotifyEvent` | `TNotifyEvent` |
| `OnEditingChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Edit: Boolean;
procedure Modified;
procedure Reset;
```

