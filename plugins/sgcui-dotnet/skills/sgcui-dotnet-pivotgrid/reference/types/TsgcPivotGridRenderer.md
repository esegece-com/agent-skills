# TsgcPivotGridRenderer

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Overview

**Unit:** sgcPivotGrid_Render

**TsgcPivotGridRenderer** draws a pivot result on any sgcUICore canvas, and is what the VCL and FMX grids use. On its own it produces the headless PNG and SVG output. Create it with `Create(aOptions: TsgcPivotRenderOptions = nil; aFormatRulesOwner: TPersistent = nil)`. In C++ pass NULL for both. See Quick Start headless.

### Helpers

| Routine | Description |
| --- | --- |
| sgcPivotRenderState | An empty TsgcPivotRenderState: no scrolling, selection, hover or column width overrides. |
| sgcPivotSetColumnWidth(var aState, aKey, aWidth) | Sets the width in DIPs of the data column whose ColumnKey is aKey. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPivotResult CurrentResult { get; }` | [TsgcPivotResult](TsgcPivotResult.md) | Read only. The result of the last Render. |
| `TsgcPivotFormatRules FormatRules { get; set; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) | The conditional format rules. |
| `string GrandTotalCaption { get; set; }` | `string` | The captions of the grand totals and of the bottom subtotals. The engine overloads of SaveToPNG and SaveToSVG copy GrandTotalCaption from the engine. |
| `TsgcPivotCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcPivotCellStyleEvent](TsgcPivotCellStyleEvent.md) | The colours and the bold state of a data cell, after the format rules. |
| `TsgcPivotCellTextEvent OnGetCellText { get; set; }` | [TsgcPivotCellTextEvent](TsgcPivotCellTextEvent.md) | The text of a data cell: the formatted value, or the EmptyText of the result when the cell is empty. |
| `TsgcPivotRenderOptions Options { get; set; }` | [TsgcPivotRenderOptions](TsgcPivotRenderOptions.md) | RowLayout, RowHeight, HeaderHeight, IndentWidth, MinColumnWidth, MaxColumnWidth, AutoColumnWidths, GridLines, AlternateRows, TotalsBold, ShowExpandButtons, RepeatItemLabels, BlankRowAfterItem, Theme, AccentColor and FontSize, with the same meaning and defaults as on TsgcVCLPivotGrid. |
| `string TotalCaption { get; set; }` | `string` | The captions of the grand totals and of the bottom subtotals. The engine overloads of SaveToPNG and SaveToSVG copy GrandTotalCaption from the engine. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string ColumnKey(TsgcPivotResult aResult, int aDataCol)` | `string` | The key of a data column, used by the column width overrides. |
| `int ColumnLeft(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aDataCol)` | `int` | |
| `int ColumnWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aDataCol)` | `int` | |
| `int ContentHeight(TsgcPivotResult aResult)` | `int` | The size of the whole content in DIPs. |
| `int ContentWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState)` | `int` | The size of the whole content in DIPs. |
| `int FrozenHeight(TsgcPivotResult aResult)` | `int` | The size of the row headers and of the column headers. |
| `int FrozenWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState)` | `int` | The size of the row headers and of the column headers. |
| `int HeaderRowCount(TsgcPivotResult aResult)` | `int` | |
| `TsgcPivotHitInfo HitTest(TsgcPivotResult aResult, TsgcPivotRenderState aState, double aX, double aY)` | [TsgcPivotHitInfo](TsgcPivotHitInfo.md) | The part under a point. |
| `void MeasurePrintLayout(TsgcPivotResult aResult, TsgcPivotRenderState aState, double aScale, out double aContentWidth, out double aContentHeight, out double aRowHeaderWidth, out double aColumnHeaderHeight)` | `void` | |
| `void Render(TsgcPivotResult aResult, TsgcPivotRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Draws the visible part of a result, aWidth and aHeight in device pixels, aScale device pixels per DIP. |
| `void RenderPrintPage(TsgcPivotResult aResult, TsgcPivotRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aScrollX, double aScrollY)` | `void` | |
| `int RowHeaderCount(TsgcPivotResult aResult)` | `int` | |
| `string RowHeaderKey(int aIndex)` | `string` | |
| `int RowHeaderWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aIndex)` | `int` | |
| `void SaveToSVG(TsgcPivotResult aResult, TsgcPivotRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |
| `void SaveToSVG(TsgcPivotResult aResult, TsgcPivotRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |
| `void SaveToSVG(TsgcPivotEngine aEngine, TsgcPivotRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |
| `void SaveToSVG(TsgcPivotEngine aEngine, TsgcPivotRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |
| `bool VisibleRange(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aWidth, int aHeight, double aScale, out int aFirstRow, out int aLastRow, out int aFirstCol, out int aLastCol)` | `bool` | The first and last visible row items and data columns of a viewport. |

