# TsgcAvaloniaPivotGroupPopup

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotGroupPopup x:Name="AvaloniaPivotGroupPopup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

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
| `void PopupCaption(Control aTarget, Rect aAnchor, string aCaption, bool aRightToLeft)` | `void` |
| `void PopupRange(Control aTarget, Rect aAnchor, double aInterval, double aStart, double aEnd, bool aAutoStart, bool aAutoEnd, bool aHasRange, double aMin, double aMax, bool aRightToLeft)` | `void` |

