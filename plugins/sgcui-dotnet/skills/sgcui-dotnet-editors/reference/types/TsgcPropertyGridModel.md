# TsgcPropertyGridModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcPropertyGridBooleanStyle BooleanStyle { get; set; }` | [TsgcPropertyGridBooleanStyle](TsgcPropertyGridBooleanStyle.md) |
| `int DescriptionHeight { get; set; }` | `int` |
| `TsgcPropertyGridRow EditRow { get; }` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) |
| `bool Editing { get; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HotPart { get; set; }` | `int` |
| `TsgcPropertyGridInspector Inspector { get; }` | [TsgcPropertyGridInspector](TsgcPropertyGridInspector.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `int RowHeight { get; set; }` | `int` |
| `TsgcPropertyGridRow SelectedRow { get; set; }` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) |
| `bool ShowDescription { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `bool ShowToolbar { get; set; }` | `bool` |
| `int SplitterPosition { get; set; }` | `int` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopIndex { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `ButtonRequest` | `EventHandler<TsgcPropertyGridRowEventArgs>` |
| `CancelEdit` | `EventHandler` |
| `EditRequest` | `EventHandler<TsgcPropertyGridEditRequestEventArgs>` |
| `SelectionChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `double ActualRowHeight()` | `double` |
| `void Assign(object Source)` | `void` |
| `void BeginEdit(TsgcPropertyGridRow aRow)` | `void` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect ButtonRect(TsgcPropertyGridRow aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect DescriptionRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void EndEdit()` | `void` |
| `void EndUpdate()` | `void` |
| `bool HasEditor(TsgcPropertyGridRow aRow)` | `bool` |
| `bool HasScrollBar()` | `bool` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `TsgcUIRect ListRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `int PageRows()` | `int` |
| `int PartAt(double aX, double aY, out TsgcPropertyGridRow aRow)` | `int` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `bool RowReadOnly(TsgcPropertyGridRow aRow)` | `bool` |
| `TsgcUIRect RowRect(TsgcPropertyGridRow aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void ScrollIntoView(TsgcPropertyGridRow aRow)` | `void` |
| `TsgcUIRect ScrollThumbRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect SearchRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void SetBounds(double aWidth, double aHeight)` | `void` |
| `bool ToggleRow(TsgcPropertyGridRow aRow)` | `bool` |
| `TsgcUIRect ValueRect(TsgcPropertyGridRow aRow)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect ViewButtonRect(TsgcPropertyGridView aView)` | [TsgcUIRect](TsgcUIRect.md) |

