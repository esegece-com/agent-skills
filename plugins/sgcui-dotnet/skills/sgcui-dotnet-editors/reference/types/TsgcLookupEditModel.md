# TsgcLookupEditModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcEditorAllButtons AllButtons { get; }` | [TsgcEditorAllButtons](TsgcEditorAllButtons.md) |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](TsgcEditorButtons.md) |
| `bool CaseSensitive { get; set; }` | `bool` |
| `TsgcLookupCells Cells { get; }` | [TsgcLookupCells](TsgcLookupCells.md) |
| `char ColumnDelimiter { get; set; }` | `char` |
| `TsgcLookupColumns Columns { get; set; }` | [TsgcLookupColumns](TsgcLookupColumns.md) |
| `int DisplayColumn { get; set; }` | `int` |
| `TsgcEditorButton DropDownButton { get; }` | [TsgcEditorButton](TsgcEditorButton.md) |
| `int DropDownRows { get; set; }` | `int` |
| `int DropDownWidth { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HotButton { get; set; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `TsgcEditorStrings Items { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `int KeyColumn { get; set; }` | `int` |
| `string KeyValue { get; set; }` | `string` |
| `TsgcLookupListModel List { get; }` | [TsgcLookupListModel](TsgcLookupListModel.md) |
| `TsgcEditorMatchMode MatchMode { get; set; }` | [TsgcEditorMatchMode](TsgcEditorMatchMode.md) |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](TsgcEditorButtonClickEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](TsgcEditorDrawButtonEvent.md) |
| `TsgcEditorLookupGetItemsEvent OnGetItems { get; set; }` | [TsgcEditorLookupGetItemsEvent](TsgcEditorLookupGetItemsEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorLookupNotInListEvent OnNotInList { get; set; }` | [TsgcEditorLookupNotInListEvent](TsgcEditorLookupNotInListEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedButton { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool ShowHeader { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `string Text { get; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `bool ApplyFilter(string aText)` | `bool` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `int ButtonAt(double aX, double aY)` | `int` |
| `int ButtonCount()` | `int` |
| `TsgcUIRect ButtonRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ClickButton(TsgcEditorButton aButton)` | `bool` |
| `bool Commit(string aText)` | `bool` |
| `void EndUpdate()` | `void` |
| `int FindDisplay(string aText)` | `int` |
| `int FindKey(string aKey)` | `int` |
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
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `int RowCount()` | `int` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |

