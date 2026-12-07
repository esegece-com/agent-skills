# TsgcWinFormsCodeFindBar

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.WinForms
host: WinForms

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TextBox FindEdit { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `double OriginX { get; }` | `double` |
| `double OriginY { get; }` | `double` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TextBox ReplaceEdit { get; }` | `TextBox` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcCodeFindBarView View { get; }` | [TsgcCodeFindBarView](../types/TsgcCodeFindBarView.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Click(TsgcCodeFindBarPart aPart)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void HideBar()` | `void` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void Reposition()` | `void` |
| `void ShowMode(TsgcCodeFindBarMode aMode)` | `void` |

