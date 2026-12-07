# TsgcFMXChart

unit: sgcCharts_FMX

Add `sgcCharts_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_FMX

**TsgcFMXChart** is the FireMonkey view of a TsgcChart model: a `TControl` descendant that paints the chart assigned to its **Chart** property on Windows, macOS, iOS and Android. The unit compiles to nothing unless `SGC_CHARTS_FMX` is defined, which requires Delphi XE6 or later. The model carries no drawing code, so the same chart can also be shown by a TsgcVCLChart or rendered headlessly by a TsgcChartRenderer at the same time.

### MaxFPS throttling

**MaxFPS** is not a property of this control, it belongs to the chart model (see TsgcChart). A change notification from the chart only marks the control dirty and schedules a repaint, at most **Chart.MaxFPS** times per second: when the next frame is already due the control is repainted immediately, otherwise a one-shot timer repaints it when the frame becomes due. Frames are paced against a running deadline (previous deadline plus 1000 divided by **MaxFPS**), not against a fixed interval from the last paint. A notification that arrives on a feed thread never touches the control directly, it queues a call to the main thread with **TThread.Queue** (at most one pending call), and the main thread schedules the repaint; the destructor removes a call that is still queued.

### Overlay-only repaints

The control also registers a second, overlay listener on the chart. A change that only moves the crosshair, the tooltip or a rubber band selection (**TsgcChart.InvalidateOverlay**) does not run a full repaint: the axes, series, background, title and legend are not redrawn. Instead the pixels from the last full render are copied back into the internal raster and only **TsgcChart.RenderOverlay** is drawn on top, which is why **OverlayFrameCount** and **FrameCount** are tracked separately. A full render still happens whenever the control is dirty for another reason, such as resizing, a scene scale change, or a change to the chart's data, axes, theme or layout.

### Example: Plotting a chart in an FMX form

```pascal
uses
  System.SysUtils, System.Types, System.Math, System.Classes,
  FMX.Types, FMX.Forms, FMX.Controls,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcCharts_FMX;

type
  TfrmMain = class(TForm)
  private
    FChart: TsgcChart;
    FView: TsgcFMXChart;
    FSeries: TsgcChartSeries_Line;
  public
    constructor Create(aOwner: TComponent); override;
  end;

constructor TfrmMain.Create(aOwner: TComponent);
var
  i: Integer;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcCharts FMX Sample';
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

  FView := TsgcFMXChart.Create(Self);
  FView.Parent := Self;
  FView.Align := TAlignLayout.Client;
  FView.Chart := FChart;
end;

// elsewhere, e.g. from an action or before closing:
FView.SaveToPNG('chart.png');
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` | The chart model this control paints. Assigning it registers the control as a listener; clearing it, or destroying the chart, stops the control from painting anything. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |  |
| `EnableDragHighlight` |  | `__property EnableDragHighlight;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `RotationAngle` |  | `__property RotationAngle;` |  |
| `RotationCenter` |  | `__property RotationCenter;` |  |
| `Scale` |  | `__property Scale;` |  |
| `Size` |  | `__property Size;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TouchTargetExpansion` |  | `__property TouchTargetExpansion;` |  |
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
| `OnDragEnter` |  | `__property OnDragEnter;` |
| `OnDragLeave` |  | `__property OnDragLeave;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragEnd` |  | `__property OnDragEnd;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName);
void __fastcall SaveToSVG(const UnicodeString aFileName);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
bool __fastcall ShowEditor();
void __fastcall ShowEditor(TProc<Boolean> * const aOnClose);
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `SaveToPNG` | Renders **Chart** at the control's current size and scene scale into a fresh PNG file. A no-op when **Chart** is nil. |
| `SaveToSVG` | Renders **Chart** at the control's current size and scene scale into an SVG file. A no-op when **Chart** is nil. |
| `CreatePrintSource` | Returns a new page source (TsgcChartPrintSource) with the current content of the chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the chart on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the chart: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ShowEditor` | Shows the runtime chart editor. The first overload is modal on desktop platforms and returns True when closed with OK. On Android and iOS use the second overload: it does not block and aOnClose receives True when the user chose OK. See Runtime Editor. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `DetectPixelOrder` | Writes a probe pixel into mapped bitmap data and reads it back to find whether the platform bitmap stores `fpoBGRA`, `fpoRGBA` or another (`fpoOther`) channel order. Used internally before copying rendered pixels into an FMX bitmap; most applications never call it directly. |
| `CopyToBitmapData` | Converts the straight ARGB pixels of **aRasterizer** into the premultiplied pixels of mapped bitmap data, over the smaller of the two sizes. Used internally by **Paint**; most applications never call it directly. |

## Method details

### SaveToPNG

Renders **Chart** at the control's current size and scene scale into a fresh PNG file. A no-op when **Chart** is nil.

```pascal
procedure SaveToPNG(const aFileName: string);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName);
```

### SaveToSVG

Renders **Chart** at the control's current size and scene scale into an SVG file. A no-op when **Chart** is nil.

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

Prints the chart on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the chart: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ShowEditor

Shows the runtime chart editor. The first overload is modal on desktop platforms and returns True when closed with OK. On Android and iOS use the second overload: it does not block and aOnClose receives True when the user chose OK. See Runtime Editor.

```pascal
function ShowEditor: Boolean;
procedure ShowEditor(const aOnClose: TProc<Boolean>);
```

```cpp
bool __fastcall ShowEditor();
void __fastcall ShowEditor(TProc<Boolean> * const aOnClose);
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

### DetectPixelOrder

Writes a probe pixel into mapped bitmap data and reads it back to find whether the platform bitmap stores `fpoBGRA`, `fpoRGBA` or another (`fpoOther`) channel order. Used internally before copying rendered pixels into an FMX bitmap; most applications never call it directly.

```pascal
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
```

```cpp
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
```

**Returns:** TsgcFMXChartPixelOrder

### CopyToBitmapData

Converts the straight ARGB pixels of **aRasterizer** into the premultiplied pixels of mapped bitmap data, over the smaller of the two sizes. Used internally by **Paint**; most applications never call it directly.

```pascal
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
```

```cpp
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
```

