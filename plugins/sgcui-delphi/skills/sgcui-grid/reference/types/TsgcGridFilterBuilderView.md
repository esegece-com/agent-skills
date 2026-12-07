# TsgcGridFilterBuilderView

kind: class
unit: sgcGrid_FilterBuilder_View

## Properties

| Delphi | Type |
| --- | --- |
| `Filter: TsgcUIFilter (read-only)` | [TsgcUIFilter](./TsgcUIFilter.md) |
| `Fields: TsgcUIFilterFields` | [TsgcUIFilterFields](./TsgcUIFilterFields.md) |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `RightToLeft: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `Editing: Boolean (read-only)` | `Boolean` |
| `EditDropDown: Boolean (read-only)` | `Boolean` |
| `FocusedNode: TsgcUIFilterNode` | [TsgcUIFilterNode](./TsgcUIFilterNode.md) |
| `FocusedPart: TsgcGridFilterBuilderPart` | [TsgcGridFilterBuilderPart](./TsgcGridFilterBuilderPart.md) |
| `ScrollY: Double` | `Double` |
| `EmptyText: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnEditRequest: TsgcGridFilterBuilderEditEvent` | [TsgcGridFilterBuilderEditEvent](./TsgcGridFilterBuilderEditEvent.md) |
| `OnCancelEdit: TNotifyEvent` | `TNotifyEvent` |
| `OnInvalidate: TNotifyEvent` | `TNotifyEvent` |
| `OnFocusChange: TNotifyEvent` | `TNotifyEvent` |
| `OnStructureChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetBounds(aWidth, aHeight: Double);
procedure Paint(aCanvas: TsgcUICanvas; aScale: Double = 1);
function PartAt(aX, aY: Double; out aNode: TsgcUIFilterNode; out aPart: TsgcGridFilterBuilderPart): Boolean;
function PartRect(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): TsgcUIRect;
function PartEditKind(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): TsgcGridFilterBuilderEditKind;
function RowCount: Integer;
function RowNode(aRow: Integer): TsgcUIFilterNode;
function RowOf(aNode: TsgcUIFilterNode): Integer;
function KeyDown(aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(aChar: Char): Boolean;
procedure MouseDown(aX, aY: Double; aShift: TShiftState);
procedure MouseMove(aX, aY: Double);
procedure MouseUp(aX, aY: Double);
procedure MouseLeave;
procedure MouseWheel(aDelta: Integer);
procedure GetChoices(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; aItems: TStrings; out aIndex: Integer);
procedure SelectChoice(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; aIndex: Integer);
function SetPartText(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; const aText: string): Boolean;
function PartText(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): string;
procedure BeginEdit;
procedure EndEdit;
function AddCondition: TsgcUIFilterCondition;
function AddGroup: TsgcUIFilterGroup;
function RemoveFocused: Boolean;
function MoveFocused(aDelta: Integer): Boolean;
procedure EnsureVisible(aNode: TsgcUIFilterNode);
function ContentHeight: Double;
```

