# TsgcVCLChart

unit: sgcCharts_VCL

Add `sgcCharts_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_VCL

**TsgcVCLChart** is the VCL view of a TsgcChart model: a `TCustomControl` descendant, Windows only, that paints the chart assigned to its **Chart** property. The control registers a listener on the chart and repaints itself whenever the model changes; the model itself carries no drawing code, so the same chart can also be shown by a TsgcFMXChart or rendered headlessly by a TsgcChartRenderer at the same time.

### MaxFPS throttling

**MaxFPS** is not a property of this control, it belongs to the chart model (see TsgcChart). A change notification from the chart only marks the control dirty and schedules a repaint, at most **Chart.MaxFPS** times per second: when the next frame is already due the control is invalidated immediately, otherwise a one-shot timer invalidates it when the frame becomes due. Frames are paced against a running deadline (previous deadline plus 1000 divided by **MaxFPS**), not against a fixed interval from the last paint, so the Windows timer granularity does not let the effective rate drift below the cap. A notification that arrives on a feed thread never touches the control directly, it posts a private message the main thread picks up before scheduling the repaint.

### Overlay-only repaints

The control also registers a second, overlay listener on the chart. A change that only moves the crosshair, the tooltip or a rubber band selection (**TsgcChart.InvalidateOverlay**) does not run a full repaint: the axes, series, background, title and legend are not redrawn. Instead the pixels from the last full render are copied back into the internal raster and only **TsgcChart.RenderOverlay** is drawn on top, which is why **OverlayFrameCount** and **FrameCount** are tracked separately. A full render still happens whenever the control is dirty for another reason, such as resizing, a PPI change, or a change to the chart's data, axes, theme or layout.

### Example: Plotting a chart in a VCL form

```pascal
uses
  Forms, Classes, SysUtils, Math, ExtCtrls, Controls,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcCharts_VCL;

type
  TfrmMain = class(TForm)
  private
    FChart: TsgcChart;
    FView: TsgcVCLChart;
    FSeries: TsgcChartSeries_Line;
  public
    constructor Create(aOwner: TComponent); override;
  end;

constructor TfrmMain.Create(aOwner: TComponent);
var
  i: Integer;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcCharts VCL Sample';
  Width := 820;
  Height := 480;

  FChart := TsgcChart.Create(Self);
  FChart.Axes.Add.Name := 'bottom';
  FChart.Axes[0].Position := capBottom;
  FChart.Axes.Add.Name := 'left';
  FChart.Axes[1].Position := capLeft;

  FSeries := TsgcChartSeries_Line.Create(Self);
  FSeries.Chart := FChart;
  FSeries.AxisX := 'bottom';
  FSeries.AxisY := 'left';
  for i := 0 to 99 do
    FSeries.AddXY(i, Sin(i / 10) * 50 + 50);

  FView := TsgcVCLChart.Create(Self);
  FView.Parent := Self;
  FView.Align := alClient;
  FView.Chart := FChart;
end;

// elsewhere, e.g. from a menu action or before closing:
FView.SaveToPNG('chart.png');
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` | The chart model this control paints. Assigning it registers the control as a listener; clearing it, or destroying the chart, stops the control from painting anything. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |  |
| `DragKind: TDragKind` | `TDragKind` | `__property TDragKind DragKind;` |  |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` | Number of full frames rendered since the control was created. |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` | Number of overlay-only frames rendered since the control was created. See **Overlay-only repaints** below. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` | `__property TCanResizeEvent OnCanResize;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnConstrainedResize` |  | `__property OnConstrainedResize;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseWheelDown: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelDown;` |
| `OnMouseWheelUp: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName);
void __fastcall SaveToSVG(const UnicodeString aFileName);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
bool __fastcall ShowEditor();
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
| `SaveToPNG` | Renders **Chart** at the control's current client size and PPI into a fresh PNG file. A no-op when **Chart** is nil. |
| `SaveToSVG` | Renders **Chart** at the control's current client size and PPI into an SVG file. A no-op when **Chart** is nil. |
| `CreatePrintSource` | Returns a new page source (TsgcChartPrintSource) with the current content of the chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ShowEditor` | Shows the modal runtime chart editor over the chart, at the PPI of the control. Returns True when the dialog was closed with OK; Cancel changes nothing. See Runtime Editor. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### SaveToPNG

Renders **Chart** at the control's current client size and PPI into a fresh PNG file. A no-op when **Chart** is nil.

```pascal
procedure SaveToPNG(const aFileName: string);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName);
```

### SaveToSVG

Renders **Chart** at the control's current client size and PPI into an SVG file. A no-op when **Chart** is nil.

```pascal
procedure SaveToSVG(const aFileName: string);
```

```cpp
void __fastcall SaveToSVG(const UnicodeString aFileName);
```

### CreatePrintSource

Returns a new page source (TsgcChartPrintSource) with the current content of the chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ShowEditor

Shows the modal runtime chart editor over the chart, at the PPI of the control. Returns True when the dialog was closed with OK; Cancel changes nothing. See Runtime Editor.

```pascal
function ShowEditor: Boolean;
```

```cpp
bool __fastcall ShowEditor();
```

**Returns:** Boolean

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

