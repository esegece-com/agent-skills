# TsgcGridCardOptions

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The design settings of the card view, in the unit sgcGrid_Card (no VCL or FMX dependency), Registered edition only (SGC_GRID_ADVANCED). TsgcVCLGrid, TsgcFMXGrid and TsgcGridRenderOptions publish it as **CardOptions**; it is used while ViewStyle is gvsCard. The card options are not part of the saved layout.

### Types

| Type | Values |
| --- | --- |
| TsgcGridViewStyle | gvsTable (the table), gvsCard (the cards). |
| TsgcGridCardImagePosition | gciTop, gciLeft. |
| TsgcGridCardNavigation | gcnLeft, gcnRight, gcnUp, gcnDown, gcnHome, gcnEnd, gcnPageUp, gcnPageDown, gcnFirst, gcnLast: the moves of TsgcGridCardLayout.Navigate. |
| TsgcGridCardPart | gcpNone, gcpCard, gcpCaption, gcpField, gcpFieldCaption, gcpImage: the part of a card under a point. The renderer reports them as ghpCard, ghpCardCaption, ghpCardField, ghpCardFieldCaption and ghpCardImage. |

### TsgcGridCardLayout

The card geometry, returned by the renderer as CardLayout. Every card frame prepares it, and TsgcGridRenderer.PrepareCards(aData, aWidth) prepares it for a host or for printing. All cards share one size, so every member costs the same for any card index. Coordinates are content coordinates in DIPs, laid out left to right.

| Member | Description |
| --- | --- |
| CardsPerBand, BandCount, BandPitch | Cards in a band, bands for the view rows, and the height of a band with its spacing (one scroll line). |
| CardW, CardH | The size of a card. |
| Fields[i], FieldCount | The Columns indexes of the fields: the visible columns in display order, without the caption and image columns. |
| CaptionColumn, ImageColumn | The Columns index of the caption and image columns, -1 when absent. |
| CardRect(aIndex), CaptionRect(aIndex), ImageRect(aIndex) | The rectangles of a card (a view row) and of its parts; empty when out of range or absent. |
| FieldRect, FieldCaptionRect, FieldValueRect(aIndex, aField) | The rectangles of a field (aField is a Columns index) and of its caption and value. The editor opens over FieldValueRect. |
| HitTest(aX, aY, out aIndex, aField, aPart) | The card, the field (for gcpField and gcpFieldCaption, else -1) and the part under a point. |
| VisibleRange(aScrollY, aHeight, out aFirst, aLast) | The cards that intersect the viewport; aLast is less than aFirst when there are none. |
| Navigate(aIndex, aNav, aPageBands): Integer | The card reached from aIndex by a move; -1 when there are no cards. Left and Right are swapped in right to left. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string CaptionField { get; set; }` | `string` | FieldName of the column shown in the caption bar. Empty (default): no caption bar. |
| `int CardColumns { get; set; }` | `int` | Cards per band; 0 (default) is as many as fit, a number is a fixed count with the cards stretched to fill. |
| `int CardHeight { get; set; }` | `int` | Card height; 0 (default) is automatic: caption, image, one row per field and padding. |
| `int CardSpacing { get; set; }` | `int` | Space between the cards, 8 by default. |
| `int CardWidth { get; set; }` | `int` | Card width; the minimum width when CardColumns is greater than 0. 240 by default. |
| `int FieldCaptionWidth { get; set; }` | `int` | Width of the captions; 0 (default) is automatic: the widest caption, at most 45% of the card. |
| `string ImageField { get; set; }` | `string` | FieldName of the image column, decoded like a gcdImage cell. Empty (default): no image. |
| `TsgcGridCardImagePosition ImagePosition { get; set; }` | [TsgcGridCardImagePosition](TsgcGridCardImagePosition.md) | gciTop (default) or gciLeft. |
| `int ImageSize { get; set; }` | `int` | Height of the image area with gciTop, width and height with gciLeft; 0 hides the image area. 96 by default. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Public. Raised when a property changes; the grid relays the cards out and repaints. |
| `bool ShowFieldCaptions { get; set; }` | `bool` | Draws the column caption in front of every value. True by default. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(TsgcGridCardOptions aSource)` | `void` | |

