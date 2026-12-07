# TsgcWinFormsDualListBox

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLDualListBox, TsgcFMXDualListBox (unit sgcEditors_VCL_DualList)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string AvailableCaption { get; set; }` | `string` |
| `IList<string> AvailableItems { get; set; }` | `IList<string>` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorsDualList Model { get; }` | [TsgcEditorsDualList](../types/TsgcEditorsDualList.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `string SelectedCaption { get; set; }` | `string` |
| `IList<string> SelectedItems { get; set; }` | `IList<string>` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowFilter { get; set; }` | `bool` |
| `bool ShowReorderButtons { get; set; }` | `bool` |
| `bool SortAvailable { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `Moving` | `EventHandler<TsgcDualListMovingEventArgs>` |
| `SelectedItemsChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `bool MoveAllToAvailable()` | `bool` |
| `bool MoveAllToSelected()` | `bool` |
| `bool MoveDown()` | `bool` |
| `bool MoveToAvailable()` | `bool` |
| `bool MoveToSelected()` | `bool` |
| `bool MoveUp()` | `bool` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

