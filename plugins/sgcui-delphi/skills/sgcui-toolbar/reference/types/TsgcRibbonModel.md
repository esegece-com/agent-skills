# TsgcRibbonModel

kind: class
unit: sgcToolbar_Ribbon_Model

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonModel** holds everything a ribbon shows and does, with no dependency on VCL or FireMonkey: the tabs, the QAT, the backstage commands, the theme, the layout and the events. The ribbon controls own one and publish its properties; **Ribbon.Model** gives access to the rest. The model also compiles for Linux64 and draws itself headless with SaveToPNG and SaveToSVG.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

**Events**

**OnChange** fires on every change and makes the control repaint. **OnGetImage** (TsgcRibbonImageEvent) is how the host supplies the images. The user events (OnItemClick, OnGalleryItemClick, OnDialogLauncherClick, OnTabChange, OnMinimizedChange, OnQATChange, OnItemTextChange, OnApplicationButtonClick and OnBackstageCommand) are fired by the controller and published by the controls, see TsgcVCLRibbon. Sender is the ribbon control.

### TsgcRibbonHit

A record with **Kind** (TsgcRibbonHitKind), **Tab**, **Group**, **Item** (flat item index) and **Index** (gallery or QAT index), -1 when not used. Kind is one of rhkNone, rhkAppButton, rhkTab, rhkItem, rhkItemDropdown, rhkGalleryItem, rhkGalleryUp, rhkGalleryDown, rhkGalleryMore, rhkLauncher, rhkCollapsedGroup, rhkQATItem, rhkQATCustomize, rhkMinimizeButton, rhkScrollLeft, rhkScrollRight and rhkKeyTip.

### Example

```pascal
// a headless snapshot of the ribbon, for documentation or tests
// aWidth and aHeight are logical pixels, the image is 1800 x 316 pixels
Ribbon.Model.SaveToPNG('ribbon.png', 900, Ribbon.Model.PreferredHeight, 2);
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `ScrollPosition: Integer` | `Integer` |  |
| `LayoutScale: Double (read-only)` | `Double` |  |
| `LayoutWidth: Integer (read-only)` | `Integer` |  |
| `LayoutTab: Integer (read-only)` | `Integer` |  |
| `AppButtonRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `QATRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `QATCustomizeRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `QATExternal: Boolean` | `Boolean` |  |
| `QATExternalRect: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `TabRowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `MinimizeRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `BodyRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `ScrollLeftRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `ScrollRightRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |  |
| `HasScroll: Boolean (read-only)` | `Boolean` |  |
| `MaxScroll: Integer (read-only)` | `Integer` |  |
| `AppButtonEffectiveKeyTip: string (read-only)` | `string` |  |
| `HotHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |  |
| `PressedHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |  |
| `FocusedHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |  |
| `KeyTipsVisible: Boolean (read-only)` | `Boolean` |  |
| `KeyTipScope: TsgcRibbonKeyTipScope (read-only)` | [TsgcRibbonKeyTipScope](./TsgcRibbonKeyTipScope.md) |  |
| `Owner: TPersistent` | `TPersistent` |  |
| `CommandSource: TsgcRibbonCommandSource (read-only)` | [TsgcRibbonCommandSource](./TsgcRibbonCommandSource.md) |  |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) | See TsgcRibbonTab. |
| `ActiveTab: Integer` | `Integer` | Default 0. |
| `Minimized: Boolean` | `Boolean` | Default False. |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) | The QAT, a collection of TsgcRibbonQATItem with ItemName. |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) | rqpAbove (default) or rqpBelow. |
| `ShowQAT: Boolean` | `Boolean` | Default True. |
| `ApplicationButtonCaption: string` | `string` | Default 'File'. |
| `ShowApplicationButton: Boolean` | `Boolean` | Default True. |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) | See Backstage. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Default utDefault. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | $AARRGGBB, 0 (default) uses the accent of the theme. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnGetImage: TsgcRibbonImageEvent` | [TsgcRibbonImageEvent](./TsgcRibbonImageEvent.md) |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function GetAccent: TsgcUIColor;
function FindItem(const aName: string): TsgcRibbonItem;
function FlatItemCount: Integer;
function FlatItem(aIndex: Integer): TsgcRibbonItem;
function FlatIndexOf(aItem: TsgcRibbonItem): Integer;
function ActiveTabItem: TsgcRibbonTab;
function PreferredHeight(aScale: Double = 1): Integer;
procedure Layout(aWidth: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): TsgcRibbonHit;
procedure AssignKeyTips;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
function QATOutside: Boolean;
procedure SetKeyTipState(aVisible: Boolean; aScope: TsgcRibbonKeyTipScope);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Groups many changes into one OnChange. |
| `EndUpdate` | Groups many changes into one OnChange. |
| `FindItem` | The first item with that Name, case insensitive, nil when none. |
| `FlatItemCount` | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `FlatItem` | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `FlatIndexOf` | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `ActiveTabItem` | The tab shown, nil when there is none. |
| `PreferredHeight` | Height in device pixels: QAT row (26) when ShowQAT, tab row (26), and body (88) plus group captions (18) when not Minimized, times aScale. |
| `Layout` | Computes every rectangle and the level of every group for a width in device pixels. See Adaptive layout. |
| `HitTest` | The element under a point of the last layout. |
| `AssignKeyTips` | Assigns the EffectiveKeyTip of every element. See KeyTips. |
| `Render` | Paints the ribbon on an sgcUICore canvas. |
| `SaveToPNG` | Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering. |
| `SaveToSVG` | Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering. |
| `SaveLayout` | The user layout as JSON. See Layout persistence. |
| `LoadLayout` | The user layout as JSON. See Layout persistence. |
| `SaveLayoutToFile` | The user layout as JSON. See Layout persistence. |
| `LoadLayoutFromFile` | The user layout as JSON. See Layout persistence. |
| `SaveLayoutToStream` | The user layout as JSON. See Layout persistence. |
| `LoadLayoutFromStream` | The user layout as JSON. See Layout persistence. |

