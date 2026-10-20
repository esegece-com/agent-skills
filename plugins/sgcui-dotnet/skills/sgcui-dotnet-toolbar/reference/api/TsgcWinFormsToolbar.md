# TsgcWinFormsToolbar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms
host: WinForms
delphi: TsgcVCLToolbar, TsgcFMXToolbar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ButtonSize { get; set; }` | `int` |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `uint FrameCount { get; }` | `uint` |
| `ImageList Images { get; set; }` | `ImageList` |
| `TsgcToolbarItems Items { get; }` | [TsgcToolbarItems](../types/TsgcToolbarItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcToolbarModel Model { get; }` | [TsgcToolbarModel](../types/TsgcToolbarModel.md) |
| `TsgcToolbarItemEvent OnItemClick { get; set; }` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) |
| `ContextMenuStrip OverflowMenu { get; }` | `ContextMenuStrip` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `int Spacing { get; set; }` | `int` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickItem(int aIndex)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `int ItemAtPos(int X, int Y)` | `int` |
| `Rectangle ItemRect(int aIndex)` | `Rectangle` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `Rectangle OverflowRect()` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void UpdateCommands()` | `void` |

