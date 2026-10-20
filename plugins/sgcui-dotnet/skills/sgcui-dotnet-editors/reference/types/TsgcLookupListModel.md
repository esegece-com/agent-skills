# TsgcLookupListModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool CaseSensitive { get; set; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `string Filter { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HighlightIndex { get; set; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `TsgcEditorStrings Items { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `TsgcEditorMatchMode MatchMode { get; set; }` | [TsgcEditorMatchMode](TsgcEditorMatchMode.md) |
| `int MaxItems { get; set; }` | `int` |
| `int MaxVisibleRows { get; set; }` | `int` |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorListSelectEvent OnSelect { get; set; }` | [TsgcEditorListSelectEvent](TsgcEditorListSelectEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `double RowHeight { get; set; }` | `double` |
| `bool ShowHeader { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopIndex { get; set; }` | `int` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `double ActualRowHeight()` | `double` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `string Cell(int aRow, int aColumn)` | `string` |
| `int ColumnCount()` | `int` |
| `double ColumnWidth(int aColumn)` | `double` |
| `void EndUpdate()` | `void` |
| `bool HasScrollBar()` | `bool` |
| `double HeaderHeight()` | `double` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `int ItemAtPos(double aX, double aY)` | `int` |
| `int ItemOfView(int aViewIndex)` | `int` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `void MakeVisible(int aViewIndex)` | `void` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `bool MoveHighlight(int aDelta)` | `bool` |
| `int PageRows()` | `int` |
| `double PreferredHeight()` | `double` |
| `double PreferredWidth()` | `double` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `int RowCount()` | `int` |
| `TsgcUIRect RowRect(int aViewIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcUIRect ScrollThumbRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool SelectHighlighted()` | `bool` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `int ViewCount()` | `int` |
| `int ViewIndexOf(int aItemIndex)` | `int` |
| `string ViewText(int aViewIndex)` | `string` |
| `int VisibleRows()` | `int` |

