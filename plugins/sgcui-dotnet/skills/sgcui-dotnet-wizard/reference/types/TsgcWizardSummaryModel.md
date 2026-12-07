# TsgcWizardSummaryModel

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Properties

| Property | Type |
| --- | --- |
| `uint Accent { get; set; }` | `uint` |
| `double ContentHeight { get; }` | `double` |
| `int Count { get; }` | `int` |
| `string EditText { get; set; }` | `string` |
| `string EmptyText { get; set; }` | `string` |
| `int FocusIndex { get; set; }` | `int` |
| `bool Focused { get; set; }` | `bool` |
| `int HotIndex { get; set; }` | `int` |
| `TsgcWizardSummarySection this[int aIndex] { get; }` | [TsgcWizardSummarySection](TsgcWizardSummarySection.md) |
| `int LayoutWidth { get; }` | `int` |
| `double Scale { get; }` | `double` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUIRect TitleRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWizardSummarySection Add(int aPageIndex, string aTitle)` | [TsgcWizardSummarySection](TsgcWizardSummarySection.md) |
| `void Clear()` | `void` |
| `void EnsureVisible(int aIndex)` | `void` |
| `int HitTestEdit(double aX, double aY)` | `int` |
| `int IndexOfPage(int aPageIndex)` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `double MaxScrollY()` | `double` |

