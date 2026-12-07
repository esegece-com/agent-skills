# TsgcNavigationModel

kind: class
unit: sgcNavigation_Model

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationModel** is the framework neutral model of a navigation bar. Every bar owns one, published through its **Model** property, and a model can also be created on its own, with no control, to render a bar as an image or to test the layout. It has no VCL or FMX dependency and builds on every platform. It is meant to be used from the main thread.

### Example

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_Render;

var
  oModel: TsgcNavigationModel;
  vIndex: Integer;
  vPart: TsgcNavigationPart;
begin
  oModel := TsgcNavigationModel.Create;
  try
    oModel.Items.AddItem('Main', '', True);
    oModel.Items.AddItem('Dashboard', 'D');
    oModel.Items.AddItem('Inbox', 'I').Badge := '12';
    oModel.Items.AddItem('Reports', 'R');
    oModel.Items.AddItem('Settings', 'S');
    oModel.SelectedIndex := 1;
    oModel.Theme := utDark;

    // 220 x 320 logical pixels, written at scale 2 as 440 x 640 pixels
    sgcNavigationSaveToPNG(oModel, 'navigation.png', 220, 320, 2);
    sgcNavigationSaveToSVG(oModel, 'navigation.svg', 220, 320);

    // the icon rail of the same bar
    oModel.Collapsed := True;
    sgcNavigationSaveToPNG(oModel, 'navigation_rail.png',
      oModel.CurrentWidth, 320);

    // the row under a point, after a Layout at the same width and scale
    oModel.Collapsed := False;
    oModel.Layout(220, 1);
    vIndex := oModel.HitTest(40, 60, vPart);
    if vIndex >= 0 then
      WriteLn('Hit: ', oModel.Items[vIndex].Caption);
    WriteLn('Content height: ', Round(oModel.ContentHeight));
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `CommandSource: IsgcUICommandSource (read-only)` | [IsgcUICommandSource](./IsgcUICommandSource.md) |  |
| `ShowFocus: Boolean` | `Boolean` | Paints the focus rectangle. The control sets it while the keyboard is used. |
| `HotIndex: Integer` | `Integer` | The item under the mouse, -1 when none. |
| `PressedIndex: Integer` | `Integer` | The item being pressed, -1 when none. |
| `FocusedIndex: Integer` | `Integer` | The item with the keyboard focus, -1 when none. |
| `LayoutScale: Double (read-only)` | `Double` | The scale of the last Layout. |
| `LayoutWidth: Integer (read-only)` | `Integer` | The width of the last Layout, device pixels. |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](./TsgcNavigationItems.md) |  |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](./TsgcNavigationMode.md) |  |
| `Collapsed: Boolean` | `Boolean` |  |
| `ShowMenuButton: Boolean` | `Boolean` |  |
| `ExpandedWidth: Integer` | `Integer` |  |
| `CollapsedWidth: Integer` | `Integer` |  |
| `ItemHeight: Integer` | `Integer` |  |
| `GroupHeight: Integer` | `Integer` |  |
| `Indent: Integer` | `Integer` |  |
| `AllowMultiExpand: Boolean` | `Boolean` |  |
| `SelectedIndex: Integer` | `Integer` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |  |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |  |
| `Filter: string` | `string` |  |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](./TsgcNavigationFilterMode.md) |  |
| `ShowSearch: Boolean` | `Boolean` |  |
| `SearchPlaceholder: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnActivateItem: TsgcNavigationActivateEvent` | [TsgcNavigationActivateEvent](./TsgcNavigationActivateEvent.md) |  |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The model changed and needs a repaint. The bar assigns it, so use it only on a model created on its own. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
function GroupOf(aIndex: Integer): Integer;
function IsItemShown(aIndex: Integer): Boolean;
function IsItemFocusable(aIndex: Integer): Boolean;
procedure Layout(aWidth: Integer; aScale: Double = 1; aHeight: Double = 0; aScrollY: Double = 0);
function ContentHeight: Double;
function FooterRect: TsgcUIRect;
function IsFooterItem(aIndex: Integer): Boolean;
function HitTest(aX, aY: Double; out aPart: TsgcNavigationPart): Integer;
function HitTest(aX, aY: Double): Integer;
function NextVisible(aIndex: Integer): Integer;
function PrevVisible(aIndex: Integer): Integer;
procedure ToggleGroup(aIndex: Integer);
function ParentOf(aIndex: Integer): Integer;
function HasChildren(aIndex: Integer): Boolean;
function IsItemExpanded(aIndex: Integer): Boolean;
procedure ExpandAll;
procedure CollapseAll;
procedure Expand(aIndex: Integer; aRecursive: Boolean = False);
procedure Collapse(aIndex: Integer);
function ItemPath(aIndex: Integer): string;
function MatchPositions(aIndex: Integer): TsgcFuzzyPositions;
function SearchRect: TsgcUIRect;
function MenuRect: TsgcUIRect;
procedure ActivateItem(aIndex: Integer; aPart: TsgcNavigationPart = npItem);
procedure DefaultActivateItem(aIndex: Integer; aPart: TsgcNavigationPart = npItem; aComponent: TComponent = nil);
function HandleKey(aKey: TsgcNavigationKey; aShift: TShiftState; aRightToLeft: Boolean): Boolean;
function HandleChar(aChar: Char): Boolean;
procedure ResetTypeAhead;
function CurrentWidth: Integer;
function GetAccent: TsgcUIColor;
```

| Methods | Description |
| --- | --- |
| `GroupOf` | The group header an item belongs to, -1 when the item is a group or no group precedes it. |
| `IsItemShown` | Whether the item gets a row with the current Mode, Collapsed and group state. |
| `IsItemFocusable` | Whether the keyboard can stop on the item: shown, enabled, and not a group header, except in the expanded accordion. |
| `Layout` | Computes the rows for a bar aWidth device pixels wide. aScale multiplies every logical size. |
| `ContentHeight` | Height of the rows plus the padding of the last Layout, device pixels. |
| `HitTest` | The item at a point in content coordinates of the last Layout, -1 when none. aPart is npItem, or npExpander on the expander of an accordion group. An overload has no aPart. Disabled items are reported, a rail separator is not. |
| `NextVisible` | The next focusable item, -1 when none. NextVisible(-1) is the first one. |
| `PrevVisible` | The previous focusable item, -1 when none. PrevVisible(Items.Count) is the last one. |
| `ToggleGroup` | Expands or collapses a group header. Expanding collapses the other groups when AllowMultiExpand is False. |
| `CurrentWidth` | The logical width for the current Collapsed state, ExpandedWidth or CollapsedWidth. |
| `GetAccent` | The accent colour in use: AccentColor, or the accent of the theme when it is 0. |

## Method details

### GroupOf

The group header an item belongs to, -1 when the item is a group or no group precedes it.

```pascal
function GroupOf(aIndex: Integer): Integer;
```

```cpp
int __fastcall GroupOf(int aIndex);
```

**Returns:** Integer

### IsItemShown

Whether the item gets a row with the current Mode, Collapsed and group state.

```pascal
function IsItemShown(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsItemShown(int aIndex);
```

**Returns:** Boolean

### IsItemFocusable

Whether the keyboard can stop on the item: shown, enabled, and not a group header, except in the expanded accordion.

```pascal
function IsItemFocusable(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsItemFocusable(int aIndex);
```

**Returns:** Boolean

### Layout

Computes the rows for a bar aWidth device pixels wide. aScale multiplies every logical size.

```pascal
procedure Layout(aWidth: Integer; aScale: Double = 1; aHeight: Double = 0; aScrollY: Double = 0);
```

```cpp
void __fastcall Layout(int aWidth, double aScale = 1, double aHeight = 0, double aScrollY = 0);
```

### ContentHeight

Height of the rows plus the padding of the last Layout, device pixels.

```pascal
function ContentHeight: Double;
```

```cpp
double __fastcall ContentHeight();
```

**Returns:** Double

### HitTest

The item at a point in content coordinates of the last Layout, -1 when none. aPart is npItem, or npExpander on the expander of an accordion group. An overload has no aPart. Disabled items are reported, a rail separator is not.

```pascal
function HitTest(aX, aY: Double; out aPart: TsgcNavigationPart): Integer;
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY, TsgcNavigationPart &aPart);
int __fastcall HitTest(double aX, double aY);
```

**Returns:** Integer

### NextVisible

The next focusable item, -1 when none. NextVisible(-1) is the first one.

```pascal
function NextVisible(aIndex: Integer): Integer;
```

```cpp
int __fastcall NextVisible(int aIndex);
```

**Returns:** Integer

### PrevVisible

The previous focusable item, -1 when none. PrevVisible(Items.Count) is the last one.

```pascal
function PrevVisible(aIndex: Integer): Integer;
```

```cpp
int __fastcall PrevVisible(int aIndex);
```

**Returns:** Integer

### ToggleGroup

Expands or collapses a group header. Expanding collapses the other groups when AllowMultiExpand is False.

```pascal
procedure ToggleGroup(aIndex: Integer);
```

```cpp
void __fastcall ToggleGroup(int aIndex);
```

### CurrentWidth

The logical width for the current Collapsed state, ExpandedWidth or CollapsedWidth.

```pascal
function CurrentWidth: Integer;
```

```cpp
int __fastcall CurrentWidth();
```

**Returns:** Integer

### GetAccent

The accent colour in use: AccentColor, or the accent of the theme when it is 0.

```pascal
function GetAccent: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall GetAccent();
```

**Returns:** TsgcUIColor

