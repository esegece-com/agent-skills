# TsgcFMXDiagramView

kind: class
unit: sgcDiagram_FMX

## Overview

TsgcFMXDiagramView (unit sgcDiagram_FMX) is the FireMonkey control that shows and edits a diagram on Windows, macOS, Linux, iOS and Android. It has the same properties, methods and events as TsgcVCLDiagramView: Diagram, Tool, ShapeTool, ReadOnly, Zoom, MinZoom, MaxZoom, ShowGrid, SnapToGrid, SnapToGuides, ShowPorts, Theme, FontFile, MaxFPS, PlainDetail, PlainDetailTextSize, Controller, PrintSettings, the zoom, clipboard, undo and export methods, the print methods Print, ShowPrintPreview, ExportToPDF and CreatePrintSource, and OnChange, OnSelectionChange, OnItemClick, OnItemDblClick, OnHover, OnConnecting, OnConnected, OnDrawNode, OnTextEditing, OnTextEdited and OnZoomChange, described in Events.

### Differences from the VCL view

- The diagram is streamed in the fmx file as the DiagramJSON property, written only when the diagram is not empty.
- Positions are in device pixels: the local coordinates of the control times its scale.
- A pinch zooms around the centre of the pinch. A finger that starts on an item drags it; a finger that starts on empty space pans.
- The FMX mouse wheel has no position, so the wheel zooms around the last pointer position.
- iOS and Android have no drag and drop service: tap a palette item to arm it, then tap the view to place the shape.
- The FMX form handles Tab before the focused control, so Tab and Shift+Tab do not cycle the items.
- The text editor is a plain FMX TMemo that follows the style of the form.
- Print works on Windows and macOS, where Print(True) shows the FireMonkey print dialog, and raises EsgcUIPrint on iOS and Android. ShowPrintPreview is modal on Windows and macOS, not modal on iOS and Android, and returns True. The PDF export works on every platform. See Printing.
- The rulers, the mind map mode, AnnounceCommand, ImportFromFile, ImportFromStream (with the TsgcDiagramImportOptions overloads) and AddPool (one undo step) work as on the VCL view.

### Example

```pascal
uses
  FMX.Forms, FMX.Types,
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_FMX;

function CreateTouchViewer(aForm: TForm; const aFileName: string)
  : TsgcFMXDiagramView;
begin
  Result := TsgcFMXDiagramView.Create(aForm);
  Result.Parent := aForm;
  Result.Align := TAlignLayout.Client;
  Result.ReadOnly := True;
  Result.ShowGrid := False;
  Result.ShowPorts := dgvNever;
  Result.MinZoom := 0.25;
  Result.Diagram.LoadFromFile(aFileName);
  Result.ZoomToFit;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `MindMap: TsgcDiagramMindMap (read-only)` | [TsgcDiagramMindMap](./TsgcDiagramMindMap.md) | Registered edition. MindMapMode turns on the mind map keys (Tab, Enter, Delete, F2); MindMap (public) is the TsgcDiagramMindMap with the topic commands. See Mind Maps. |
| `Ruler: TsgcDiagramRulerModel (read-only)` | [TsgcDiagramRulerModel](./TsgcDiagramRulerModel.md) | Public. The TsgcDiagramRulerModel of the rulers. |
| `Controller: TsgcDiagramController (read-only)` | [TsgcDiagramController](./TsgcDiagramController.md) | Public. The TsgcDiagramController that turns the pointer and the keyboard into edits. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `CanFocus` |  |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `Cursor: TCursor` | `TCursor` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `HitTest` |  |  |
| `Margins` |  |  |
| `Opacity` |  |  |
| `Padding` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `Diagram: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) | The TsgcDiagramDocument shown and edited by the view. It is streamed in the form file as the DiagramJSON property, written only when the diagram is not empty. |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](./TsgcDiagramTool.md) | The pointer tool: dgtSelect (default), dgtPan, dgtConnector or dgtShape. |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) | The shape drawn by the dgtShape tool, dgsRectangle by default. |
| `ReadOnly: Boolean` | `Boolean` | True turns the view into a viewer: selection, hover, zoom and pan work, editing does not. |
| `MinZoom: Double` | `Double` | The zoom factor and its limits (0.05 and 8 by default). |
| `MaxZoom: Double` | `Double` | The zoom factor and its limits (0.05 and 8 by default). |
| `Zoom: Double` | `Double` | The zoom factor and its limits (0.05 and 8 by default). |
| `ShowGrid: Boolean` | `Boolean` | Draws the grid of Diagram.GridSize (True by default). |
| `SnapToGrid: Boolean` | `Boolean` | Snap moved and resized nodes to the grid and to the edges, centres and equal gaps of the nodes around them (both True by default). |
| `SnapToGuides: Boolean` | `Boolean` | Snap moved and resized nodes to the grid and to the edges, centres and equal gaps of the nodes around them (both True by default). |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](./TsgcDiagramShowPorts.md) | When the ports of the nodes are drawn: dgvNever, dgvHover (default) or dgvAlways. |
| `PlainDetail: Boolean` | `Boolean` | A light level of detail for large documents, off by default (False and 6). When PlainDetail is True and the node text at the current zoom is smaller than PlainDetailTextSize pixels (at 96 PPI), the view paints the nodes as plain boxes and the connectors as plain lines, without text, arrows or labels. Only the view changes: the exports and print always draw the full detail. |
| `PlainDetailTextSize: Integer` | `Integer` | A light level of detail for large documents, off by default (False and 6). When PlainDetail is True and the node text at the current zoom is smaller than PlainDetailTextSize pixels (at 96 PPI), the view paints the nodes as plain boxes and the connectors as plain lines, without text, arrows or labels. Only the view changes: the exports and print always draw the full detail. |
| `ShowRulers: Boolean` | `Boolean` | Rulers on the top and left edges (False by default) and their unit: druPixels, druMillimeters or druInches. A drag from a ruler adds a guide. See Rulers and Guides. |
| `RulerUnits: TsgcDiagramRulerUnits` | [TsgcDiagramRulerUnits](./TsgcDiagramRulerUnits.md) | Rulers on the top and left edges (False by default) and their unit: druPixels, druMillimeters or druInches. A drag from a ruler adds a guide. See Rulers and Guides. |
| `MindMapMode: Boolean` | `Boolean` | Registered edition. MindMapMode turns on the mind map keys (Tab, Enter, Delete, F2); MindMap (public) is the TsgcDiagramMindMap with the topic commands. See Mind Maps. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the diagram, the same value as Diagram.Theme (not stored separately). |
| `FontFile: string` | `string` | A font file used to draw the text, the same font in the view and in the export. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) | TsgcUIPageSettings. The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `MaxFPS: Integer` | `Integer` | The highest repaint rate of the control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcDiagramChangeEvent` | [TsgcDiagramChangeEvent](./TsgcDiagramChangeEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnItemDblClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnHover: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnConnecting: TsgcDiagramConnectingEvent` | [TsgcDiagramConnectingEvent](./TsgcDiagramConnectingEvent.md) |
| `OnConnected: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnDrawNode: TsgcDiagramDrawNodeEvent` | [TsgcDiagramDrawNodeEvent](./TsgcDiagramDrawNodeEvent.md) |
| `OnTextEditing: TsgcDiagramTextEditingEvent` | [TsgcDiagramTextEditingEvent](./TsgcDiagramTextEditingEvent.md) |
| `OnTextEdited: TsgcDiagramNodeEvent` | [TsgcDiagramNodeEvent](./TsgcDiagramNodeEvent.md) |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |

