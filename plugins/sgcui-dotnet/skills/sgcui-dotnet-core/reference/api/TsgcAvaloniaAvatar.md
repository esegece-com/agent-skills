# TsgcAvaloniaAvatar

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLAvatar, TsgcFMXAvatar (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaAvatar x:Name="AvaloniaAvatar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AvatarSizeProperty` | `int` | `TsgcAvaloniaAvatar` |
| `ColorProperty` | `uint` | `TsgcAvaloniaAvatar` |
| `InitialsProperty` | `string` | `TsgcAvaloniaAvatar` |
| `ShapeProperty` | `TsgcUIAvatarShape` | `TsgcAvaloniaAvatar` |
| `ShowStatusProperty` | `bool` | `TsgcAvaloniaAvatar` |
| `StatusProperty` | `TsgcUIPresenceStatus` | `TsgcAvaloniaAvatar` |
| `StatusTextProperty` | `string` | `TsgcAvaloniaAvatar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPresenceControl` |
| `UserIdProperty` | `string` | `TsgcAvaloniaAvatar` |

## Properties

| Property | Type |
| --- | --- |
| `int AvatarSize { get; set; }` | `int` |
| `uint Color { get; set; }` | `uint` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcUIARGBBuffer Image { get; set; }` | [TsgcUIARGBBuffer](../types/TsgcUIARGBBuffer.md) |
| `string Initials { get; set; }` | `string` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcUIPresenceModel Model { get; set; }` | `TsgcUIPresenceModel` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIAvatarShape Shape { get; set; }` | [TsgcUIAvatarShape](../types/TsgcUIAvatarShape.md) |
| `bool ShowHint { get; set; }` | `bool` |
| `bool ShowStatus { get; set; }` | `bool` |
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

