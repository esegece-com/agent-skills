# TsgcLayoutModel

kind: class
unit: sgcEditors_Layout

## Overview

**Unit:** sgcEditors_Layout. Every edition, every platform, Linux64 included.

TsgcLayoutModel holds the tree of TsgcLayoutItem of a layout control and its layout properties, and saves and loads the layout as JSON. It has no user interface: the VCL and FireMonkey layout controls publish its properties, and the .NET controls use the same model in C#. The JSON a Delphi application writes loads in a .NET application and the other way round.

`constructor Create(aOwner: TPersistent; aItemClass: TsgcLayoutItemClass = nil)`: aOwner owns the model and the root collection (the host control, or nil), and aItemClass is the item class of every level, nil for TsgcLayoutItem.

### TsgcLayoutBreakpoints

The minimum width in DIPs of each breakpoint above Xs (a TPersistent). The width compared is the width of the layout control, so one breakpoint applies to the whole layout. TsgcLayoutBreakpoint is elbXs, elbSm, elbMd, elbLg, elbXl or elbXxl. See Layout.

| Member | Returns | Description |
| --- | --- | --- |
| Sm, Md, Lg, Xl, Xxl | Integer | Published. The width where the breakpoint starts: 576, 768, 992, 1200 and 1400 by default. A negative value is stored as 0, and 0 disables the breakpoint. |
| BreakpointOf(aWidth: Double) | TsgcLayoutBreakpoint | The largest breakpoint whose width is above 0 and at most aWidth, elbXs when there is none. |
| WidthOf(aBreakpoint) | Integer | The width of aBreakpoint, 0 for elbXs. |
| Assign(Source) |  | Copies the widths. |

### JSON

The root has the keys format (always sgcLayout), version (1), responsive (always true), direction, columns, columnsAt, captionPosition, captionPositionAt, items and hidden. An item has name (always) and kind, custom, caption, captionPosition, captionPositionAt, visible, direction, columns, columnsAt, span, spanAt, offset, offsetAt, order, orderAt, hiddenAt, width, height, activeTab and items, in this order. A key with its default value is left out. The text values are group, tabs, item, label, space, separator and splitter for kind, vertical and horizontal for direction, and default, left, top and none for captionPosition.

LoadFromJSON matches the items by name. A matched item moves to the parent and the index it has in the JSON and takes its keys, and a missing key resets the property to its default. A JSON item whose name is empty, unknown, already used or of another kind is skipped with its children. Items missing from the JSON stay, after the placed items of their old parent. A load never touches the control of an item. hidden lists the names hidden by the user, every other item is shown.

Custom items are the only items a load creates or frees. A JSON item with `"custom":true` whose name is not in the model is created with AddCustomItem, under its JSON name, when its kind is not item. A custom JSON item of kind item is skipped like any unknown name. After the load every model item with Custom True whose name is not in the JSON is removed: its children move to its parent in its place, in their order, and then it is freed. Items with Custom False are never created or freed by a load, so undo and redo of the customizer, which restore a saved text, add and remove the groups of the user correctly.

The root key columnsAt and the item keys columnsAt and spanAt hold ColumnsAt and ColumnSpanAt: an object with the keys sm, md, lg, xl and xxl, such as `"spanAt":{"sm":0,"md":6,"lg":4,"xl":0,"xxl":0}`. They are written only when a value is set. See TsgcLayoutItem for captionPositionAt, offset, offsetAt, order, orderAt, hiddenAt and custom.

The root key **responsive** tells how a load treats the responsive keys that are missing: columnsAt, spanAt, offsetAt, orderAt, captionPositionAt, offset, order, hiddenAt and the item key captionPosition. With `"responsive":true`, as SaveToJSON always writes, a missing key means the default value: no value per breakpoint, offset 0, order 0, no hiddenAt and elcDefault. A text without the responsive key, saved by an older build, keeps the current values of these properties, so it keeps the values of the design. Breakpoints and PreviewBreakpoint are not saved, because they are settings of the application.

### Example: Save, change and restore a layout

```pascal
uses
  SysUtils, Classes,
  sgcEditors_Layout;

function LayoutModelSample: string;
var
  oModel: TsgcLayoutModel;
  oGroup, oItem: TsgcLayoutItem;
  vJSON: string;
begin
  oModel := TsgcLayoutModel.Create(nil);
  try
    oModel.CaptionPosition := elcTop;
    oGroup := oModel.Items.AddGroup('Contact');
    oGroup.Columns := 2;
    oItem := oGroup.Items.Add;
    oItem.Name := 'edtName';
    oItem.Caption := '&Name';
    oItem.ColumnSpan := 2;
    oItem := oGroup.Items.Add;
    oItem.Name := 'edtPhone';
    oItem.Caption := '&Phone';
    oModel.HideItem('edtPhone');
    vJSON := oModel.SaveToJSON;
    // the user moves the phone to the root and shows it again
    oModel.MoveItem(oModel.FindItem('edtPhone'), nil, 0);
    oModel.ShowItem('edtPhone');
    // back to the saved layout: False for an invalid text, nothing changes
    if not oModel.LoadFromJSON(vJSON) then
      raise Exception.Create('invalid layout');
    Result := vJSON;
  finally
    oModel.Free;
  end;
end;
```

