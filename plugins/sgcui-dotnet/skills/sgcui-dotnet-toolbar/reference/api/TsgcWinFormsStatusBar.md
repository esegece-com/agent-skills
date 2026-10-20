# TsgcWinFormsStatusBar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLStatusBar, TsgcFMXStatusBar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcStatusBarModel Model { get; }` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) |
| `TsgcStatusBarPanelEvent OnPanelClick { get; set; }` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcStatusBarPanels Panels { get; }` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) |
| `bool SizeGrip { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle GripRect()` | `Rectangle` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `int PanelAtPos(int X, int Y)` | `int` |
| `Rectangle PanelRect(int aIndex)` | `Rectangle` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetIndicator(int aIndex, TsgcStatusIndicatorState aState)` | `void` |
| `void SetPanelText(int aIndex, string aText)` | `void` |
| `void SetPanelVisible(int aIndex, bool aValue)` | `void` |
| `void SetProgress(int aIndex, int aValue)` | `void` |

