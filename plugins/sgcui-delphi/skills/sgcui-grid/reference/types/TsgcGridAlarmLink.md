# TsgcGridAlarmLink

kind: class
unit: sgcGrid_AlarmLink

## Properties

| Delphi | Type |
| --- | --- |
| `BlinkPhase: Boolean (read-only)` | `Boolean` |
| `ReduceMotion: Boolean` | `Boolean` |
| `Active: Boolean` | `Boolean` |
| `Blink: Boolean` | `Boolean` |
| `BlinkInterval: Integer` | `Integer` |
| `Colors: TsgcGridAlarmColors` | [TsgcGridAlarmColors](./TsgcGridAlarmColors.md) |
| `Columns: TsgcGridAlarmColumns` | `TsgcGridAlarmColumns` |
| `CreateColumns: Boolean` | `Boolean` |
| `Grid: TComponent` | `TComponent` |
| `Model: TsgcGridAlarmModel` | [TsgcGridAlarmModel](./TsgcGridAlarmModel.md) |
| `RowColors: Boolean` | `Boolean` |
| `TimeFormat: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBlink: TsgcGridAlarmBlinkEvent` | [TsgcGridAlarmBlinkEvent](./TsgcGridAlarmBlinkEvent.md) |

## Methods

```pascal
procedure Tick;
procedure Refresh;
function ResolveColor(aEntry: TsgcGridAlarmColorEntry): TsgcUIColor;
```

