# TsgcEditorsDualList

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string AvailableCaption { get; set; }` | `string` |
| `string AvailableFilter { get; set; }` | `string` |
| `IList<string> AvailableItems { get; set; }` | `IList<string>` |
| `bool Dragging { get; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcDualListSide FocusedList { get; set; }` | [TsgcDualListSide](TsgcDualListSide.md) |
| `int HotPart { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `string SelectedCaption { get; set; }` | `string` |
| `string SelectedFilter { get; set; }` | `string` |
| `IList<string> SelectedItems { get; set; }` | `IList<string>` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowFilter { get; set; }` | `bool` |
| `bool ShowReorderButtons { get; set; }` | `bool` |
| `bool SortAvailable { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `Moving` | `EventHandler<TsgcDualListMovingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `bool ButtonEnabled(int aPart)` | `bool` |
| `TsgcUIRect ButtonRect(int aPart)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect CaptionRect(TsgcDualListSide aSide)` | [TsgcUIRect](TsgcUIRect.md) |
| `void ClearSelection(TsgcDualListSide aSide)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcUIRect FilterRect(TsgcDualListSide aSide)` | [TsgcUIRect](TsgcUIRect.md) |
| `int FocusedIndex(TsgcDualListSide aSide)` | `int` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsAvailableCaptionStored()` | `bool` |
| `bool IsInvalid()` | `bool` |
| `bool IsItemSelected(TsgcDualListSide aSide, int aIndex)` | `bool` |
| `bool IsSelectedCaptionStored()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `TsgcUIRect ListRect(TsgcDualListSide aSide)` | [TsgcUIRect](TsgcUIRect.md) |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDoubleClick(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `bool MoveAllToAvailable()` | `bool` |
| `bool MoveAllToSelected()` | `bool` |
| `bool MoveDown()` | `bool` |
| `bool MoveToAvailable()` | `bool` |
| `bool MoveToSelected()` | `bool` |
| `bool MoveUp()` | `bool` |
| `int PageRows(TsgcDualListSide aSide)` | `int` |
| `bool PressButton(int aPart)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `int RowAt(TsgcDualListSide aSide, double aX, double aY)` | `int` |
| `double RowHeight()` | `double` |
| `TsgcUIRect RowRect(TsgcDualListSide aSide, int aViewIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SelectAll(TsgcDualListSide aSide)` | `void` |
| `int SelectedCount(TsgcDualListSide aSide)` | `int` |
| `void SetFocusedIndex(TsgcDualListSide aSide, int aIndex)` | `void` |
| `void SetItemSelected(TsgcDualListSide aSide, int aIndex, bool aSelected)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `int TopIndex(TsgcDualListSide aSide)` | `int` |
| `int ViewCount(TsgcDualListSide aSide)` | `int` |
| `int ViewIndexOf(TsgcDualListSide aSide, int aIndex)` | `int` |
| `int ViewItem(TsgcDualListSide aSide, int aViewIndex)` | `int` |

