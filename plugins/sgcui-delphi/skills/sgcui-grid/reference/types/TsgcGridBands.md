# TsgcGridBands

kind: class
unit: sgcGrid_Bands

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcGridBand` | [TsgcGridBand](./TsgcGridBand.md) |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcGridBand;
function Add(const aCaption: string; aParentBand: Integer = -1): TsgcGridBand;
function Level(aBand: Integer): Integer;
function LevelCount: Integer;
function IsAncestor(aAncestor, aBand: Integer): Boolean;
```

