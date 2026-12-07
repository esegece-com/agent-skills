# TsgcPDFImageEditorModel

kind: class
unit: sgcPDF_ImageEditor

## Properties

| Delphi | Type |
| --- | --- |
| `ImageWidth: Integer (read-only)` | `Integer` |
| `ImageHeight: Integer (read-only)` | `Integer` |
| `Rotation: Integer` | `Integer` |
| `FlipHorizontal: Boolean` | `Boolean` |
| `FlipVertical: Boolean` | `Boolean` |
| `CropRect: TsgcPDFImageRect` | [TsgcPDFImageRect](./TsgcPDFImageRect.md) |
| `HasCrop: Boolean (read-only)` | `Boolean` |
| `OutputWidth: Integer (read-only)` | `Integer` |
| `OutputHeight: Integer (read-only)` | `Integer` |
| `Zoom: Double` | `Double` |
| `ZoomMode: TsgcPDFImageZoomMode` | [TsgcPDFImageZoomMode](./TsgcPDFImageZoomMode.md) |
| `ScrollX: Double` | `Double` |
| `ScrollY: Double` | `Double` |
| `ViewWidth: Integer (read-only)` | `Integer` |
| `ViewHeight: Integer (read-only)` | `Integer` |
| `Annotations: TsgcPDFImageAnnotations (read-only)` | [TsgcPDFImageAnnotations](./TsgcPDFImageAnnotations.md) |
| `Tool: TsgcPDFImageTool` | [TsgcPDFImageTool](./TsgcPDFImageTool.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `PenColor: Cardinal` | `Cardinal` |
| `PenWidth: Double` | `Double` |
| `FillColor: Cardinal` | `Cardinal` |
| `FontName: string` | `string` |
| `FontSize: Double` | `Double` |
| `SpacePan: Boolean` | `Boolean` |
| `DragMode: TsgcPDFImageDragMode (read-only)` | [TsgcPDFImageDragMode](./TsgcPDFImageDragMode.md) |
| `Editing: Boolean (read-only)` | `Boolean` |
| `CropPending: TsgcPDFImageRect (read-only)` | [TsgcPDFImageRect](./TsgcPDFImageRect.md) |
| `Modified: Boolean` | `Boolean` |
| `UndoLimit: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |
| `OnToolChange: TNotifyEvent` | `TNotifyEvent` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnAnnotationAdded: TsgcPDFImageAnnotationEvent` | [TsgcPDFImageAnnotationEvent](./TsgcPDFImageAnnotationEvent.md) |
| `OnEditText: TsgcPDFImageEditTextEvent` | [TsgcPDFImageEditTextEvent](./TsgcPDFImageEditTextEvent.md) |
| `OnInvalidate: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetImageSize(aWidth, aHeight: Integer; aResetEdits: Boolean = True);
procedure SetViewSize(aWidth, aHeight: Integer);
function SourceToOutput(aX, aY: Double): TsgcPDFImagePoint;
function OutputToSource(aX, aY: Double): TsgcPDFImagePoint;
function OutputToView(aX, aY: Double): TsgcPDFImagePoint;
function ViewToOutput(aX, aY: Double): TsgcPDFImagePoint;
function ImageToView(aX, aY: Double): TsgcPDFImagePoint;
function ViewToImage(aX, aY: Double): TsgcPDFImagePoint;
procedure GetSourceToOutputMatrix(out aA, aB, aC, aD, aE, aF: Double);
function ViewOffsetX: Double;
function ViewOffsetY: Double;
function ScrollMaxX: Double;
function ScrollMaxY: Double;
procedure ZoomAt(aFactor, aViewX, aViewY: Double);
procedure ZoomIn;
procedure ZoomOut;
procedure ClampScroll;
procedure UpdateZoom;
procedure MouseDown(aViewX, aViewY: Double; aShift: TShiftState);
procedure MouseMove(aViewX, aViewY: Double; aShift: TShiftState);
procedure MouseUp(aViewX, aViewY: Double; aShift: TShiftState);
procedure CancelAction;
function HitTestView(aViewX, aViewY: Double): Integer;
function HandleAtView(aViewX, aViewY: Double): TsgcPDFImageHandle;
function CropHandleAtView(aViewX, aViewY: Double): TsgcPDFImageHandle;
procedure CommitText(const aText: string);
procedure CancelText;
procedure ApplyCrop;
procedure CancelCrop;
procedure RotateLeft;
procedure RotateRight;
procedure FlipH;
procedure FlipV;
procedure ResetEdits;
procedure DeleteSelected;
procedure SelectAll;
procedure ClearSelection;
procedure Select(aIndex: Integer; aAddToSelection: Boolean = False);
procedure BringToFront;
procedure SendToBack;
procedure NudgeSelection(aDX, aDY: Double);
procedure SetSelectionColor(aColor: Cardinal);
procedure SetSelectionWidth(aWidth: Double);
procedure SetSelectionFillColor(aColor: Cardinal);
procedure SaveUndoState;
procedure Changed;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure ClearUndo;
function GetDrawList: TsgcPDFImageDrawList;
function GetDrawList(aZoom, aOffsetX, aOffsetY: Double; aOverlays: Boolean): TsgcPDFImageDrawList;
function SaveEditsToString: string;
procedure LoadEditsFromString(const aJSON: string);
procedure SaveEditsToJSON(aStream: TStream);
procedure LoadEditsFromJSON(aStream: TStream);
function ExportToPDF(aDocument: TsgcPDFDocument; const aImageData: TBytes): TsgcPDFPage;
function ExportToPDF(aDocument: TsgcPDFDocument; const aImageData: TBytes; aPageWidth, aPageHeight: Double; aMargin: Double = 36): TsgcPDFPage;
```

