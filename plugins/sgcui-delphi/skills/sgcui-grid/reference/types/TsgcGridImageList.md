# TsgcGridImageList

kind: class
unit: sgcGrid_CellPaint

## Properties

| Delphi | Type |
| --- | --- |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add(const aImage: TsgcUIImage): Integer;
procedure AddScale(aIndex: Integer; const aImage: TsgcUIImage);
procedure Clear;
function Count: Integer;
function Image(aIndex: Integer): TsgcUIImage;
function Scaled(aIndex, aWidth, aHeight: Integer): TsgcUIImage;
```

