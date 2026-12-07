# TsgcKeyboardModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AltGr { get; set; }` | `bool` |
| `bool CapsLock { get; set; }` | `bool` |
| `string DeadKey { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HighlightKey { get; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `int KeySize { get; set; }` | `int` |
| `string Layout { get; set; }` | `string` |
| `IList<string> Layouts { get; set; }` | `IList<string>` |
| `TsgcKeyboardActionEvent OnKeyAction { get; set; }` | [TsgcKeyboardActionEvent](TsgcKeyboardActionEvent.md) |
| `TsgcKeyboardTextEvent OnKeyText { get; set; }` | [TsgcKeyboardTextEvent](TsgcKeyboardTextEvent.md) |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcKeyboardPage Page { get; set; }` | [TsgcKeyboardPage](TsgcKeyboardPage.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedKey { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool Shift { get; set; }` | `bool` |
| `bool ShowHideKey { get; set; }` | `bool` |
| `bool ShowLayoutKey { get; set; }` | `bool` |
| `bool ShowNumericKey { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void EndUpdate()` | `void` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyActive(int aIndex)` | `bool` |
| `int KeyAtPos(double aX, double aY)` | `int` |
| `string KeyCaption(int aIndex)` | `string` |
| `int KeyCount()` | `int` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyEnabled(int aIndex)` | `bool` |
| `int KeyIndexOfKind(TsgcKeyboardKeyKind aKind, int aFrom)` | `int` |
| `int KeyIndexOfText(string aText)` | `int` |
| `TsgcKeyboardKeyKind KeyKind(int aIndex)` | [TsgcKeyboardKeyKind](TsgcKeyboardKeyKind.md) |
| `string KeyName(int aIndex)` | `string` |
| `string KeyOutput(int aIndex, TsgcKeyboardLevel aLevel)` | `string` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `TsgcUIRect KeyRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `int KeyRow(int aIndex)` | `int` |
| `string KeyText(int aIndex)` | `string` |
| `bool KeyUp(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `TsgcKeyboardLayout LayoutObject()` | [TsgcKeyboardLayout](TsgcKeyboardLayout.md) |
| `TsgcKeyboardLevel Level()` | [TsgcKeyboardLevel](TsgcKeyboardLevel.md) |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `bool PressKey(int aIndex)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void Reset()` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |

