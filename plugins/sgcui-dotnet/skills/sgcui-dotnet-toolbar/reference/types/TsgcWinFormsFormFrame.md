# TsgcWinFormsFormFrame

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.WinForms

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](TsgcUIFrameCaptionAlignment.md) |
| `bool Enabled { get; set; }` | `bool` |
| `Form Form { get; set; }` | `Form` |
| `bool Hooked { get; }` | `bool` |
| `TsgcUIFormFrameModel Model { get; }` | [TsgcUIFormFrameModel](TsgcUIFormFrameModel.md) |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `ISite Site { get; set; }` | `ISite` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcWinFormsFormTitleBar TitleBar { get; }` | [TsgcWinFormsFormTitleBar](TsgcWinFormsFormTitleBar.md) |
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
| `TsgcUIFrameHit HitTestAt(Point aScreen)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `void ShowSystemMenu(Point aScreen)` | `void` |

