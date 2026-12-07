# TsgcWinFormsValidationSummary

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHide { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcWinFormsValidator Validator { get; set; }` | [TsgcWinFormsValidator](TsgcWinFormsValidator.md) |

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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