## Methods

```pascal
function AnnounceCommand(aCommand: TsgcDiagramAccCommand; aCount: Integer): Boolean;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function AddPool(const aX, aY: Double; aLanes: Integer; aVertical: Boolean): TsgcDiagramNode;
procedure DragEnter(const Data: TDragObject; const Point: TPointF);
procedure DragOver(const Data: TDragObject; const Point: TPointF; var Operation: TDragOperation);
procedure DragDrop(const Data: TDragObject; const Point: TPointF);
procedure DragLeave;
procedure ZoomToFit;
procedure ZoomToSelection;
procedure CenterOn(const aPoint: TsgcDiagramPoint);
function ScreenToDiagram(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
function DiagramToScreen(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
procedure Undo;
procedure Redo;
procedure CopyToClipboard;
procedure CutToClipboard;
procedure PasteFromClipboard;
procedure DeleteSelection;
function EditText(aNode: TsgcDiagramNode): Boolean;
procedure SaveToPNG(const aFileName: string; const aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; const aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; const aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; const aScale: Double = 1);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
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

| Methods | Description |
| --- | --- |
| `AnnounceCommand` | Sends the announcement of an align, distribute, same size, z order or flip command to the screen reader. See Align and Distribute. |
| `ImportFromFile` | Registered edition. Imports a draw.io, Visio, GraphML or Mermaid file in one undo step and returns a TsgcDiagramImportResult that the caller frees. The overloads with aOptions (TsgcDiagramImportOptions) take ClearDocument, PageIndex and MaxBytes; AsUndoStep is always forced, so a failed import leaves the diagram unchanged. See Import. |
| `AddPool` | Registered edition. Adds a pool with aLanes lanes in one undo step, named "Add pool". To change the pool in the same step, for example its Text, call Diagram.BeginTransaction before AddPool and Diagram.EndTransaction after the change; a change outside a transaction clears the undo history. See Swimlanes. |
| `ZoomToFit` | Zoom so the whole diagram, or the selection, fills the view. |
| `ZoomToSelection` | Zoom so the whole diagram, or the selection, fills the view. |
| `CenterOn` | Scrolls a world point to the centre of the view. |
| `ScreenToDiagram` | Convert between the device pixels of the view and world units. |
| `DiagramToScreen` | Convert between the device pixels of the view and world units. |
| `Undo` | Undo or redo the last step of the document. |
| `Redo` | Undo or redo the last step of the document. |
| `CopyToClipboard` | The clipboard of the diagram, see Undo and Clipboard. |
| `CutToClipboard` | The clipboard of the diagram, see Undo and Clipboard. |
| `PasteFromClipboard` | The clipboard of the diagram, see Undo and Clipboard. |
| `DeleteSelection` | Deletes the selected items as one undo step. |
| `EditText` | Opens the in place editor on the text of a node; returns False when the edit is not allowed. |
| `SaveToPNG` | Export to a file or a stream, with an optional scale (1 by default). |
| `SaveToSVG` | Export to a file or a stream, with an optional scale (1 by default). |
| `CreatePrintSource` | Returns a new page source (TsgcDiagramPrintSource) with the current content of the diagram, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the diagram. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the diagram and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### AnnounceCommand

Sends the announcement of an align, distribute, same size, z order or flip command to the screen reader. See Align and Distribute.

```pascal
function AnnounceCommand(aCommand: TsgcDiagramAccCommand; aCount: Integer): Boolean;
```

```cpp
bool __fastcall AnnounceCommand(TsgcDiagramAccCommand aCommand, int aCount);
```

### ImportFromFile

Registered edition. Imports a draw.io, Visio, GraphML or Mermaid file in one undo step and returns a TsgcDiagramImportResult that the caller frees. The overloads with aOptions (TsgcDiagramImportOptions) take ClearDocument, PageIndex and MaxBytes; AsUndoStep is always forced, so a failed import leaves the diagram unchanged. See Import.

```pascal
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
```

```cpp
TsgcDiagramImportResult * __fastcall ImportFromFile(const UnicodeString aFileName, TsgcDiagramImportFormat aFormat = dgfAuto);
TsgcDiagramImportResult * __fastcall ImportFromFile(const UnicodeString aFileName, TsgcDiagramImportFormat aFormat, const TsgcDiagramImportOptions &aOptions);
```

### AddPool

Registered edition. Adds a pool with aLanes lanes in one undo step, named "Add pool". To change the pool in the same step, for example its Text, call Diagram.BeginTransaction before AddPool and Diagram.EndTransaction after the change; a change outside a transaction clears the undo history. See Swimlanes.

```pascal
function AddPool(const aX, aY: Double; aLanes: Integer; aVertical: Boolean): TsgcDiagramNode;
```

```cpp
TsgcDiagramNode * __fastcall AddPool(const double aX, const double aY, int aLanes, bool aVertical);
```

### ZoomToFit

Zoom so the whole diagram, or the selection, fills the view.

```pascal
procedure ZoomToFit;
```

```cpp
void __fastcall ZoomToFit();
```

### ZoomToSelection

Zoom so the whole diagram, or the selection, fills the view.

```pascal
procedure ZoomToSelection;
```

```cpp
void __fastcall ZoomToSelection();
```

### CenterOn

Scrolls a world point to the centre of the view.

```pascal
procedure CenterOn(const aPoint: TsgcDiagramPoint);
```

```cpp
void __fastcall CenterOn(const TsgcDiagramPoint &aPoint);
```

### ScreenToDiagram

Convert between the device pixels of the view and world units.

```pascal
function ScreenToDiagram(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
```

```cpp
TsgcDiagramPoint __fastcall ScreenToDiagram(const TsgcDiagramPoint &aPoint);
```

### DiagramToScreen

Convert between the device pixels of the view and world units.

```pascal
function DiagramToScreen(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
```

```cpp
TsgcDiagramPoint __fastcall DiagramToScreen(const TsgcDiagramPoint &aPoint);
```

### Undo

Undo or redo the last step of the document.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

Undo or redo the last step of the document.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CopyToClipboard

The clipboard of the diagram, see Undo and Clipboard.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### CutToClipboard

The clipboard of the diagram, see Undo and Clipboard.

```pascal
procedure CutToClipboard;
```

```cpp
void __fastcall CutToClipboard();
```

### PasteFromClipboard

The clipboard of the diagram, see Undo and Clipboard.

```pascal
procedure PasteFromClipboard;
```

```cpp
void __fastcall PasteFromClipboard();
```

### DeleteSelection

Deletes the selected items as one undo step.

```pascal
procedure DeleteSelection;
```

```cpp
void __fastcall DeleteSelection();
```

### EditText

Opens the in place editor on the text of a node; returns False when the edit is not allowed.

```pascal
function EditText(aNode: TsgcDiagramNode): Boolean;
```

```cpp
bool __fastcall EditText(TsgcDiagramNode * aNode);
```

### SaveToPNG

Export to a file or a stream, with an optional scale (1 by default).

```pascal
procedure SaveToPNG(const aFileName: string; const aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; const aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName, const double aScale = 1);
void __fastcall SaveToPNG(TStream * aStream, const double aScale = 1);
```

### SaveToSVG

Export to a file or a stream, with an optional scale (1 by default).

```pascal
procedure SaveToSVG(const aFileName: string; const aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; const aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(const UnicodeString aFileName, const double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, const double aScale = 1);
```

### CreatePrintSource

Returns a new page source (TsgcDiagramPrintSource) with the current content of the diagram, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

### Print

Prints the diagram. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the diagram and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```

