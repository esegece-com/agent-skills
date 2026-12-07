# TsgcWinFormsPivotPrefilterBuilder

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.WinForms
host: WinForms

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPivotPrefilterEditor Editor { get; }` | [TsgcPivotPrefilterEditor](../types/TsgcPivotPrefilterEditor.md) |
| `uint FrameCount { get; }` | `uint` |
| `Control InplaceEditor { get; }` | `Control` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPivotPrefilterView View { get; }` | [TsgcPivotPrefilterView](../types/TsgcPivotPrefilterView.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelEdit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool CommitEdit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

