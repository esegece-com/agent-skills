# TsgcWinFormsValidationSummary

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms
delphi: TsgcVCLValidationSummary, TsgcFMXValidationSummary (unit sgcUICore_Validation_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHide { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcWinFormsValidator Validator { get; set; }` | `TsgcWinFormsValidator` |

## Events

| Event | Handler |
| --- | --- |
| `OnItemClick` | [TsgcUIValidationItemEvent](../types/TsgcUIValidationItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

