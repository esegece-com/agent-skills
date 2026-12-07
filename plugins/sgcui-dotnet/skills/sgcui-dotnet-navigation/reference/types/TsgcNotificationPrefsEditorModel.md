# TsgcNotificationPrefsEditorModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int FocusColumn { get; }` | `int` |
| `int FocusRow { get; }` | `int` |
| `int HotColumn { get; }` | `int` |
| `int HotRow { get; }` | `int` |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcNotificationToggleEvent OnToggle { get; set; }` | [TsgcNotificationToggleEvent](TsgcNotificationToggleEvent.md) |
| `object Owner { get; }` | `object` |
| `TsgcNotificationPreferences Preferences { get; set; }` | `TsgcNotificationPreferences` |
| `int RowHeight { get; set; }` | `int` |
| `bool ShowFocus { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect CellRect(int aRow, int aColumn)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect CheckRect(int aRow, int aColumn)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Click(double aX, double aY)` | `bool` |
| `TsgcNotificationChannel ColumnChannel(int aColumn)` | [TsgcNotificationChannel](TsgcNotificationChannel.md) |
| `int ColumnCount()` | `int` |
| `int ColumnOf(TsgcNotificationChannel aChannel)` | `int` |
| `void Dispose()` | `void` |
| `TsgcUIRect HeaderRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcNotificationPrefsHit HitTest(double aX, double aY)` | [TsgcNotificationPrefsHit](TsgcNotificationPrefsHit.md) |
| `bool IsChecked(int aRow, int aColumn)` | `bool` |
| `bool KeyDown(TsgcNotificationPrefsKey aKey, bool aRightToLeft)` | `bool` |
| `void Layout(int aWidth, int aHeight, double aScale)` | `void` |
| `void PointerLeave()` | `void` |
| `bool PointerMove(double aX, double aY)` | `bool` |
| `string RowCaption(int aRow)` | `string` |
| `TsgcNotificationCategory RowCategory(int aRow)` | [TsgcNotificationCategory](TsgcNotificationCategory.md) |
| `int RowCount()` | `int` |
| `void SetFocusCell(int aRow, int aColumn)` | `void` |
| `void SetHotCell(int aRow, int aColumn)` | `void` |
| `bool Toggle(int aRow, int aColumn)` | `bool` |

