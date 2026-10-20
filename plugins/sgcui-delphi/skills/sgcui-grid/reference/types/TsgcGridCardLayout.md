# TsgcGridCardLayout

kind: class
unit: sgcGrid_Card

## Properties

| Delphi | Type |
| --- | --- |
| `CardsPerBand: Integer (read-only)` | `Integer` |
| `BandCount: Integer (read-only)` | `Integer` |
| `BandPitch: Integer (read-only)` | `Integer` |
| `CardW: Integer (read-only)` | `Integer` |
| `CardH: Integer (read-only)` | `Integer` |
| `FieldCount: Integer (read-only)` | `Integer` |
| `Fields[aIndex: Integer]: Integer (read-only)` | `Integer` |
| `CaptionColumn: Integer (read-only)` | `Integer` |
| `ImageColumn: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Prepare(aOptions: TsgcGridCardOptions; aColumns: TsgcGridColumns; aCount, aViewportWidth, aRowHeight: Integer; aRightToLeft: Boolean);
function CardRect(aIndex: Integer): TRect;
function CaptionRect(aIndex: Integer): TRect;
function ImageRect(aIndex: Integer): TRect;
function FieldRect(aIndex, aField: Integer): TRect;
function FieldCaptionRect(aIndex, aField: Integer): TRect;
function FieldValueRect(aIndex, aField: Integer): TRect;
procedure HitTest(aX, aY: Double; out aIndex, aField: Integer; out aPart: TsgcGridCardPart);
procedure VisibleRange(aScrollY, aHeight: Double; out aFirst, aLast: Integer);
function Navigate(aIndex: Integer; aNav: TsgcGridCardNavigation; aPageBands: Integer): Integer;
```

