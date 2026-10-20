# TsgcTokenModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowDuplicates { get; set; }` | `bool` |
| `TsgcEditorStrings AutoCompleteItems { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `TsgcEditorListModel AutoCompleteList { get; }` | [TsgcEditorListModel](TsgcEditorListModel.md) |
| `TsgcEditorMatchMode AutoCompleteMatch { get; set; }` | [TsgcEditorMatchMode](TsgcEditorMatchMode.md) |
| `int AutoCompleteMaxItems { get; set; }` | `int` |
| `int AutoCompleteMinChars { get; set; }` | `int` |
| `bool CaseSensitive { get; set; }` | `bool` |
| `string Delimiters { get; set; }` | `string` |
| `bool DroppedDown { get; set; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int FocusedChip { get; set; }` | `int` |
| `int HotChip { get; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `string InputText { get; set; }` | `string` |
| `TsgcEditorInvalidTokens InvalidTokens { get; set; }` | [TsgcEditorInvalidTokens](TsgcEditorInvalidTokens.md) |
| `int MaxTokens { get; set; }` | `int` |
| `TsgcTokenAutoCompleteEvent OnAutoComplete { get; set; }` | [TsgcTokenAutoCompleteEvent](TsgcTokenAutoCompleteEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcTokenEvent OnTokenAdded { get; set; }` | [TsgcTokenEvent](TsgcTokenEvent.md) |
| `TsgcTokenEvent OnTokenRemoved { get; set; }` | [TsgcTokenEvent](TsgcTokenEvent.md) |
| `TsgcTokenValidateEvent OnValidateToken { get; set; }` | [TsgcTokenValidateEvent](TsgcTokenValidateEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedChip { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `double ScrollY { get; set; }` | `double` |
| `bool ShowText { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcEditorStrings Tokens { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddToken(string aText)` | `bool` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `double ChipHeight()` | `double` |
| `TsgcUIRect ChipRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void Clear()` | `void` |
| `bool CommitInput()` | `bool` |
| `double ContentHeight()` | `double` |
| `void EndUpdate()` | `void` |
| `bool HasScrollBar()` | `bool` |
| `int HitTest(double aX, double aY, out int aChip)` | `int` |
| `int IndexOfToken(string aText)` | `int` |
| `TsgcUIRect InputRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool IsInvalid()` | `bool` |
| `bool IsTokenInvalid(int aIndex)` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `double MaxScrollY()` | `double` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `TsgcUIRect RemoveRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool RemoveToken(int aIndex)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcUIRect ScrollThumbRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |

