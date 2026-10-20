# TsgcReportDesignController

kind: class
unit: sgcReportDesign_Controller

## Properties

| Delphi | Type |
| --- | --- |
| `LastKeyCommand: TsgcReportDesignKeyCommand (read-only)` | [TsgcReportDesignKeyCommand](./TsgcReportDesignKeyCommand.md) |
| `LastKeyBand: TsgcReportBand (read-only)` | [TsgcReportBand](./TsgcReportBand.md) |
| `Document: TsgcReportDesignDocument (read-only)` | [TsgcReportDesignDocument](./TsgcReportDesignDocument.md) |
| `Renderer: TsgcReportDesignRenderer (read-only)` | [TsgcReportDesignRenderer](./TsgcReportDesignRenderer.md) |
| `Ruler: TsgcReportDesignRulerModel (read-only)` | [TsgcReportDesignRulerModel](./TsgcReportDesignRulerModel.md) |
| `Host: IsgcReportDesignHost` | [IsgcReportDesignHost](./IsgcReportDesignHost.md) |
| `SnapToGrid: Boolean` | `Boolean` |
| `SnapToGuides: Boolean` | `Boolean` |
| `SnapToItems: Boolean` | `Boolean` |
| `SnapToBand: Boolean` | `Boolean` |
| `MinItemSize: Double` | `Double` |
| `ActiveBandName: string` | `string` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DragKind: TsgcReportDesignDragKind (read-only)` | [TsgcReportDesignDragKind](./TsgcReportDesignDragKind.md) |
| `RubberBandRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnEditItem: TsgcReportDesignItemEvent` | [TsgcReportDesignItemEvent](./TsgcReportDesignItemEvent.md) |
| `OnGetClipboardText: TsgcReportDesignGetTextEvent` | [TsgcReportDesignGetTextEvent](./TsgcReportDesignGetTextEvent.md) |
| `OnSetClipboardText: TsgcReportDesignSetTextEvent` | [TsgcReportDesignSetTextEvent](./TsgcReportDesignSetTextEvent.md) |

## Methods

```pascal
procedure MouseDown(const aX, aY: Double; aButton: TsgcReportDesignMouseButton; aShift: TShiftState);
procedure MouseMove(const aX, aY: Double; aShift: TShiftState);
procedure MouseUp(const aX, aY: Double; aButton: TsgcReportDesignMouseButton; aShift: TShiftState);
procedure DblClick(const aX, aY: Double);
function MouseWheel(const aX, aY: Double; aDelta: Integer; aShift: TShiftState): Boolean;
function KeyDown(aKey: TsgcReportDesignKey; aShift: TShiftState; aRightToLeft: Boolean = False): Boolean;
procedure CancelDrag;
procedure PaintOverlay(aCanvas: TsgcUICanvas);
function DragOver(aBand: TsgcReportBand; const aX, aY: Double): Boolean;
procedure DragLeave;
function DropKind(aKind: TsgcReportItemKind; aBand: TsgcReportBand; const aX, aY: Double): TsgcReportItem;
function DropField(const aSourceName, aFieldName: string; aBand: TsgcReportBand; const aX, aY: Double): TsgcReportItem;
procedure CopySelection;
procedure CutSelection;
function Paste: Boolean;
procedure SelectAll;
```

