# TsgcAvaloniaAvatarGroup

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLAvatarGroup, TsgcFMXAvatarGroup (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaAvatarGroup x:Name="AvaloniaAvatarGroup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AvatarSizeProperty` | `int` | `TsgcAvaloniaAvatarGroup` |
| `MaxVisibleProperty` | `int` | `TsgcAvaloniaAvatarGroup` |
| `OverlapProperty` | `int` | `TsgcAvaloniaAvatarGroup` |
| `ShapeProperty` | `TsgcUIAvatarShape` | `TsgcAvaloniaAvatarGroup` |
| `ShowOfflineProperty` | `bool` | `TsgcAvaloniaAvatarGroup` |
| `ShowStatusProperty` | `bool` | `TsgcAvaloniaAvatarGroup` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPresenceControl` |

## Properties

| Property | Type |
| --- | --- |
| `int AvatarSize { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxVisible { get; set; }` | `int` |
| `TsgcUIPresenceModel Model { get; set; }` | `TsgcUIPresenceModel` |
| `TsgcUINotifyEvent OnMoreClick { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUIPresenceUserEvent OnUserClick { get; set; }` | [TsgcUIPresenceUserEvent](../types/TsgcUIPresenceUserEvent.md) |
| `int Overlap { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIAvatarShape Shape { get; set; }` | [TsgcUIAvatarShape](../types/TsgcUIAvatarShape.md) |
| `bool ShowHint { get; set; }` | `bool` |
| `bool ShowOffline { get; set; }` | `bool` |
| `bool ShowStatus { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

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

