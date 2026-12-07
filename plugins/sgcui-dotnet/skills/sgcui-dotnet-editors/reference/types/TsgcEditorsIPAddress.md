# TsgcEditorsIPAddress

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string Address { get; set; }` | `string` |
| `int CaretPosition { get; }` | `int` |
| `int CurrentField { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool FieldSelected { get; }` | `bool` |
| `bool Focused { get; set; }` | `bool` |
| `int HotPart { get; set; }` | `int` |
| `bool IsValid { get; }` | `bool` |
| `TsgcIPAddressMode Mode { get; set; }` | [TsgcIPAddressMode](TsgcIPAddressMode.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool ShowsError { get; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcUIRect FieldRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `int GetOctet(int aIndex)` | `int` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `bool PasteText(string aText)` | `bool` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetOctet(int aIndex, int aValue)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |

