# TsgcUIAccTextProvider

kind: class
unit: sgcUICore_Access

## Properties

| Delphi | Type |
| --- | --- |
| `Owner: TsgcUIAccProvider (read-only)` | [TsgcUIAccProvider](./TsgcUIAccProvider.md) |
| `Key: TsgcUIAccKey (read-only)` | [TsgcUIAccKey](./TsgcUIAccKey.md) |

## Methods

```pascal
function TextLength: Integer;
function DocumentRange: TsgcUIAccTextRange;
procedure GetSelection(var aRanges: TsgcUIAccTextRanges);
procedure GetVisibleRanges(var aRanges: TsgcUIAccTextRanges);
function RangeFromPoint(const aPoint: TsgcUIAccPoint): TsgcUIAccTextRange;
function RangeFromChild(const aChild: TsgcUIAccKey; out aRange: TsgcUIAccTextRange): Boolean;
function CaretRange: TsgcUIAccTextRange;
function CaretActive: Boolean;
function SelectionKind: TsgcUIAccTextSelectionKind;
function GetText(const aRange: TsgcUIAccTextRange; aMaxLength: Integer) : TsgcUIAccText;
procedure ExpandToEnclosingUnit(var aRange: TsgcUIAccTextRange; aUnit: TsgcUIAccTextUnit);
function Move(var aRange: TsgcUIAccTextRange; aUnit: TsgcUIAccTextUnit; aCount: Integer): Integer;
function MoveEndpointByUnit(var aRange: TsgcUIAccTextRange; aEndpoint: TsgcUIAccTextEndpoint; aUnit: TsgcUIAccTextUnit; aCount: Integer): Integer;
procedure MoveEndpointByRange(var aRange: TsgcUIAccTextRange; aEndpoint: TsgcUIAccTextEndpoint; const aTarget: TsgcUIAccTextRange; aTargetEndpoint: TsgcUIAccTextEndpoint);
function CompareEndpoints(const aRange: TsgcUIAccTextRange; aEndpoint: TsgcUIAccTextEndpoint; const aTarget: TsgcUIAccTextRange; aTargetEndpoint: TsgcUIAccTextEndpoint): Integer;
function Compare(const aRange, aTarget: TsgcUIAccTextRange): Boolean;
function GetAttributeValue(const aRange: TsgcUIAccTextRange; aAttribute: TsgcUIAccTextAttribute; out aValue: Variant) : TsgcUIAccTextAttributeState;
function AttributeExtent(aPos: Integer; aAttribute: TsgcUIAccTextAttribute; out aRange: TsgcUIAccTextRange): Boolean;
function FindAttribute(const aRange: TsgcUIAccTextRange; aAttribute: TsgcUIAccTextAttribute; const aValue: Variant; aBackward: Boolean; out aFound: TsgcUIAccTextRange): Boolean;
function FindText(const aRange: TsgcUIAccTextRange; const aText: TsgcUIAccText; aBackward, aIgnoreCase: Boolean; out aFound: TsgcUIAccTextRange): Boolean;
procedure GetBoundingRectangles(const aRange: TsgcUIAccTextRange; var aRects: TsgcUIAccRects);
function GetEnclosingElement(const aRange: TsgcUIAccTextRange) : TsgcUIAccKey;
procedure GetChildren(const aRange: TsgcUIAccTextRange; aKeys: TsgcUIAccKeyList);
function Select(const aRange: TsgcUIAccTextRange): Boolean;
function AddToSelection(const aRange: TsgcUIAccTextRange): Boolean;
function RemoveFromSelection(const aRange: TsgcUIAccTextRange): Boolean;
function ScrollIntoView(const aRange: TsgcUIAccTextRange; aAlignToTop: Boolean): Boolean;
procedure NotifyTextChanged;
procedure NotifySelectionChanged;
```

