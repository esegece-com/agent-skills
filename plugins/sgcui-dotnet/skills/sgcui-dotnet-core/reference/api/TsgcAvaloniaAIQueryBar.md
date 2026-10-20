# TsgcAvaloniaAIQueryBar

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLAIQueryBar, TsgcFMXAIQueryBar (unit sgcUICore_AI_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaAIQueryBar x:Name="AvaloniaAIQueryBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `MaxRecentProperty` | `int` | `TsgcAvaloniaAIQueryBar` |
| `ShowExplanationProperty` | `bool` | `TsgcAvaloniaAIQueryBar` |
| `ShowSuggestionsProperty` | `bool` | `TsgcAvaloniaAIQueryBar` |
| `TargetProperty` | `object` | `TsgcAvaloniaAIQueryBar` |
| `TextPromptProperty` | `string` | `TsgcAvaloniaAIQueryBar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaAIQueryBar` |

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
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void Undo()` | `void` |

