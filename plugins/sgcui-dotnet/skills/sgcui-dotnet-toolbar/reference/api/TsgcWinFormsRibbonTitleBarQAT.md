# TsgcWinFormsRibbonTitleBarQAT

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `string HintText { get; }` | `string` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsRibbon Ribbon { get; }` | `TsgcWinFormsRibbon` |
| `TsgcWinFormsRibbonForm RibbonForm { get; }` | `TsgcWinFormsRibbonForm` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `bool FrameHitTest(int aX, int aY)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `int PreferredWidth()` | `int` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `int RowTop()` | `int` |

