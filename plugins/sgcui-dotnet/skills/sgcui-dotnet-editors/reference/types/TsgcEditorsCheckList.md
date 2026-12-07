# TsgcEditorsCheckList

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowGrayed { get; set; }` | `bool` |
| `IList<int> CheckedIndices { get; }` | `IList<int>` |
| `IList<string> CheckedItems { get; }` | `IList<string>` |
| `int Count { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `string Filter { get; set; }` | `string` |
| `bool FilterFocused { get; }` | `bool` |
| `bool Focused { get; set; }` | `bool` |
| `int HotIndex { get; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `int ItemIndex { get; set; }` | `int` |
| `IList<string> Items { get; set; }` | `IList<string>` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFilterChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcCheckListItemCheckEvent OnItemCheck { get; set; }` | [TsgcCheckListItemCheckEvent](TsgcCheckListItemCheckEvent.md) |
| `TsgcUINotifyEvent OnItemIndexChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool ShowCheckAll { get; set; }` | `bool` |
| `bool ShowFilter { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopIndex { get; set; }` | `int` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void CheckAll()` | `void` |
| `TsgcUIRect CheckAllRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcCheckListState CheckAllState()` | [TsgcCheckListState](TsgcCheckListState.md) |
| `int CheckedCount()` | `int` |
| `void EndUpdate()` | `void` |
| `TsgcUIRect FilterRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool GetChecked(int aIndex)` | `bool` |
| `bool GetItemEnabled(int aIndex)` | `bool` |
| `TsgcCheckListState GetState(int aIndex)` | [TsgcCheckListState](TsgcCheckListState.md) |
| `bool HasScrollBar()` | `bool` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `int ItemAtPos(double aX, double aY)` | `int` |
| `int ItemOfView(int aViewIndex)` | `int` |
| `TsgcUIRect ItemRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `int LastVisible()` | `int` |
| `TsgcUIRect ListRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void MakeVisible(int aViewIndex)` | `void` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `TsgcCheckListState NextState(TsgcCheckListState aState)` | [TsgcCheckListState](TsgcCheckListState.md) |
| `int PageRows()` | `int` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `double RowHeight()` | `double` |
| `TsgcUIRect RowRect(int aViewIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcUIRect ScrollThumbRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void SetChecked(int aIndex, bool aValue)` | `void` |
| `void SetItemEnabled(int aIndex, bool aValue)` | `void` |
| `void SetState(int aIndex, TsgcCheckListState aValue)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `bool ToggleAll()` | `bool` |
| `bool ToggleItem(int aIndex)` | `bool` |
| `void UncheckAll()` | `void` |
| `int ViewCount()` | `int` |
| `int ViewIndexOf(int aItemIndex)` | `int` |

