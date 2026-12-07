# TsgcVCLChart

kind: class
unit: sgcCharts_VCL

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Chart: TsgcChart` | [TsgcChart](./TsgcChart.md) | The chart model this control paints. Assigning it registers the control as a listener; clearing it, or destroying the chart, stops the control from painting anything. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Color` |  |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `DragCursor: TCursor` | `TCursor` |  |
| `DragKind: TDragKind` | `TDragKind` |  |
| `DragMode: TDragMode` | `TDragMode` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `ParentColor: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | Number of full frames rendered since the control was created. |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | Number of overlay-only frames rendered since the control was created. See **Overlay-only repaints** below. |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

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

