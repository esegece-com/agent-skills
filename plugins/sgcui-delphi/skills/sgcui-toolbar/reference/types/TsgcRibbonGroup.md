# TsgcRibbonGroup

kind: class
unit: sgcToolbar_Ribbon_Model

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonGroup** is a group of a tab, an item of its **Groups** collection (TsgcRibbonGroups). It holds items and shows its caption below them. When the ribbon is too narrow, groups reduce step by step, see Adaptive layout.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Example

```pascal
oGroup := oTab.Groups.Add;
oGroup.Caption := 'Font';
oGroup.ImageIndex := 4;             // shown when the group is collapsed
oGroup.ShowDialogLauncher := True;  // fires OnDialogLauncherClick
oGroup.ReducePriority := 10;        // keeps its size longer than priority 0
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Level: TsgcRibbonGroupLevel (read-only)` | [TsgcRibbonGroupLevel](./TsgcRibbonGroupLevel.md) | The level of the last layout: rglLarge, rglMedium, rglSmall or rglCollapsed. |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Results of the last layout, device pixels. |
| `CaptionRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Results of the last layout, device pixels. |
| `LauncherRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Results of the last layout, device pixels. |
| `Shown: Boolean (read-only)` | `Boolean` | Results of the last layout, device pixels. |
| `EffectiveKeyTip: string (read-only)` | `string` | Results of the last layout, device pixels. |
| `LauncherEffectiveKeyTip: string (read-only)` | `string` | Results of the last layout, device pixels. |
| `Caption: string` | `string` | Text below the items, and the caption of the collapsed button. |
| `Items: TsgcRibbonItems` | [TsgcRibbonItems](./TsgcRibbonItems.md) | The items of the group. |
| `Visible: Boolean` | `Boolean` | Default True. |
| `KeyTip: string` | `string` | KeyTip of the collapsed group button. Empty (default) assigns one automatically. |
| `ImageIndex: Integer` | `Integer` | Icon of the collapsed group button, an index into LargeImages (or Images scaled up). Default -1. |
| `ShowDialogLauncher: Boolean` | `Boolean` | Shows the small launcher button at the right of the caption, which fires OnDialogLauncherClick. Default False. |
| `LauncherKeyTip: string` | `string` | KeyTip of the launcher. Empty assigns one automatically. |
| `ReducePriority: Integer` | `Integer` | Order of reduction when space is short: lower values reduce first; on a tie the rightmost group reduces first. Default 0. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

