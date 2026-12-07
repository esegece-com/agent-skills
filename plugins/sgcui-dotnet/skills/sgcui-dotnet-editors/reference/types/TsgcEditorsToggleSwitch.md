# TsgcEditorsToggleSwitch

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool Animated { get; set; }` | `bool` |
| `bool Animating { get; }` | `bool` |
| `string Caption { get; set; }` | `string` |
| `TsgcToggleSwitchCaptionPosition CaptionPosition { get; set; }` | [TsgcToggleSwitchCaptionPosition](TsgcToggleSwitchCaptionPosition.md) |
| `bool Checked { get; set; }` | `bool` |
| `bool Dragging { get; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HotPart { get; set; }` | `int` |
| `string OffText { get; set; }` | `string` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcToggleSwitchChangingEvent OnChanging { get; set; }` | [TsgcToggleSwitchChangingEvent](TsgcToggleSwitchChangingEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `string OnText { get; set; }` | `string` |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `int SwitchHeight { get; set; }` | `int` |
| `int SwitchWidth { get; set; }` | `int` |
| `uint TextColor { get; set; }` | `uint` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `uint ThumbColor { get; set; }` | `uint` |
| `double ThumbPosition { get; }` | `double` |
| `uint TrackOffColor { get; set; }` | `uint` |
| `uint TrackOnColor { get; set; }` | `uint` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AnimationStep(double aElapsedMs)` | `bool` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect CaptionRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void EndUpdate()` | `void` |
| `void FinishAnimation()` | `void` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsInvalid()` | `bool` |
| `bool IsOffTextStored()` | `bool` |
| `bool IsOnTextStored()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool SetCheckedByUser(bool aValue)` | `bool` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `TsgcUIRect ThumbRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Toggle()` | `bool` |
| `TsgcUIRect TrackRect()` | [TsgcUIRect](TsgcUIRect.md) |

