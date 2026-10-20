# TsgcWinFormsEditorPopupView

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; set; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int PPI { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

