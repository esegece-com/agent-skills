# TsgcAvaloniaNumPad

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLNumPad, TsgcFMXNumPad (unit sgcEditors_VCL_NumPad)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNumPad x:Name="AvaloniaNumPad1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DecimalsProperty` | `int` | `TsgcAvaloniaNumPad` |
| `MaxValueProperty` | `double` | `TsgcAvaloniaNumPad` |
| `MinValueProperty` | `double` | `TsgcAvaloniaNumPad` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `Control Associate { get; set; }` | `Control` |
| `int Decimals { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int KeySize { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `TsgcNumPadModel Model { get; }` | [TsgcNumPadModel](../types/TsgcNumPadModel.md) |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcAvaloniaNumPadCommitEvent OnCommit { get; set; }` | [TsgcAvaloniaNumPadCommitEvent](../types/TsgcAvaloniaNumPadCommitEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowLimits { get; set; }` | `bool` |
| `bool ShowSign { get; set; }` | `bool` |
| `Control Target { get; }` | `Control` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcAvaloniaValidator Validator { get; set; }` | [TsgcAvaloniaValidator](../types/TsgcAvaloniaValidator.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Cancel()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool Commit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool PressKey(TsgcEditorNumPadKey aKey)` | `bool` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

