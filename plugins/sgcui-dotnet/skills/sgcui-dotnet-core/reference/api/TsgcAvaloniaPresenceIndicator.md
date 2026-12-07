# TsgcAvaloniaPresenceIndicator

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLPresenceIndicator, TsgcFMXPresenceIndicator (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPresenceIndicator x:Name="AvaloniaPresenceIndicator1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AvatarSizeProperty` | `int` | `TsgcAvaloniaPresenceIndicator` |
| `ShowTextProperty` | `bool` | `TsgcAvaloniaPresenceIndicator` |
| `StatusProperty` | `TsgcUIPresenceStatus` | `TsgcAvaloniaPresenceIndicator` |
| `StatusTextProperty` | `string` | `TsgcAvaloniaPresenceIndicator` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPresenceControl` |
| `UserIdProperty` | `string` | `TsgcAvaloniaPresenceIndicator` |

## Properties

| Property | Type |
| --- | --- |
| `int AvatarSize { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcUIPresenceModel Model { get; set; }` | `TsgcUIPresenceModel` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowHint { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `TsgcUIPresenceStatus Status { get; set; }` | [TsgcUIPresenceStatus](../types/TsgcUIPresenceStatus.md) |
| `string StatusText { get; set; }` | `string` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string UserId { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Click` | `EventHandler<RoutedEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

