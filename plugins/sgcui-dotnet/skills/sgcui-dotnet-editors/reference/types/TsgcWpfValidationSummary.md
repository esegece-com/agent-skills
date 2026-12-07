# TsgcWpfValidationSummary

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Wpf

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHide { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcWpfValidator Validator { get; set; }` | [TsgcWpfValidator](TsgcWpfValidator.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnItemClick` | [TsgcUIValidationItemEvent](TsgcUIValidationItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

