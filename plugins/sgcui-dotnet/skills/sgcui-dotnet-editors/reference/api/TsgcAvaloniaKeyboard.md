# TsgcAvaloniaKeyboard

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLKeyboard, TsgcFMXKeyboard (unit sgcEditors_VCL_Keyboard)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaKeyboard x:Name="AvaloniaKeyboard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `Control Associate { get; set; }` | `Control` |
| `uint FrameCount { get; }` | `uint` |
| `int KeySize { get; set; }` | `int` |
| `string Layout { get; set; }` | `string` |
| `IList<string> Layouts { get; set; }` | `IList<string>` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcKeyboardModel Model { get; }` | [TsgcKeyboardModel](../types/TsgcKeyboardModel.md) |
| `TsgcUINotifyEvent OnEnterKey { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnHide { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcAvaloniaKeyboardTextEvent OnKeyText { get; set; }` | [TsgcAvaloniaKeyboardTextEvent](../types/TsgcAvaloniaKeyboardTextEvent.md) |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowHideKey { get; set; }` | `bool` |
| `bool ShowLayoutKey { get; set; }` | `bool` |
| `bool ShowNumericKey { get; set; }` | `bool` |
| `Control Target { get; }` | `Control` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool PressKey(int aIndex)` | `bool` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

