# TsgcWinFormsFormFrame

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms
host: WinForms

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](../types/TsgcUIFrameCaptionAlignment.md) |
| `bool Enabled { get; set; }` | `bool` |
| `Form Form { get; set; }` | `Form` |
| `bool Hooked { get; }` | `bool` |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](../types/TsgcUIFormFrameModel.md) |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `ISite Site { get; set; }` | `ISite` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcWinFormsFormTitleBar TitleBar { get; }` | `TsgcWinFormsFormTitleBar` |
| `int TitleBarHeight { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `HitTest` | `EventHandler<TsgcWinFormsFormFrameHitTestEventArgs>` |
| `PaintTitleBar` | `EventHandler<TsgcWinFormsFormFramePaintEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `bool ExecuteButton(TsgcUIFrameButton aButton)` | `bool` |
| `TsgcUIFrameHit HitTestAt(Point aScreen)` | [TsgcUIFrameHit](../types/TsgcUIFrameHit.md) |
| `void ShowSystemMenu(Point aScreen)` | `void` |

