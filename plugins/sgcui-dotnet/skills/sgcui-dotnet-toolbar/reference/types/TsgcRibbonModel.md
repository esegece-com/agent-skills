# TsgcRibbonModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonModel** holds everything a ribbon shows and does, with no dependency on VCL or FireMonkey: the tabs, the QAT, the backstage commands, the theme, the layout and the events. The ribbon controls own one and publish its properties; **Ribbon.Model** gives access to the rest. The model also compiles for Linux64 and draws itself headless with SaveToPNG and SaveToSVG.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### TsgcRibbonHit

A record with **Kind** (TsgcRibbonHitKind), **Tab**, **Group**, **Item** (flat item index) and **Index** (gallery or QAT index), -1 when not used. Kind is one of rhkNone, rhkAppButton, rhkTab, rhkItem, rhkItemDropdown, rhkGalleryItem, rhkGalleryUp, rhkGalleryDown, rhkGalleryMore, rhkLauncher, rhkCollapsedGroup, rhkQATItem, rhkQATCustomize, rhkMinimizeButton, rhkScrollLeft, rhkScrollRight and rhkKeyTip.

### Example

```csharp
// SaveToPNG is an extension method of esegece.sgcToolbar.Rendering
oRibbon.Model.SaveToPNG("ribbon.png", 900, oRibbon.Model.PreferredHeight(), 2);
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | $AARRGGBB, 0 (default) uses the accent of the theme. |
| `int ActiveTab { get; set; }` | `int` | Default 0. |
| `string AppButtonEffectiveKeyTip { get; }` | `string` | |
| `TsgcUIRect AppButtonRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `string ApplicationButtonCaption { get; set; }` | `string` | Default 'File'. |
| `TsgcRibbonBackstageCommands BackstageCommands { get; set; }` | [TsgcRibbonBackstageCommands](TsgcRibbonBackstageCommands.md) | See Backstage. |
| `TsgcUIRect BodyRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `TsgcRibbonCommandSource CommandSource { get; }` | [TsgcRibbonCommandSource](TsgcRibbonCommandSource.md) | |
| `TsgcRibbonHit FocusedHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) | |
| `bool HasScroll { get; }` | `bool` | |
| `TsgcRibbonHit HotHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) | |
| `TsgcRibbonKeyTipScope KeyTipScope { get; }` | [TsgcRibbonKeyTipScope](TsgcRibbonKeyTipScope.md) | |
| `bool KeyTipsVisible { get; }` | `bool` | |
| `double LayoutScale { get; }` | `double` | |
| `int LayoutTab { get; }` | `int` | |
| `int LayoutWidth { get; }` | `int` | |
| `int MaxScroll { get; }` | `int` | |
| `TsgcUIRect MinimizeRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `bool Minimized { get; set; }` | `bool` | Default False. |
| `TsgcUINotifyEvent OnApplicationButtonClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcRibbonBackstageCommandEvent OnBackstageCommand { get; set; }` | [TsgcRibbonBackstageCommandEvent](TsgcRibbonBackstageCommandEvent.md) | |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcRibbonGroupEvent OnDialogLauncherClick { get; set; }` | [TsgcRibbonGroupEvent](TsgcRibbonGroupEvent.md) | |
| `TsgcRibbonGalleryItemEvent OnGalleryItemClick { get; set; }` | [TsgcRibbonGalleryItemEvent](TsgcRibbonGalleryItemEvent.md) | |
| `TsgcRibbonImageEvent OnGetImage { get; set; }` | [TsgcRibbonImageEvent](TsgcRibbonImageEvent.md) | |
| `TsgcRibbonItemEvent OnItemClick { get; set; }` | [TsgcRibbonItemEvent](TsgcRibbonItemEvent.md) | |
| `TsgcRibbonItemEvent OnItemTextChange { get; set; }` | [TsgcRibbonItemEvent](TsgcRibbonItemEvent.md) | |
| `TsgcUINotifyEvent OnMinimizedChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnQATChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `object Owner { get; set; }` | `object` | |
| `TsgcRibbonHit PressedHit { get; set; }` | [TsgcRibbonHit](TsgcRibbonHit.md) | |
| `TsgcUIRect QATCustomizeRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `TsgcRibbonQATPosition QATPosition { get; set; }` | [TsgcRibbonQATPosition](TsgcRibbonQATPosition.md) | rqpAbove (default) or rqpBelow. |
| `TsgcUIRect QATRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `TsgcRibbonQATItems QuickAccess { get; set; }` | [TsgcRibbonQATItems](TsgcRibbonQATItems.md) | The QAT, a collection of TsgcRibbonQATItem with ItemName. |
| `TsgcUIRect ScrollLeftRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `int ScrollPosition { get; set; }` | `int` | |
| `TsgcUIRect ScrollRightRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `bool ShowApplicationButton { get; set; }` | `bool` | Default True. |
| `bool ShowQAT { get; set; }` | `bool` | Default True. |
| `TsgcUIRect TabRowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | |
| `TsgcRibbonTabs Tabs { get; set; }` | [TsgcRibbonTabs](TsgcRibbonTabs.md) | See TsgcRibbonTab. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | Default utDefault. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcRibbonTab ActiveTabItem()` | [TsgcRibbonTab](TsgcRibbonTab.md) | The tab shown, nil when there is none. |
| `void Assign(object Source)` | `void` | |
| `void AssignKeyTips()` | `void` | Assigns the EffectiveKeyTip of every element. See KeyTips. |
| `void BeginUpdate()` | `void` | Groups many changes into one OnChange. |
| `void EndUpdate()` | `void` | Groups many changes into one OnChange. |
| `TsgcRibbonItem FindItem(string aName)` | [TsgcRibbonItem](TsgcRibbonItem.md) | The first item with that Name, case insensitive, nil when none. |
| `int FlatIndexOf(TsgcRibbonItem aItem)` | `int` | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `TsgcRibbonItem FlatItem(int aIndex)` | [TsgcRibbonItem](TsgcRibbonItem.md) | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `int FlatItemCount()` | `int` | Every item of every tab in tab, group and item order, hidden ones included: a stable index used by the accessibility keys and the hit test. |
| `uint GetAccent()` | `uint` | |
| `TsgcRibbonHit HitTest(double aX, double aY)` | [TsgcRibbonHit](TsgcRibbonHit.md) | The element under a point of the last layout. |
| `void Layout(int aWidth, double aScale, TsgcUICanvas aCanvas)` | `void` | Computes every rectangle and the level of every group for a width in device pixels. See Adaptive layout. |
| `void Layout(int aWidth, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` | Computes every rectangle and the level of every group for a width in device pixels. See Adaptive layout. |
| `void LoadLayout(string aJSON)` | `void` | The user layout as JSON. See Layout persistence. |
| `void LoadLayoutFromFile(string aFileName)` | `void` | The user layout as JSON. See Layout persistence. |
| `void LoadLayoutFromStream(Stream aStream)` | `void` | The user layout as JSON. See Layout persistence. |
| `int PreferredHeight(double aScale)` | `int` | Height in device pixels: QAT row (26) when ShowQAT, tab row (26), and body (88) plus group captions (18) when not Minimized, times aScale. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paints the ribbon on an sgcUICore canvas. |
| `string SaveLayout()` | `string` | The user layout as JSON. See Layout persistence. |
| `void SaveLayoutToFile(string aFileName)` | `void` | The user layout as JSON. See Layout persistence. |
| `void SaveLayoutToStream(Stream aStream)` | `void` | The user layout as JSON. See Layout persistence. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Write the ribbon to a stream or a file, with no window. aWidth and aHeight are logical pixels and the image is scaled by aScale. See Headless rendering. |
| `void SetKeyTipState(bool aVisible, TsgcRibbonKeyTipScope aScope)` | `void` | |

