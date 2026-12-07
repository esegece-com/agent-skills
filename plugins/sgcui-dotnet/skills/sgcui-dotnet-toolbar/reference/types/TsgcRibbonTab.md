# TsgcRibbonTab

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonTab** is a tab of the ribbon, an item of the **Tabs** collection (TsgcRibbonTabs). A tab holds the groups shown in the body when it is selected.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Contextual tabs

A contextual tab, such as Picture Format or Table Design, is a normal tab with a **ContextColor**. The application shows it with Visible when the selection needs it and hides it again later, usually from the event that reports the selection. The ribbon does not track the selection itself.

```csharp
TsgcRibbonTab oPictureTab = oRibbon.Tabs.Add();
oPictureTab.Caption = "Picture Format";
oPictureTab.ContextColor = 0xFF7A3DB8;
oPictureTab.Visible = false;
// later, when a picture is selected
oPictureTab.Visible = true;
oRibbon.ActiveTab = oPictureTab.Index;
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `string Caption { get; set; }` | `string` | Text of the tab. It is also the key that SaveLayout stores for the active tab. |
| `TsgcRibbonCollectionBase Collection { get; }` | [TsgcRibbonCollectionBase](TsgcRibbonCollectionBase.md) | |
| `uint ContextColor { get; set; }` | `uint` | Colour of a contextual tab, as $AARRGGBB. 0 (default) is a normal tab. A contextual tab gets a coloured band and a tinted caption. |
| `string EffectiveKeyTip { get; }` | `string` | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `TsgcRibbonGroups Groups { get; set; }` | `TsgcRibbonGroups` | The groups of the tab, from left to right. |
| `int Index { get; }` | `int` | |
| `string KeyTip { get; set; }` | `string` | Explicit KeyTip. Empty (default) assigns one automatically. See KeyTips. |
| `bool Shown { get; }` | `bool` | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `bool Visible { get; set; }` | `bool` | Default True. A hidden tab takes no space; when the active tab is hidden the first visible tab is shown. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `string ToString()` | `string` | |

