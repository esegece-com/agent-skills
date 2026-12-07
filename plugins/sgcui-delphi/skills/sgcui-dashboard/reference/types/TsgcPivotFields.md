# TsgcPivotFields

kind: class
unit: sgcPivotGrid_Fields

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcPivotField` | `TsgcPivotField` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnColumnCaption: TsgcPivotColumnCaptionFunc` | `TsgcPivotColumnCaptionFunc` |

## Methods

```pascal
function Add: TsgcPivotField;
function AreaCount(aArea: TsgcPivotArea): Integer;
function FieldAt(aArea: TsgcPivotArea; aAreaIndex: Integer): TsgcPivotField;
```

