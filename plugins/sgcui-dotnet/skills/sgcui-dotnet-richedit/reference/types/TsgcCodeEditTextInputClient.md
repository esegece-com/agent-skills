# TsgcCodeEditTextInputClient

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `Rect CursorRectangle { get; }` | `Rect` |
| `TsgcAvaloniaCodeEdit Owner { get; }` | `TsgcAvaloniaCodeEdit` |
| `TextSelection Selection { get; set; }` | `TextSelection` |
| `bool SupportsPreedit { get; }` | `bool` |
| `bool SupportsSurroundingText { get; }` | `bool` |
| `string SurroundingText { get; }` | `string` |
| `Visual TextViewVisual { get; }` | `Visual` |

## Methods

| Method | Returns |
| --- | --- |
| `void SetPreeditText(string preeditText)` | `void` |
| `void SetPreeditText(string preeditText, int? cursorPos)` | `void` |

