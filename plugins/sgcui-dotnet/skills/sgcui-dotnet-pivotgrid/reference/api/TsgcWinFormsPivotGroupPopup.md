# TsgcWinFormsPivotGroupPopup

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.WinForms
host: WinForms

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoEnd { get; }` | `bool` |
| `CheckBox AutoEndBox { get; }` | `CheckBox` |
| `bool AutoStart { get; }` | `bool` |
| `CheckBox AutoStartBox { get; }` | `CheckBox` |
| `Button CancelButton { get; }` | `Button` |
| `TextBox CaptionEdit { get; }` | `TextBox` |
| `TextBox EndEdit { get; }` | `TextBox` |
| `double EndValue { get; }` | `double` |
| `string GroupCaption { get; }` | `string` |
| `double Interval { get; }` | `double` |
| `TextBox IntervalEdit { get; }` | `TextBox` |
| `bool IsValid { get; }` | `bool` |
| `Button OKButton { get; }` | `Button` |
| `TsgcUINotifyEvent OnApply { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `bool RangeMode { get; }` | `bool` |
| `TextBox StartEdit { get; }` | `TextBox` |
| `double StartValue { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Apply()` | `void` |
| `void Cancel()` | `void` |
| `void PopupCaption(Rectangle aAnchor, double aScale, string aCaption, bool aRightToLeft)` | `void` |
| `void PopupRange(Rectangle aAnchor, double aScale, double aInterval, double aStart, double aEnd, bool aAutoStart, bool aAutoEnd, bool aHasRange, double aMin, double aMax, bool aRightToLeft)` | `void` |

