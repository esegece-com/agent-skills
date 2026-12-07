# TsgcWinFormsLayoutControl

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLLayoutControl, TsgcFMXLayoutControl (unit sgcEditors_VCL_Layout)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlignCaptions { get; set; }` | `bool` |
| `bool AutoAddControls { get; set; }` | `bool` |
| `bool AutoScroll { get; set; }` | `bool` |
| `bool AutoSize { get; set; }` | `bool` |
| `bool AutoTabOrder { get; set; }` | `bool` |
| `Color BackColor { get; set; }` | `Color` |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) |
| `int CaptionSpacing { get; set; }` | `int` |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `uint FrameCount { get; }` | `uint` |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxScrollY { get; }` | `int` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `int ScrollY { get; set; }` | `int` |
| `TsgcUITextStyle TextStyle { get; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `LayoutChanged` | `EventHandler` |
| `TabChanged` | [TsgcLayoutTabEvent](../types/TsgcLayoutTabEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsLayoutItem AddControl(Control aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcWinFormsLayoutItem](../types/TsgcWinFormsLayoutItem.md) |
| `void BeginInit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `bool CycleTab(int aStep)` | `bool` |
| `void EndInit()` | `void` |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Size GetPreferredSize(Size proposedSize)` | `Size` |
| `void HideItem(string aName)` | `void` |
| `TsgcWinFormsLayoutItem ItemOfControl(Control aControl)` | [TsgcWinFormsLayoutItem](../types/TsgcWinFormsLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void RefreshLayout()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ResetBackColor()` | `void` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void ScrollInView(Control aControl)` | `void` |
| `bool SelectTab(TsgcLayoutItem aTabs, int aTab)` | `bool` |
| `bool ShouldSerializeBackColor()` | `bool` |
| `void ShowItem(string aName)` | `void` |

