# TsgcGridFilterBuilderView

kind: class
unit: sgcGrid_FilterBuilder_View

## Overview

**Class:** TsgcGridFilterBuilderView (unit sgcGrid_FilterBuilder_View, every edition, Linux64 safe). Its accessibility provider is **TsgcGridFilterBuilderAccProvider** (unit sgcGrid_FilterBuilder_Access).

The framework neutral view of the filter builder. TsgcVCLFilterBuilder and TsgcFMXFilterBuilder host it, and the .NET builders host its C# twin. It owns a **TsgcUIFilter** (see Filter Conditions) and shows its tree as rows, one row per node in tree order, the root group first. It lays out, paints, hit tests and handles the keys; the in place editors belong to the host. Use it directly to write your own host, or through the View property of a builder.

### Layout

- Logical pixels at 96 dpi, left to right: rows 32 high, 24 of indent per level with tree lines, pills 24 high. Paint takes the scale of the device.
- A group row has its operator pill (not on an empty root), the add condition and add group links and the remove button (not on the root). A condition row has the field, operator and value pills, a second value for Between and NotBetween, one pill with the joined list for In and NotIn, and the remove button on the hot or focused row.
- An empty root shows EmptyText below its row. Invalid parts get an error frame, the focused part a focus ring and the hot row a hover fill. A painted scroll bar appears when the rows do not fit.
- In right to left the host mirrors the canvas before Paint and passes Left and Right through VisualKey. RightToLeft only sets the base direction of the texts.

### Images

**sgcGridFilterBuilderSaveToPNG** and **sgcGridFilterBuilderSaveToSVG**(aView, aFileName or aStream, aScale = 1) write the view at its bounds, or 480 wide by ContentHeight when it has none, mirrored when RightToLeft. They need no window.

```pascal
uses
  SysUtils, Classes,
  sgcUICore_Filter, sgcGrid_FilterBuilder_View;

procedure SaveFilterPicture(const aFileName: string);
var
  oView: TsgcGridFilterBuilderView;
  oFields: TsgcUIFilterFields;
begin
  oFields := TsgcUIFilterFields.Create(nil);
  oView := TsgcGridFilterBuilderView.Create;
  try
    oFields.Add('Country', 'Country', uftText);
    oFields.Add('Amount', 'Amount', uftCurrency);
    oView.Fields := oFields;
    oView.Filter.Root.AddCondition('Country', ufoEquals, 'Spain');
    oView.Filter.Root.AddCondition('Amount', ufoBetween, '100', '500');
    oView.SetBounds(480, oView.ContentHeight);
    sgcGridFilterBuilderSaveToPNG(oView, aFileName, 2);
  finally
    oView.Free;
    oFields.Free;
  end;
end;
```

### Accessibility provider

TsgcGridFilterBuilderAccProvider.Create(aHost, aView) gives UI Automation a tree named by AccessibleName, one tree item per row, with combo boxes for the field, operator and group operator, edits for the values and buttons for add and remove. The keys are sgcUIAccKey(Ord(part), node Id, 0). The provider does not hook the view: the host calls **NotifyFocus** from OnFocusChange and **NotifyStructure** from OnStructureChange. KeyOf(aNode, aPart) and FocusedKey return the key of a part.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Filter: TsgcUIFilter (read-only)` | [TsgcUIFilter](./TsgcUIFilter.md) | Read only, owned. The view handles Filter.OnChange: it rebuilds the rows and keeps the focus by node Id. |
| `Fields: TsgcUIFilterFields` | [TsgcUIFilterFields](./TsgcUIFilterFields.md) | The field list of the filter, not owned. |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | Numbers and dates in the pills and in the editors. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The colours of the rows and pills. |
| `RightToLeft: Boolean` | `Boolean` | The text direction, and no editing, adding or removing. |
| `ReadOnly: Boolean` | `Boolean` | The text direction, and no editing, adding or removing. |
| `Editing: Boolean (read-only)` | `Boolean` | Read only. True between BeginEdit and EndEdit; EditDropDown is True inside OnEditRequest when Alt+Down started it. |
| `EditDropDown: Boolean (read-only)` | `Boolean` | Read only. True between BeginEdit and EndEdit; EditDropDown is True inside OnEditRequest when Alt+Down started it. |
| `FocusedNode: TsgcUIFilterNode` | [TsgcUIFilterNode](./TsgcUIFilterNode.md) | The focused row and part. |
| `FocusedPart: TsgcGridFilterBuilderPart` | [TsgcGridFilterBuilderPart](./TsgcGridFilterBuilderPart.md) | The focused row and part. |
| `ScrollY: Double` | `Double` | The vertical scroll position, logical pixels. |
| `EmptyText: string` | `string` | The hint of an empty filter. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnEditRequest: TsgcGridFilterBuilderEditEvent` | [TsgcGridFilterBuilderEditEvent](./TsgcGridFilterBuilderEditEvent.md) | Asks the host to open the editor of a part over PartRect. aKey is the typed character that started it, or #0. |
| `OnCancelEdit: TNotifyEvent` | `TNotifyEvent` | Esc while the host edits. |
| `OnInvalidate: TNotifyEvent` | `TNotifyEvent` | The view must be painted again. |
| `OnFocusChange: TNotifyEvent` | `TNotifyEvent` | The focus moved; a node was added, removed or moved. A host calls NotifyFocus and NotifyStructure of its TsgcGridFilterBuilderAccProvider from them. |
| `OnStructureChange: TNotifyEvent` | `TNotifyEvent` | The focus moved; a node was added, removed or moved. A host calls NotifyFocus and NotifyStructure of its TsgcGridFilterBuilderAccProvider from them. |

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

