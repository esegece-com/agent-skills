# TsgcWinFormsAIQueryBar

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms
delphi: TsgcVCLAIQueryBar, TsgcFMXAIQueryBar (unit sgcUICore_AI_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AskCaption { get; set; }` | `string` |
| `bool Busy { get; }` | `bool` |
| `string CancelCaption { get; set; }` | `string` |
| `string Explanation { get; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxRecent { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `IReadOnlyList<string> Recent { get; }` | `IReadOnlyList<string>` |
| `bool ShowExplanation { get; set; }` | `bool` |
| `bool ShowSuggestions { get; set; }` | `bool` |
| `IList<string> Suggestions { get; }` | `IList<string>` |
| `object Target { get; set; }` | `object` |
| `string Text { get; set; }` | `string` |
| `string TextPrompt { get; set; }` | `string` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string UndoCaption { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAnswered` | `EventHandler` |
| `OnBeforeAsk` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) |
| `OnError` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Task<bool> AskAsync()` | `Task<bool>` |
| `void Cancel()` | `void` |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void Undo()` | `void` |

