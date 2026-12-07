# TsgcRibbonGallery

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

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

| Property | Type | Description |
| --- | --- | --- |
| `int Columns { get; set; }` | `int` | Columns shown inline at full size. Default 5. |
| `int DropdownColumns { get; set; }` | `int` | Columns of the dropdown. 0 (default) uses Columns. |
| `int ItemHeight { get; set; }` | `int` | Size of a cell in logical pixels. Default 48 x 48. |
| `int ItemIndex { get; set; }` | `int` | The selected cell, -1 (default) for none. |
| `int ItemWidth { get; set; }` | `int` | Size of a cell in logical pixels. Default 48 x 48. |
| `TsgcRibbonGalleryItems Items { get; set; }` | `TsgcRibbonGalleryItems` | The cells, see below. |
| `int MinColumns { get; set; }` | `int` | Columns shown inline when the group is reduced to medium. Default 3. |
| `TsgcRibbonItem Owner { get; }` | [TsgcRibbonItem](TsgcRibbonItem.md) | |
| `int Rows { get; set; }` | `int` | Rows shown inline. Default 1. |
| `TsgcRibbonGallerySelection SelectionKind { get; set; }` | `TsgcRibbonGallerySelection` | rgsSingle (default) keeps the chosen cell selected; rgsNone only fires the click. |
| `bool ShowCaptions { get; set; }` | `bool` | Draws the caption of each cell. Default False. |
| `int TopRow { get; set; }` | `int` | First row shown inline, changed by the up and down arrows. Default 0. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcRibbonGallery Source)` | `void` | |