| Methods | Description |
| --- | --- |
| `SetBounds` | The size of the view, logical pixels. |
| `Paint` | Paints the view on a TsgcUICanvas at aScale device pixels per logical pixel. |
| `PartAt` | The part under a logical, scrolled point. fbpRow on a row outside its parts, fbpScroll on the scroll bar, False outside the rows. |
| `PartRect` | The rectangle of a part, empty when the row has no such part. The host opens its editor over it. |
| `PartEditKind` | The editor kind of a part and its display text. |
| `RowCount` | The rows and scrolling. |
| `RowNode` | The rows and scrolling. |
| `RowOf` | The rows and scrolling. |
| `KeyDown` | The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host. |
| `KeyPress` | The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host. |
| `MouseDown` | The mouse in logical coordinates. |
| `MouseMove` | The mouse in logical coordinates. |
| `MouseUp` | The mouse in logical coordinates. |
| `MouseLeave` | The mouse in logical coordinates. |
| `MouseWheel` | The mouse in logical coordinates. |
| `GetChoices` | The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item. |
| `SelectChoice` | The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item. |
| `SetPartText` | Writes a typed display text as the invariant value. False keeps the editor open with the error. A list is split on commas. |
| `PartText` | The editor kind of a part and its display text. |
| `BeginEdit` | The host calls them around its editor. |
| `EndEdit` | The host calls them around its editor. |
| `AddCondition` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `AddGroup` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `RemoveFocused` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `MoveFocused` | Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly. |
| `EnsureVisible` | The rows and scrolling. |
| `ContentHeight` | The rows and scrolling. |

## Method details

### SetBounds

The size of the view, logical pixels.

```pascal
procedure SetBounds(aWidth, aHeight: Double);
```

```cpp
void __fastcall SetBounds(double aWidth, double aHeight);
```

### Paint

Paints the view on a TsgcUICanvas at aScale device pixels per logical pixel.

```pascal
procedure Paint(aCanvas: TsgcUICanvas; aScale: Double = 1);
```

```cpp
void __fastcall Paint(TsgcUICanvas * aCanvas, double aScale = 1);
```

### PartAt

The part under a logical, scrolled point. fbpRow on a row outside its parts, fbpScroll on the scroll bar, False outside the rows.

```pascal
function PartAt(aX, aY: Double; out aNode: TsgcUIFilterNode; out aPart: TsgcGridFilterBuilderPart): Boolean;
```

```cpp
bool __fastcall PartAt(double aX, double aY, TsgcUIFilterNode * &aNode, TsgcGridFilterBuilderPart &aPart);
```

### PartRect

The rectangle of a part, empty when the row has no such part. The host opens its editor over it.

```pascal
function PartRect(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall PartRect(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart);
```

### PartEditKind

The editor kind of a part and its display text.

```pascal
function PartEditKind(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): TsgcGridFilterBuilderEditKind;
```

```cpp
TsgcGridFilterBuilderEditKind __fastcall PartEditKind(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart);
```

### RowCount

The rows and scrolling.

```pascal
function RowCount: Integer;
```

```cpp
int __fastcall RowCount();
```

### RowNode

The rows and scrolling.

