# TsgcVCLChart

kind: class
unit: sgcCharts_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Chart: TsgcChart` | [TsgcChart](./TsgcChart.md) |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Color` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `DragCursor: TCursor` | `TCursor` |
| `DragKind: TDragKind` | `TDragKind` |
| `DragMode: TDragMode` | `TDragMode` |
| `Enabled: Boolean` | `Boolean` |
| `ParentColor: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnConstrainedResize` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnMouseWheelDown: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` |
| `OnMouseWheelUp: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` |

## Methods

```pascal
procedure SaveToPNG(const aFileName: string);
procedure SaveToSVG(const aFileName: string);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
function ShowEditor: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

