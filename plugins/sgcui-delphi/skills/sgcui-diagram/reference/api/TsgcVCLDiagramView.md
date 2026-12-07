# TsgcVCLDiagramView

unit: sgcDiagram_VCL

Add `sgcDiagram_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramView (unit sgcDiagram_VCL) is the VCL control that shows and edits a diagram. It owns a TsgcDiagramDocument, published as Diagram, and a TsgcDiagramController that handles the mouse, the keyboard and drag and drop.

**Events**

The view publishes OnChange, OnSelectionChange, OnItemClick, OnItemDblClick, OnHover, OnConnecting, OnConnected, OnDrawNode, OnTextEditing, OnTextEdited and OnZoomChange, described in Events.

### Notes

- The view has no scroll bars. The wheel scrolls, Shift and the wheel scroll horizontally, Ctrl and the wheel zoom around the pointer, and the middle button, Space or the dgtPan tool pan, see Editing and Keyboard.
- The text editor is an in place memo: Enter or leaving the memo commits, Esc cancels and Shift+Enter adds a line.
- A drop of a TsgcVCLDiagramPalette item creates the node, or the fragment, at the drop point.

### Example

```pascal
uses
  Forms,
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_VCL;

procedure AddStepAtCentre(aView: TsgcVCLDiagramView);
var
  vPoint: TsgcDiagramPoint;
  oNode: TsgcDiagramNode;
begin
  // the world point under the centre of the control
  vPoint := aView.ScreenToDiagram(sgcDiagramPoint(aView.ClientWidth / 2,
    aView.ClientHeight / 2));
  oNode := aView.Diagram.AddNode(dgsProcess, vPoint.X - 60, vPoint.Y - 30,
    120, 60, 'New step');
  aView.Diagram.Selection.Clear;
  aView.Diagram.Selection.Add(oNode);
  aView.EditText(oNode);
end;

procedure ExportView(aView: TsgcVCLDiagramView);
begin
  aView.SaveToPNG('diagram.png', 2);
  aView.SaveToSVG('diagram.svg');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `MindMap: TsgcDiagramMindMap (read-only)` | [TsgcDiagramMindMap](../types/TsgcDiagramMindMap.md) | `__property TsgcDiagramMindMap * MindMap /* read-only */;` | Registered edition. MindMapMode turns on the mind map keys (Tab, Enter, Delete, F2); MindMap (public) is the TsgcDiagramMindMap with the topic commands. See Mind Maps. |