```pascal
function RowNode(aRow: Integer): TsgcUIFilterNode;
```

```cpp
TsgcUIFilterNode * __fastcall RowNode(int aRow);
```

### RowOf

The rows and scrolling.

```pascal
function RowOf(aNode: TsgcUIFilterNode): Integer;
```

```cpp
int __fastcall RowOf(TsgcUIFilterNode * aNode);
```

### KeyDown

The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host.

```pascal
function KeyDown(aKey: Word; aShift: TShiftState): Boolean;
```

```cpp
bool __fastcall KeyDown(unsigned short aKey, TShiftState aShift);
```

### KeyPress

The keys of the keyboard table, with the neutral key codes CS_FB_KEY_*. Tab and Shift+Tab return False at the ends so the host moves the focus out. Ctrl+Enter is left to the host.

```pascal
function KeyPress(aChar: Char): Boolean;
```

```cpp
bool __fastcall KeyPress(wchar_t aChar);
```

### MouseDown

The mouse in logical coordinates.

```pascal
procedure MouseDown(aX, aY: Double; aShift: TShiftState);
```

```cpp
void __fastcall MouseDown(double aX, double aY, TShiftState aShift);
```

### MouseMove

The mouse in logical coordinates.

```pascal
procedure MouseMove(aX, aY: Double);
```

```cpp
void __fastcall MouseMove(double aX, double aY);
```

### MouseUp

The mouse in logical coordinates.

```pascal
procedure MouseUp(aX, aY: Double);
```

```cpp
void __fastcall MouseUp(double aX, double aY);
```

### MouseLeave

The mouse in logical coordinates.

```pascal
procedure MouseLeave;
```

```cpp
void __fastcall MouseLeave();
```

### MouseWheel

The mouse in logical coordinates.

```pascal
procedure MouseWheel(aDelta: Integer);
```

```cpp
void __fastcall MouseWheel(int aDelta);
```

### GetChoices

The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item.

```pascal
procedure GetChoices(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; aItems: TStrings; out aIndex: Integer);
```

```cpp
void __fastcall GetChoices(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart, TStrings * aItems, int &aIndex);
```

### SelectChoice

The items of a choice part (visible field captions, the operators of the field type, the group operators, True and False, or the Values of the field) and the pick of the user. On a list part SelectChoice adds or removes the item.

```pascal
procedure SelectChoice(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; aIndex: Integer);
```

```cpp
void __fastcall SelectChoice(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart, int aIndex);
```

### SetPartText

Writes a typed display text as the invariant value. False keeps the editor open with the error. A list is split on commas.

```pascal
function SetPartText(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart; const aText: string): Boolean;
```

```cpp
bool __fastcall SetPartText(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart, const UnicodeString aText);
```

### PartText

The editor kind of a part and its display text.

```pascal
function PartText(aNode: TsgcUIFilterNode; aPart: TsgcGridFilterBuilderPart): string;
```

```cpp
UnicodeString __fastcall PartText(TsgcUIFilterNode * aNode, TsgcGridFilterBuilderPart aPart);
```

### BeginEdit

The host calls them around its editor.

```pascal
procedure BeginEdit;
```

```cpp
void __fastcall BeginEdit();
```

### EndEdit

The host calls them around its editor.

```pascal
procedure EndEdit;
```

```cpp
void __fastcall EndEdit();
```

### AddCondition

Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly.

```pascal
function AddCondition: TsgcUIFilterCondition;
```

```cpp
TsgcUIFilterCondition * __fastcall AddCondition();
```

### AddGroup

Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly.

```pascal
function AddGroup: TsgcUIFilterGroup;
```

```cpp
TsgcUIFilterGroup * __fastcall AddGroup();
```

### RemoveFocused

Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly.

```pascal
function RemoveFocused: Boolean;
```

```cpp
bool __fastcall RemoveFocused();
```

### MoveFocused

Edit the tree at the focused node. AddCondition and AddGroup return nil while ReadOnly.

```pascal
function MoveFocused(aDelta: Integer): Boolean;
```

```cpp
bool __fastcall MoveFocused(int aDelta);
```

### EnsureVisible

The rows and scrolling.

```pascal
procedure EnsureVisible(aNode: TsgcUIFilterNode);
```

```cpp
void __fastcall EnsureVisible(TsgcUIFilterNode * aNode);
```

### ContentHeight

The rows and scrolling.

```pascal
function ContentHeight: Double;
```

```cpp
double __fastcall ContentHeight();
```

