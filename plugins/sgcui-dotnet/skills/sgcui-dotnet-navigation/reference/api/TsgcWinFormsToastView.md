# TsgcWinFormsToastView

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWinFormsToastManager Manager { get; }` | `TsgcWinFormsToastManager` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcToast Toast { get; }` | [TsgcToast](../types/TsgcToast.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Announce(string aText, bool aAssertive)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

