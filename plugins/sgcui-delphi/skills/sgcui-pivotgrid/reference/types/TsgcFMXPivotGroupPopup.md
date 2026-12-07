# TsgcFMXPivotGroupPopup

kind: class
unit: sgcPivotGrid_FieldList_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `RangeMode: Boolean (read-only)` | `Boolean` |
| `Interval: Double (read-only)` | `Double` |
| `StartValue: Double (read-only)` | `Double` |
| `EndValue: Double (read-only)` | `Double` |
| `AutoStart: Boolean (read-only)` | `Boolean` |
| `AutoEnd: Boolean (read-only)` | `Boolean` |
| `GroupCaption: string (read-only)` | `string` |
| `StartLabel: TLabel (read-only)` | `TLabel` |
| `StartEdit: TEdit (read-only)` | `TEdit` |
| `StartAuto: TCheckBox (read-only)` | `TCheckBox` |
| `EndLabel: TLabel (read-only)` | `TLabel` |
| `EndEdit: TEdit (read-only)` | `TEdit` |
| `EndAuto: TCheckBox (read-only)` | `TCheckBox` |
| `IntervalLabel: TLabel (read-only)` | `TLabel` |
| `IntervalEdit: TEdit (read-only)` | `TEdit` |
| `CaptionLabel: TLabel (read-only)` | `TLabel` |
| `CaptionEdit: TEdit (read-only)` | `TEdit` |
| `OKButton: TButton (read-only)` | `TButton` |
| `CancelButton: TButton (read-only)` | `TButton` |

## Events

| Delphi | Type |
| --- | --- |
| `OnApply: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function IsValid: Boolean;
procedure PopupRange(aInterval, aStart, aEnd: Double; aAutoStart, aAutoEnd: Boolean; aHasRange: Boolean; aMin, aMax: Double; aMirror: Boolean);
procedure PopupCaption(const aCaption: string; aMirror: Boolean);
procedure Apply;
procedure Cancel;
```

