# TsgcWinFormsTimeSpanEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLTimeSpanEdit, TsgcFMXTimeSpanEdit (unit sgcEditors_VCL_TimeSpan)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowNegative { get; set; }` | `bool` |
| `TsgcTimeSpanDisplayFormat DisplayFormat { get; set; }` | [TsgcTimeSpanDisplayFormat](../types/TsgcTimeSpanDisplayFormat.md) |
| `uint FrameCount { get; }` | `uint` |
| `int Increment { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `TimeSpan MaxValue { get; set; }` | `TimeSpan` |
| `TimeSpan MinValue { get; set; }` | `TimeSpan` |
| `TsgcEditorsTimeSpan Model { get; }` | [TsgcEditorsTimeSpan](../types/TsgcEditorsTimeSpan.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcTimeSpanSegments Segments { get; set; }` | [TsgcTimeSpanSegments](../types/TsgcTimeSpanSegments.md) |
| `bool ShowButtons { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TimeSpan Value { get; set; }` | `TimeSpan` |

## Events

| Event | Handler |
| --- | --- |
| `ValueChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

