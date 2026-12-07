# TsgcRibbonGallery

kind: class
unit: sgcToolbar_Ribbon_Model

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonGallery** is the **Gallery** of an rikGallery item: a grid of image cells shown inline in the group, with up, down and more arrows, and a dropdown with all the cells. See Galleries.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### TsgcRibbonGalleryItem

| Property | Type | Description |
| --- | --- | --- |
| Caption | string | Text of the cell, shown with ShowCaptions and read by screen readers. |
| ImageIndex | Integer | Index into LargeImages. |
| Hint | string | Tooltip of the cell. |
| Tag | Integer | Free for the application. |

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Items: TsgcRibbonGalleryItems` | `TsgcRibbonGalleryItems` | The cells, see below. |
| `Columns: Integer` | `Integer` | Columns shown inline at full size. Default 5. |
| `MinColumns: Integer` | `Integer` | Columns shown inline when the group is reduced to medium. Default 3. |
| `Rows: Integer` | `Integer` | Rows shown inline. Default 1. |
| `ItemWidth: Integer` | `Integer` | Size of a cell in logical pixels. Default 48 x 48. |
| `ItemHeight: Integer` | `Integer` | Size of a cell in logical pixels. Default 48 x 48. |
| `ShowCaptions: Boolean` | `Boolean` | Draws the caption of each cell. Default False. |
| `DropdownColumns: Integer` | `Integer` | Columns of the dropdown. 0 (default) uses Columns. |
| `ItemIndex: Integer` | `Integer` | The selected cell, -1 (default) for none. |
| `TopRow: Integer` | `Integer` | First row shown inline, changed by the up and down arrows. Default 0. |
| `SelectionKind: TsgcRibbonGallerySelection` | `TsgcRibbonGallerySelection` | rgsSingle (default) keeps the chosen cell selected; rgsNone only fires the click. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

