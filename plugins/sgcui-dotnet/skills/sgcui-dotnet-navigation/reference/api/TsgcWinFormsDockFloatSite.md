# TsgcWinFormsDockFloatSite

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int FloatIndex { get; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `LayoutEngine LayoutEngine { get; }` | `LayoutEngine` |
| `TsgcWinFormsDockManager Manager { get; }` | `TsgcWinFormsDockManager` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