The saved text, broken into lines here:

```
{"format":"sgcLayout","version":1,"responsive":true,"captionPosition":"top","items":[
  {"name":"Group1","kind":"group","caption":"Contact","columns":2,"items":[
    {"name":"edtName","caption":"&Name","span":2},
    {"name":"edtPhone","caption":"&Phone"}]}],
  "hidden":["edtPhone"]}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `HiddenItems: TStrings (read-only)` | `TStrings` | Public, read only. The names of the items hidden by the user, depth first. |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](./TsgcLayoutItems.md) | The items of the root. |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](./TsgcLayoutDirection.md) | eldVertical (default) or eldHorizontal for the root. |
| `Columns: Integer` | `Integer` | The columns of the root. Default 1. |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](./TsgcLayoutCaptionPosition.md) | The position of the captions whose item says elcDefault. Default elcLeft. |
| `AlignCaptions: Boolean` | `Boolean` | One caption width per group column, so the controls line up. Default True. |
| `CaptionWidth: Integer` | `Integer` | A fixed caption width in DIPs. 0 (default) measures the captions. |
| `Padding: Integer` | `Integer` | The space in DIPs inside the layout and inside a framed group. Default 8. |
| `ItemSpacing: Integer` | `Integer` | The space in DIPs between two items. Default 6. |
| `CaptionSpacing: Integer` | `Integer` | The space in DIPs between a caption and its control. Default 6. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | Any change of an item or of a property, once per BeginUpdate and EndUpdate pair, and once per LoadFromJSON. The layout controls use it to arrange and to fire their OnLayoutChange. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Changed;
function FindItem(const aName: string): TsgcLayoutItem;
function MoveItem(aItem, aNewParent: TsgcLayoutItem; aIndex: Integer): Boolean;
procedure HideItem(const aName: string);
procedure ShowItem(const aName: string);
function SaveToJSON: string;
function LoadFromJSON(const aJSON: string): Boolean;
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies the properties and the items of another model. |
| `BeginUpdate` | Groups changes into one OnChange. |
| `EndUpdate` | Groups changes into one OnChange. |
| `Changed` | Fires OnChange, or marks a change while an update is open. |
| `FindItem` | Depth first, not case sensitive. nil when there is none. |
| `MoveItem` | Moves aItem into aNewParent (nil is the root) at aIndex, clamped. False for a nil item, a parent that is not a container or a parent inside aItem. |
| `HideItem` | Sets or clears UserHidden of the item. |
| `ShowItem` | Sets or clears UserHidden of the item. |
| `SaveToJSON` | The layout as JSON. Default values are left out. |
| `LoadFromJSON` | Applies a saved layout. The text is checked in full first: invalid JSON, another format or a newer version return False and change nothing. |

## Method details

### Assign

Copies the properties and the items of another model.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### BeginUpdate

Groups changes into one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups changes into one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Changed

Fires OnChange, or marks a change while an update is open.

```pascal
procedure Changed;
```

```cpp
void __fastcall Changed();
```

### FindItem

Depth first, not case sensitive. nil when there is none.

```pascal
function FindItem(const aName: string): TsgcLayoutItem;
```

```cpp
TsgcLayoutItem * __fastcall FindItem(const UnicodeString aName);
```

**Returns:** TsgcLayoutItem

### MoveItem

Moves aItem into aNewParent (nil is the root) at aIndex, clamped. False for a nil item, a parent that is not a container or a parent inside aItem.

```pascal
function MoveItem(aItem, aNewParent: TsgcLayoutItem; aIndex: Integer): Boolean;
```

```cpp
bool __fastcall MoveItem(TsgcLayoutItem * aItem, TsgcLayoutItem * aNewParent, int aIndex);
```

**Returns:** Boolean

### HideItem

Sets or clears UserHidden of the item.

```pascal
procedure HideItem(const aName: string);
```

```cpp
void __fastcall HideItem(const UnicodeString aName);
```

### ShowItem

Sets or clears UserHidden of the item.

```pascal
procedure ShowItem(const aName: string);
```

```cpp
void __fastcall ShowItem(const UnicodeString aName);
```

### SaveToJSON

The layout as JSON. Default values are left out.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

**Returns:** string

### LoadFromJSON

Applies a saved layout. The text is checked in full first: invalid JSON, another format or a newer version return False and change nothing.

```pascal
function LoadFromJSON(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadFromJSON(const UnicodeString aJSON);
```

**Returns:** Boolean

