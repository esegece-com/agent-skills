# TsgcUIFormFrameModel

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcUIFrameBorderIcons BorderIcons { get; set; }` | [TsgcUIFrameBorderIcons](TsgcUIFrameBorderIcons.md) |
| `string Caption { get; set; }` | `string` |
| `TsgcUIFrameCaptionAlignment CaptionAlignment { get; set; }` | [TsgcUIFrameCaptionAlignment](TsgcUIFrameCaptionAlignment.md) |
| `TsgcUIRect CaptionRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string CaptionText { get; }` | `string` |
| `IsgcUIFormFrameClient Client { get; set; }` | [IsgcUIFormFrameClient](IsgcUIFormFrameClient.md) |
| `TsgcUIRect ContentRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `double ContentWidth { get; set; }` | `double` |
| `bool HasContent { get; set; }` | `bool` |
| `double Height { get; }` | `double` |
| `TsgcUIFrameHit HotHit { get; set; }` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `TsgcUIARGBBuffer Icon { get; set; }` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |
| `TsgcUIRect IconRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Maximized { get; set; }` | `bool` |
| `TsgcUIFrameHitTestEvent OnHitTest { get; set; }` | [TsgcUIFrameHitTestEvent](TsgcUIFrameHitTestEvent.md) |
| `TsgcUIFrameHit PressedHit { get; set; }` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `bool Resizable { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `bool ShowCaption { get; set; }` | `bool` |
| `bool ShowIcon { get; set; }` | `bool` |
| `int TitleBarHeight { get; set; }` | `int` |
| `TsgcUIRect TitleBarRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `double Width { get; set; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `uint BackgroundColor(TsgcUIThemeDef aDef)` | `uint` |
| `bool ButtonEnabled(TsgcUIFrameButton aButton)` | `bool` |
| `string ButtonName(TsgcUIFrameButton aButton)` | `string` |
| `TsgcUIRect ButtonRect(TsgcUIFrameButton aButton)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIFrameButtonState ButtonState(TsgcUIFrameButton aButton)` | [TsgcUIFrameButtonState](TsgcUIFrameButtonState.md) |
| `bool ButtonVisible(TsgcUIFrameButton aButton)` | `bool` |
| `TsgcUIFrameCommand CommandOf(TsgcUIFrameButton aButton)` | [TsgcUIFrameCommand](TsgcUIFrameCommand.md) |
| `TsgcUIFrameHit HitTest(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `TsgcUIFrameHit HitTest(double aX, double aY, bool aMaximized)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `void Layout(TsgcUICanvas aCanvas)` | `void` |
| `bool MouseDown(double aX, double aY)` | `bool` |
| `void MouseLeave()` | `void` |
| `TsgcUIFrameHit MouseMove(double aX, double aY)` | [TsgcUIFrameHit](TsgcUIFrameHit.md) |
| `TsgcUIFrameCommand MouseUp(double aX, double aY)` | [TsgcUIFrameCommand](TsgcUIFrameCommand.md) |
| `void Paint(TsgcUICanvas aCanvas, TsgcUITheme aTheme)` | `void` |
| `void Paint(TsgcUICanvas aCanvas, TsgcUIThemeDef aDef)` | `void` |
| `uint TextColor(TsgcUIThemeDef aDef)` | `uint` |