| `Ruler: TsgcDiagramRulerModel (read-only)` | [TsgcDiagramRulerModel](../types/TsgcDiagramRulerModel.md) | `__property TsgcDiagramRulerModel * Ruler /* read-only */;` | Public. The TsgcDiagramRulerModel of the rulers. |
| `Controller: TsgcDiagramController (read-only)` | [TsgcDiagramController](../types/TsgcDiagramController.md) | `__property TsgcDiagramController * Controller /* read-only */;` | Public. The TsgcDiagramController that turns the pointer and the keyboard into edits. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Diagram: TsgcDiagramDocument` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Diagram;` | The TsgcDiagramDocument shown and edited by the view. It is streamed in the form file as the DiagramJSON property, written only when the diagram is not empty. |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](../types/TsgcDiagramTool.md) | `__property TsgcDiagramTool Tool;` | The pointer tool: dgtSelect (default), dgtPan, dgtConnector or dgtShape. |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) | `__property TsgcDiagramShape ShapeTool;` | The shape drawn by the dgtShape tool, dgsRectangle by default. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | True turns the view into a viewer: selection, hover, zoom and pan work, editing does not. |
| `MinZoom: Double` | `Double` | `__property double MinZoom;` | The zoom factor and its limits (0.05 and 8 by default). |
| `MaxZoom: Double` | `Double` | `__property double MaxZoom;` | The zoom factor and its limits (0.05 and 8 by default). |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The zoom factor and its limits (0.05 and 8 by default). |
| `ShowGrid: Boolean` | `Boolean` | `__property bool ShowGrid;` | Draws the grid of Diagram.GridSize (True by default). |
| `SnapToGrid: Boolean` | `Boolean` | `__property bool SnapToGrid;` | Snap moved and resized nodes to the grid and to the edges, centres and equal gaps of the nodes around them (both True by default). |
| `SnapToGuides: Boolean` | `Boolean` | `__property bool SnapToGuides;` | Snap moved and resized nodes to the grid and to the edges, centres and equal gaps of the nodes around them (both True by default). |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](../types/TsgcDiagramShowPorts.md) | `__property TsgcDiagramShowPorts ShowPorts;` | When the ports of the nodes are drawn: dgvNever, dgvHover (default) or dgvAlways. |
| `PlainDetail: Boolean` | `Boolean` | `__property bool PlainDetail;` | A light level of detail for large documents, off by default (False and 6). When PlainDetail is True and the node text at the current zoom is smaller than PlainDetailTextSize pixels (at 96 PPI), the view paints the nodes as plain boxes and the connectors as plain lines, without text, arrows or labels. Only the view changes: the exports and print always draw the full detail. |
| `PlainDetailTextSize: Integer` | `Integer` | `__property int PlainDetailTextSize;` | A light level of detail for large documents, off by default (False and 6). When PlainDetail is True and the node text at the current zoom is smaller than PlainDetailTextSize pixels (at 96 PPI), the view paints the nodes as plain boxes and the connectors as plain lines, without text, arrows or labels. Only the view changes: the exports and print always draw the full detail. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the diagram, the same value as Diagram.Theme (not stored separately). |
| `FontFile: string` | `string` | `__property UnicodeString FontFile;` | A font file used to draw the text, the same font in the view and in the export. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | TsgcUIPageSettings. The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `ShowRulers: Boolean` | `Boolean` | `__property bool ShowRulers;` | Rulers on the top and left edges (False by default) and their unit: druPixels, druMillimeters or druInches. A drag from a ruler adds a guide. See Rulers and Guides. |
| `RulerUnits: TsgcDiagramRulerUnits` | [TsgcDiagramRulerUnits](../types/TsgcDiagramRulerUnits.md) | `__property TsgcDiagramRulerUnits RulerUnits;` | Rulers on the top and left edges (False by default) and their unit: druPixels, druMillimeters or druInches. A drag from a ruler adds a guide. See Rulers and Guides. |
| `MindMapMode: Boolean` | `Boolean` | `__property bool MindMapMode;` | Registered edition. MindMapMode turns on the mind map keys (Tab, Enter, Delete, F2); MindMap (public) is the TsgcDiagramMindMap with the topic commands. See Mind Maps. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest repaint rate of the control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TsgcDiagramChangeEvent` | [TsgcDiagramChangeEvent](../types/TsgcDiagramChangeEvent.md) | `__property TsgcDiagramChangeEvent OnChange;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnItemClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnItemClick;` |
| `OnItemDblClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnItemDblClick;` |
| `OnHover: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnHover;` |
| `OnConnecting: TsgcDiagramConnectingEvent` | [TsgcDiagramConnectingEvent](../types/TsgcDiagramConnectingEvent.md) | `__property TsgcDiagramConnectingEvent OnConnecting;` |
| `OnConnected: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnConnected;` |
| `OnDrawNode: TsgcDiagramDrawNodeEvent` | [TsgcDiagramDrawNodeEvent](../types/TsgcDiagramDrawNodeEvent.md) | `__property TsgcDiagramDrawNodeEvent OnDrawNode;` |
| `OnTextEditing: TsgcDiagramTextEditingEvent` | [TsgcDiagramTextEditingEvent](../types/TsgcDiagramTextEditingEvent.md) | `__property TsgcDiagramTextEditingEvent OnTextEditing;` |
| `OnTextEdited: TsgcDiagramNodeEvent` | [TsgcDiagramNodeEvent](../types/TsgcDiagramNodeEvent.md) | `__property TsgcDiagramNodeEvent OnTextEdited;` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
function AnnounceCommand(aCommand: TsgcDiagramAccCommand; aCount: Integer): Boolean;
procedure DragDrop(Source: TObject; X, Y: Integer);
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function AddPool(const aX, aY: Double; aLanes: Integer; aVertical: Boolean): TsgcDiagramNode;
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
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall AnnounceCommand(TsgcDiagramAccCommand aCommand, int aCount);
void __fastcall DragDrop(TObject * Source, int X, int Y);
TsgcDiagramImportResult * __fastcall ImportFromFile(const UnicodeString aFileName, TsgcDiagramImportFormat aFormat = dgfAuto);
TsgcDiagramImportResult * __fastcall ImportFromStream(TStream * aStream, TsgcDiagramImportFormat aFormat = dgfAuto);
TsgcDiagramImportResult * __fastcall ImportFromFile(const UnicodeString aFileName, TsgcDiagramImportFormat aFormat, const TsgcDiagramImportOptions &aOptions);
TsgcDiagramImportResult * __fastcall ImportFromStream(TStream * aStream, TsgcDiagramImportFormat aFormat, const TsgcDiagramImportOptions &aOptions);
TsgcDiagramNode * __fastcall AddPool(const double aX, const double aY, int aLanes, bool aVertical);
void __fastcall ZoomToFit();
void __fastcall ZoomToSelection();
void __fastcall CenterOn(const TsgcDiagramPoint &aPoint);
TsgcDiagramPoint __fastcall ScreenToDiagram(const TsgcDiagramPoint &aPoint);
TsgcDiagramPoint __fastcall DiagramToScreen(const TsgcDiagramPoint &aPoint);
void __fastcall Undo();
void __fastcall Redo();
void __fastcall CopyToClipboard();
void __fastcall CutToClipboard();
void __fastcall PasteFromClipboard();
void __fastcall DeleteSelection();
bool __fastcall EditText(TsgcDiagramNode * aNode);
void __fastcall SaveToPNG(const UnicodeString aFileName, const double aScale = 1);
void __fastcall SaveToPNG(TStream * aStream, const double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, const double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, const double aScale = 1);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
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

