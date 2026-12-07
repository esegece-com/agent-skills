# TsgcFMXChart

kind: class
unit: sgcCharts_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Chart: TsgcChart` | [TsgcChart](./TsgcChart.md) |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `TabStop: Boolean` | `Boolean` |
| `ClipChildren: Boolean` | `Boolean` |
| `ClipParent: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `DragMode: TDragMode` | `TDragMode` |
| `EnableDragHighlight` |  |
| `Enabled: Boolean` | `Boolean` |
| `Locked: Boolean` | `Boolean` |
| `Height` |  |
| `Hint: string` | `string` |
| `HitTest` |  |
| `Padding` |  |
| `Opacity` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `RotationAngle` |  |
| `RotationCenter` |  |
| `Scale` |  |
| `Size` |  |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `TouchTargetExpansion` |  |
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
| `OnDragEnter` |  |
| `OnDragLeave` |  |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` |
| `OnDragEnd` |  |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |
| `OnPainting` |  |
| `OnPaint` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnResized` |  |

## Methods

```pascal
procedure SaveToPNG(const aFileName: string);
procedure SaveToSVG(const aFileName: string);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
function ShowEditor: Boolean;
procedure ShowEditor(const aOnClose: TProc<Boolean>);
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

