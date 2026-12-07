# TsgcWpfToggleSwitch

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLToggleSwitch, TsgcFMXToggleSwitch (unit sgcEditors_VCL_ToggleSwitch)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfToggleSwitch x:Name="WpfToggleSwitch1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `CaptionProperty` | `string` | `TsgcWpfToggleSwitch` |
| `CheckedProperty` | `bool` | `TsgcWpfToggleSwitch` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfToggleSwitch` |
| `ShowTextProperty` | `bool` | `TsgcWpfToggleSwitch` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool Animated { get; set; }` | `bool` |
| `string Caption { get; set; }` | `string` |
| `TsgcToggleSwitchCaptionPosition CaptionPosition { get; set; }` | [TsgcToggleSwitchCaptionPosition](../types/TsgcToggleSwitchCaptionPosition.md) |
| `bool Checked { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorsToggleSwitch Model { get; }` | [TsgcEditorsToggleSwitch](../types/TsgcEditorsToggleSwitch.md) |
| `string OffText { get; set; }` | `string` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcToggleSwitchChangingEvent OnChanging { get; set; }` | [TsgcToggleSwitchChangingEvent](../types/TsgcToggleSwitchChangingEvent.md) |
| `string OnText { get; set; }` | `string` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `int SwitchHeight { get; set; }` | `int` |
| `int SwitchWidth { get; set; }` | `int` |
| `uint TextColor { get; set; }` | `uint` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `uint ThumbColor { get; set; }` | `uint` |
| `uint TrackOffColor { get; set; }` | `uint` |
| `uint TrackOnColor { get; set; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

