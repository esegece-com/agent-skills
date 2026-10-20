# TsgcCheckGroupModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string Caption { get; set; }` | `string` |
| `int Columns { get; set; }` | `int` |
| `int Count { get; }` | `int` |
| `char Delimiter { get; set; }` | `char` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int FocusedIndex { get; set; }` | `int` |
| `int FocusedLink { get; set; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `TsgcCheckGroupItems Items { get; set; }` | [TsgcCheckGroupItems](TsgcCheckGroupItems.md) |
| `TsgcCheckGroupItemImageEvent OnGetItemImage { get; set; }` | [TsgcCheckGroupItemImageEvent](TsgcCheckGroupItemImageEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedIndex { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool ShowCheckAll { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Value { get; set; }` | `string` |
| `TsgcCheckGroupValueFormat ValueFormat { get; set; }` | [TsgcCheckGroupValueFormat](TsgcCheckGroupValueFormat.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `int ActiveIndex()` | `int` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect BoxRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void CheckAll(bool aChecked)` | `void` |
| `int CheckedCount()` | `int` |
| `double ColumnWidth()` | `double` |
| `void EndUpdate()` | `void` |
| `TsgcUIRect FocusRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool GetChecked(int aIndex)` | `bool` |
| `double HeaderHeight()` | `double` |
| `int HitTest(double aX, double aY)` | `int` |
| `TsgcUIRect ImageRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `int ItemAt(double aX, double aY)` | `int` |
| `TsgcUIRect ItemRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `TsgcUIRect LinkRect(int aLink)` | [TsgcUIRect](TsgcUIRect.md) |
| `string LinkText(int aLink)` | `string` |
| `bool LinksActive()` | `bool` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `double PreferredHeight()` | `double` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `double RowHeight()` | `double` |
| `int RowsPerColumn()` | `int` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetChecked(int aIndex, bool aValue)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `bool SmartPasteApply(string aValue)` | `bool` |
| `string SmartPasteText()` | `string` |
| `TsgcUIRect SwatchRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void Toggle(int aIndex)` | `void` |

