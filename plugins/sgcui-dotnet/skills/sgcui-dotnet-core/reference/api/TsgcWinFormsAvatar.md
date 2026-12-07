# TsgcWinFormsAvatar

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms
delphi: TsgcVCLAvatar, TsgcFMXAvatar (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoSize { get; set; }` | `bool` |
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

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Size GetPreferredSize(Size proposedSize)` | `Size` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

