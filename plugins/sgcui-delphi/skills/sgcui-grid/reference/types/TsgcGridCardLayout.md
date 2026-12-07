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
| `HasTemplate: Boolean (read-only)` | `Boolean` |
| `ItemCount: Integer (read-only)` | `Integer` |
| `DetailItemCount: Integer (read-only)` | `Integer` |
| `DetailItems: TsgcGridCardItems (read-only)` | `TsgcGridCardItems` |
| `DetailCardW: Integer (read-only)` | `Integer` |
| `DetailCardH: Integer (read-only)` | `Integer` |
| `ContentHeight: Integer (read-only)` | `Integer` |
| `LineCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Prepare(aOptions: TsgcGridCardOptions; aColumns: TsgcGridColumns; aCount, aViewportWidth, aRowHeight: Integer; aRightToLeft: Boolean);
procedure PrepareDetail(aOptions: TsgcGridCardOptions; aColumns: TsgcGridColumns);
procedure SetDetails(const aRows, aCounts: array of Integer);
function DetailCount(aIndex: Integer): Integer;
function DetailCardRect(aIndex, aDetailRow: Integer): TRect;
function DetailItemRect(aIndex, aDetailRow, aItem: Integer): TRect;
function DetailItemColumn(aItem: Integer): Integer;
function DetailItemTokenCount(aItem: Integer): Integer;
function DetailItemTokenText(aItem, aToken: Integer): string;
function DetailItemTokenColumn(aItem, aToken: Integer): Integer;
function BandTop(aBand: Integer): Integer;
function CardRect(aIndex: Integer): TRect;
function CaptionRect(aIndex: Integer): TRect;
function ImageRect(aIndex: Integer): TRect;
function FieldRect(aIndex, aField: Integer): TRect;
function FieldCaptionRect(aIndex, aField: Integer): TRect;
function FieldValueRect(aIndex, aField: Integer): TRect;
function ItemRect(aIndex, aItem: Integer): TRect;
function ItemColumn(aItem: Integer): Integer;
function ItemTokenCount(aItem: Integer): Integer;
function ItemTokenText(aItem, aToken: Integer): string;
function ItemTokenColumn(aItem, aToken: Integer): Integer;
procedure HitTest(aX, aY: Double; out aIndex, aField, aItem: Integer; out aPart: TsgcGridCardPart);
procedure HitTest(aX, aY: Double; out aIndex, aField: Integer; out aPart: TsgcGridCardPart);
procedure HitTest(aX, aY: Double; out aIndex, aField, aItem, aDetailRow: Integer; out aPart: TsgcGridCardPart);
procedure VisibleRange(aScrollY, aHeight: Double; out aFirst, aLast: Integer);
function Navigate(aIndex: Integer; aNav: TsgcGridCardNavigation; aPageBands: Integer): Integer;
```

