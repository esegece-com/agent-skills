# TsgcCodeFindBarView

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeFindController Find { get; }` | [TsgcCodeFindController](TsgcCodeFindController.md) |
| `TsgcCodeFindBarPart FocusPart { get; set; }` | [TsgcCodeFindBarPart](TsgcCodeFindBarPart.md) |
| `string GoToText { get; set; }` | `string` |
| `TsgcCodeFindBarPart Hover { get; set; }` | [TsgcCodeFindBarPart](TsgcCodeFindBarPart.md) |
| `TsgcUINotifyEvent OnInvalidate { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool PaintEdits { get; set; }` | `bool` |
| `TsgcCodeFindBarPart Pressed { get; set; }` | [TsgcCodeFindBarPart](TsgcCodeFindBarPart.md) |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect BarRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void Click(TsgcCodeFindBarPart aPart)` | `void` |
| `TsgcCodeFindBarPart HitTest(double aX, double aY)` | [TsgcCodeFindBarPart](TsgcCodeFindBarPart.md) |
| `bool KeyDown(int aKey, TsgcCodeShiftState aShift)` | `bool` |
| `void Layout(double aEditorWidth)` | `void` |
| `void Paint(TsgcUICanvas aCanvas)` | `void` |
| `bool PartChecked(TsgcCodeFindBarPart aPart)` | `bool` |
| `bool PartEnabled(TsgcCodeFindBarPart aPart)` | `bool` |
| `string PartName(TsgcCodeFindBarPart aPart)` | `string` |
| `TsgcUIRect PartRect(TsgcCodeFindBarPart aPart)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool PartVisible(TsgcCodeFindBarPart aPart)` | `bool` |

