# TsgcRibbonGroup

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonGroup** is a group of a tab, an item of its **Groups** collection (TsgcRibbonGroups). It holds items and shows its caption below them. When the ribbon is too narrow, groups reduce step by step, see Adaptive layout.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Example

```csharp
TsgcRibbonGroup oGroup = oTab.Groups.Add();
oGroup.Caption = "Font";
oGroup.ImageIndex = 4;
oGroup.ShowDialogLauncher = true;
oGroup.ReducePriority = 10;
oRibbon.OnDialogLauncherClick += (Sender, aGroup) => ShowFontDialog();
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Results of the last layout, device pixels. |
| `string Caption { get; set; }` | `string` | Text below the items, and the caption of the collapsed button. |
| `TsgcUIRect CaptionRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Results of the last layout, device pixels. |
| `TsgcRibbonCollectionBase Collection { get; }` | [TsgcRibbonCollectionBase](TsgcRibbonCollectionBase.md) | |
| `string EffectiveKeyTip { get; }` | `string` | Results of the last layout, device pixels. |
| `int ImageIndex { get; set; }` | `int` | Icon of the collapsed group button, an index into LargeImages (or Images scaled up). Default -1. |
| `int Index { get; }` | `int` | |
| `TsgcRibbonItems Items { get; set; }` | `TsgcRibbonItems` | The items of the group. |
| `string KeyTip { get; set; }` | `string` | KeyTip of the collapsed group button. Empty (default) assigns one automatically. |
| `string LauncherEffectiveKeyTip { get; }` | `string` | Results of the last layout, device pixels. |
| `string LauncherKeyTip { get; set; }` | `string` | KeyTip of the launcher. Empty assigns one automatically. |
| `TsgcUIRect LauncherRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Results of the last layout, device pixels. |
| `TsgcRibbonGroupLevel Level { get; }` | [TsgcRibbonGroupLevel](TsgcRibbonGroupLevel.md) | The level of the last layout: rglLarge, rglMedium, rglSmall or rglCollapsed. |
| `int ReducePriority { get; set; }` | `int` | Order of reduction when space is short: lower values reduce first; on a tie the rightmost group reduces first. Default 0. |
| `bool ShowDialogLauncher { get; set; }` | `bool` | Shows the small launcher button at the right of the caption, which fires OnDialogLauncherClick. Default False. |
| `bool Shown { get; }` | `bool` | Results of the last layout, device pixels. |
| `bool Visible { get; set; }` | `bool` | Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `string ToString()` | `string` | |