## Method details

### BeginUpdate

Groups many changes into one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups many changes into one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### FindItem

The first item with that Name, case insensitive, nil when none.

```pascal
function FindItem(const aName: string): TsgcRibbonItem;
```

```cpp
TsgcRibbonItem * __fastcall FindItem(const UnicodeString aName);
```

### FlatItemCount

Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test.

```pascal
function FlatItemCount: Integer;
```

```cpp
int __fastcall FlatItemCount();
```

### FlatItem

Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test.

```pascal
function FlatItem(aIndex: Integer): TsgcRibbonItem;
```

```cpp
TsgcRibbonItem * __fastcall FlatItem(int aIndex);
```

### FlatIndexOf

Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test.

```pascal
function FlatIndexOf(aItem: TsgcRibbonItem): Integer;
```

```cpp
int __fastcall FlatIndexOf(TsgcRibbonItem * aItem);
```

### ActiveTabItem

The tab shown, nil when there is none.

```pascal
function ActiveTabItem: TsgcRibbonTab;
```

```cpp
TsgcRibbonTab * __fastcall ActiveTabItem();
```

### PreferredHeight

Height in device pixels: QAT row (26) when ShowQAT, tab row (26), and body (88) plus group captions (18) when not Minimized, times aScale.

```pascal
function PreferredHeight(aScale: Double = 1): Integer;
```

```cpp
int __fastcall PreferredHeight(double aScale = 1);
```

### Layout

Computes every rectangle and the level of every group for a width in device pixels. See Adaptive layout.

```pascal
procedure Layout(aWidth: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth: Integer; aScale: Double; aCanvas: TsgcUICanvas);
```

```cpp
void __fastcall Layout(int aWidth, double aScale, TsgcToolbarMeasureEvent aMeasure);
void __fastcall Layout(int aWidth, double aScale, TsgcUICanvas * aCanvas);
```

### HitTest

The element under a point of the last layout.

```pascal
function HitTest(aX, aY: Double): TsgcRibbonHit;
```

```cpp
TsgcRibbonHit __fastcall HitTest(double aX, double aY);
```

### AssignKeyTips

Assigns the EffectiveKeyTip of every element. See KeyTips.

```pascal
procedure AssignKeyTips;
```

```cpp
void __fastcall AssignKeyTips();
```

### Render

Paints the ribbon on an sgcUICore canvas.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveLayout

The user layout as JSON. See Layout persistence.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### LoadLayout

The user layout as JSON. See Layout persistence.

```pascal
procedure LoadLayout(const aJSON: string);
```

```cpp
void __fastcall LoadLayout(const UnicodeString aJSON);
```

### SaveLayoutToFile

The user layout as JSON. See Layout persistence.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayoutFromFile

The user layout as JSON. See Layout persistence.

```pascal
procedure LoadLayoutFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

### SaveLayoutToStream

The user layout as JSON. See Layout persistence.

```pascal
procedure SaveLayoutToStream(aStream: TStream);
```

```cpp
void __fastcall SaveLayoutToStream(TStream * aStream);
```

### LoadLayoutFromStream

The user layout as JSON. See Layout persistence.

```pascal
procedure LoadLayoutFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadLayoutFromStream(TStream * aStream);
```

