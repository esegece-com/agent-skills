# TsgcWinFormsRibbonBackstage

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLRibbonBackstage, TsgcFMXRibbonBackstage (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int PageIndex { get; set; }` | `int` |
| `IList<TsgcWinFormsRibbonBackstagePage> Pages { get; }` | `IList<TsgcWinFormsRibbonBackstagePage>` |
| `int SelectedCommand { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickCommand(int aIndex)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int CommandAtPos(int X, int Y)` | `int` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `int NavWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SelectPage(int aIndex)` | `void` |

