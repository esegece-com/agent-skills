# TsgcWinFormsAvatarGroup

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms
delphi: TsgcVCLAvatarGroup, TsgcFMXAvatarGroup (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

