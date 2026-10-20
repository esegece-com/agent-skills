# TsgcGridBands

kind: class
unit: sgcGrid_Bands

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcGridBand` | `TsgcGridBand` |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcGridBand;
function Level(aBand: Integer): Integer;
function LevelCount: Integer;
function IsAncestor(aAncestor, aBand: Integer): Boolean;
```

