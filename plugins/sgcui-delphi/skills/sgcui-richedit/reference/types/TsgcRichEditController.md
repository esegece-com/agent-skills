# TsgcRichEditController

kind: class
unit: sgcRichEdit_Editor

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Ops: TsgcRichEditOps (read-only)` | [TsgcRichEditOps](./TsgcRichEditOps.md) |
| `Layout: TsgcRichDocumentLayout (read-only)` | [TsgcRichDocumentLayout](./TsgcRichDocumentLayout.md) |
| `Commands: TsgcRichEditCommands (read-only)` | [TsgcRichEditCommands](./TsgcRichEditCommands.md) |
| `Anchor: TsgcRichPos (read-only)` | [TsgcRichPos](./TsgcRichPos.md) |
| `Focus: TsgcRichPos (read-only)` | [TsgcRichPos](./TsgcRichPos.md) |
| `Selection: TsgcRichSelection (read-only)` | [TsgcRichSelection](./TsgcRichSelection.md) |
| `Zoom: Double` | `Double` |
| `DPIScale: Double` | `Double` |
| `Scale: Double (read-only)` | `Double` |
| `Padding: Double` | `Double` |
| `DocumentWidth: Double` | `Double` |
| `ScrollX: Double (read-only)` | `Double` |
| `ScrollY: Double (read-only)` | `Double` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `ReadOnly: Boolean` | `Boolean` |
| `Overwrite: Boolean` | `Boolean` |
| `LogicalCaret: Boolean` | `Boolean` |
| `Composing: Boolean (read-only)` | `Boolean` |
| `CompositionPos: TsgcRichPos (read-only)` | [TsgcRichPos](./TsgcRichPos.md) |
| `CompositionText: TsgcRichString (read-only)` | `TsgcRichString` |
| `CompositionAttrs: TsgcRichCompositionAttrs (read-only)` | `TsgcRichCompositionAttrs` |
| `CompositionCursor: Integer (read-only)` | `Integer` |
| `Cursor: TsgcRichCursorShape (read-only)` | [TsgcRichCursorShape](./TsgcRichCursorShape.md) |
| `HoverLink: Integer (read-only)` | `Integer` |
| `Dragging: Boolean (read-only)` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnInvalidate: TsgcRichInvalidateEvent` | [TsgcRichInvalidateEvent](./TsgcRichInvalidateEvent.md) |
| `OnScrollTo: TsgcRichScrollEvent` | [TsgcRichScrollEvent](./TsgcRichScrollEvent.md) |
| `OnCaretChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnCursorChange: TsgcRichCursorEvent` | [TsgcRichCursorEvent](./TsgcRichCursorEvent.md) |
| `OnLinkClick: TsgcRichLinkEvent` | [TsgcRichLinkEvent](./TsgcRichLinkEvent.md) |
| `OnLinkHover: TsgcRichLinkEvent` | [TsgcRichLinkEvent](./TsgcRichLinkEvent.md) |
| `OnAutoScroll: TsgcRichAutoScrollEvent` | [TsgcRichAutoScrollEvent](./TsgcRichAutoScrollEvent.md) |

## Methods

```pascal
procedure DocumentChanged;
procedure SetViewport(aWidth, aHeight: Double);
procedure ScrollTo(aX, aY: Double);
procedure ScrollCaretIntoView;
function ScrollMaxX: Double;
function ScrollMaxY: Double;
function IdleLayout(aMilliseconds: Integer): Boolean;
procedure DeviceToDoc(aX, aY: Double; out aDocX, aDocY: Double);
procedure DocToDevice(aDocX, aDocY: Double; out aX, aY: Double);
function DocRectToDevice(const aRect: TsgcRichRect): TsgcRichRect;
function DeviceRectToDoc(const aRect: TsgcRichRect): TsgcRichRect;
function CaretRect: TsgcRichRect;
function CaretDocRect: TsgcRichRect;
procedure SetSelection(const aAnchor, aFocus: TsgcRichPos);
procedure SetCaret(const aPos: TsgcRichPos);
procedure SelectAll;
procedure SelectWordAt(const aPos: TsgcRichPos);
procedure SelectParagraphAt(const aPos: TsgcRichPos);
procedure MoveCaret(aMove: TsgcRichCaretMove; aExtend: Boolean);
function PosAtPoint(aX, aY: Double): TsgcRichPos;
function KeyDown(aKey: Word; aShift: TsgcRichShiftState): Boolean;
function KeyPress(aChar: WideChar): Boolean;
procedure TypeText(const aText: TsgcRichString);
procedure MouseDown(aButton: TsgcRichMouseButton; aShift: TsgcRichShiftState; aX, aY: Double; aClickCount: Integer = 1);
procedure MouseMove(aShift: TsgcRichShiftState; aX, aY: Double);
procedure MouseUp(aButton: TsgcRichMouseButton; aShift: TsgcRichShiftState; aX, aY: Double);
function AutoScrollStep: Boolean;
function LinkAt(aX, aY: Double): Integer;
function LinkURL(aLinkId: Integer): TsgcRichString;
procedure Tap(aX, aY: Double);
procedure LongPress(aX, aY: Double);
function SelectionHandleRect(aHandle: TsgcRichSelectionHandle) : TsgcRichRect;
procedure MoveSelectionHandle(aHandle: TsgcRichSelectionHandle; aX, aY: Double);
procedure BeginComposition;
procedure UpdateComposition(const aText: TsgcRichString; const aAttrs: TsgcRichCompositionAttrs; aCursor: Integer);
procedure CommitComposition(const aText: TsgcRichString);
procedure CancelComposition;
function CompositionLayout(out aX, aY: Double): TsgcRichParagraphLayout;
procedure CompositionRange(out aStart, aEnd: Integer);
```

