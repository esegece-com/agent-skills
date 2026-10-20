# TsgcRichEditController

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichPos Anchor { get; }` | [TsgcRichPos](TsgcRichPos.md) |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](TsgcRichEditCommands.md) |
| `bool Composing { get; }` | `bool` |
| `TsgcRichCompositionAttr[] CompositionAttrs { get; }` | [TsgcRichCompositionAttr[]](TsgcRichCompositionAttr.md) |
| `int CompositionCursor { get; }` | `int` |
| `TsgcRichPos CompositionPos { get; }` | [TsgcRichPos](TsgcRichPos.md) |
| `string CompositionText { get; }` | `string` |
| `TsgcRichCursorShape Cursor { get; }` | [TsgcRichCursorShape](TsgcRichCursorShape.md) |
| `double DPIScale { get; set; }` | `double` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `double DocumentWidth { get; set; }` | `double` |
| `bool Dragging { get; }` | `bool` |
| `TsgcRichPos Focus { get; }` | [TsgcRichPos](TsgcRichPos.md) |
| `int HoverLink { get; }` | `int` |
| `TsgcRichDocumentLayout Layout { get; }` | [TsgcRichDocumentLayout](TsgcRichDocumentLayout.md) |
| `bool LogicalCaret { get; set; }` | `bool` |
| `TsgcRichAutoScrollEvent OnAutoScroll { get; set; }` | [TsgcRichAutoScrollEvent](TsgcRichAutoScrollEvent.md) |
| `TsgcUINotifyEvent OnCaretChanged { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcRichCursorEvent OnCursorChange { get; set; }` | [TsgcRichCursorEvent](TsgcRichCursorEvent.md) |
| `TsgcRichInvalidateEvent OnInvalidate { get; set; }` | [TsgcRichInvalidateEvent](TsgcRichInvalidateEvent.md) |
| `TsgcRichLinkEvent OnLinkClick { get; set; }` | [TsgcRichLinkEvent](TsgcRichLinkEvent.md) |
| `TsgcRichLinkEvent OnLinkHover { get; set; }` | [TsgcRichLinkEvent](TsgcRichLinkEvent.md) |
| `TsgcRichScrollEvent OnScrollTo { get; set; }` | [TsgcRichScrollEvent](TsgcRichScrollEvent.md) |
| `TsgcUINotifyEvent OnSelectionChanged { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcRichEditOps Ops { get; }` | [TsgcRichEditOps](TsgcRichEditOps.md) |
| `bool Overwrite { get; set; }` | `bool` |
| `double Padding { get; set; }` | `double` |
| `bool ReadOnly { get; set; }` | `bool` |
| `double Scale { get; }` | `double` |
| `double ScrollX { get; }` | `double` |
| `double ScrollY { get; }` | `double` |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](TsgcRichSelection.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AutoScrollStep()` | `bool` |
| `void BeginComposition()` | `void` |
| `void CancelComposition()` | `void` |
| `TsgcRichRect CaretDocRect()` | [TsgcRichRect](TsgcRichRect.md) |
| `TsgcRichRect CaretRect()` | [TsgcRichRect](TsgcRichRect.md) |
| `void CommitComposition(string aText)` | `void` |
| `TsgcRichParagraphLayout CompositionLayout(out double aX, out double aY)` | [TsgcRichParagraphLayout](TsgcRichParagraphLayout.md) |
| `void CompositionRange(out int aStart, out int aEnd)` | `void` |
| `TsgcRichRect DeviceRectToDoc(TsgcRichRect aRect)` | [TsgcRichRect](TsgcRichRect.md) |
| `void DeviceToDoc(double aX, double aY, out double aDocX, out double aDocY)` | `void` |
| `void Dispose()` | `void` |
| `TsgcRichRect DocRectToDevice(TsgcRichRect aRect)` | [TsgcRichRect](TsgcRichRect.md) |
| `void DocToDevice(double aDocX, double aDocY, out double aX, out double aY)` | `void` |
| `void DocumentChanged()` | `void` |
| `bool IdleLayout(int aMilliseconds)` | `bool` |
| `bool KeyDown(int aKey, TsgcRichShiftState aShift)` | `bool` |
| `bool KeyPress(char aChar)` | `bool` |
| `int LinkAt(double aX, double aY)` | `int` |
| `string LinkURL(int aLinkId)` | `string` |
| `void LongPress(double aX, double aY)` | `void` |
| `void MouseDown(TsgcRichMouseButton aButton, TsgcRichShiftState aShift, double aX, double aY, int aClickCount)` | `void` |
| `void MouseMove(TsgcRichShiftState aShift, double aX, double aY)` | `void` |
| `void MouseUp(TsgcRichMouseButton aButton, TsgcRichShiftState aShift, double aX, double aY)` | `void` |
| `void MoveCaret(TsgcRichCaretMove aMove, bool aExtend)` | `void` |
| `void MoveSelectionHandle(TsgcRichSelectionHandle aHandle, double aX, double aY)` | `void` |
| `TsgcRichPos PosAtPoint(double aX, double aY)` | [TsgcRichPos](TsgcRichPos.md) |
| `void ScrollCaretIntoView()` | `void` |
| `double ScrollMaxX()` | `double` |
| `double ScrollMaxY()` | `double` |
| `void ScrollTo(double aX, double aY)` | `void` |
| `void SelectAll()` | `void` |
| `void SelectParagraphAt(TsgcRichPos aPos)` | `void` |
| `void SelectWordAt(TsgcRichPos aPos)` | `void` |
| `TsgcRichRect SelectionHandleRect(TsgcRichSelectionHandle aHandle)` | [TsgcRichRect](TsgcRichRect.md) |
| `void SetCaret(TsgcRichPos aPos)` | `void` |
| `void SetSelection(TsgcRichPos aAnchor, TsgcRichPos aFocus)` | `void` |
| `void SetViewport(double aWidth, double aHeight)` | `void` |
| `void Tap(double aX, double aY)` | `void` |
| `void TypeText(string aText)` | `void` |
| `void UpdateComposition(string aText, TsgcRichCompositionAttr[] aAttrs, int aCursor)` | `void` |

