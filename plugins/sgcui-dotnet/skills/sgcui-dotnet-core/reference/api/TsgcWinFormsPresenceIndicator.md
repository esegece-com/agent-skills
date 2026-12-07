# TsgcWinFormsPresenceIndicator

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms
delphi: TsgcVCLPresenceIndicator, TsgcFMXPresenceIndicator (unit sgcUICore_Presence_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

