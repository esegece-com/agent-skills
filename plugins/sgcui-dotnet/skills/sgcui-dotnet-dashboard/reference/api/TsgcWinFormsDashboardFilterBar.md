# TsgcWinFormsDashboardFilterBar

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.WinForms
host: WinForms

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int ChipCount { get; }` | `int` |
| `TsgcWinFormsDashboard Dashboard { get; }` | `TsgcWinFormsDashboard` |
| `int FocusIndex { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsDashboardFilterChip Chips(int aIndex)` | [TsgcWinFormsDashboardFilterChip](../types/TsgcWinFormsDashboardFilterChip.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void RemoveChip(int aIndex)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

