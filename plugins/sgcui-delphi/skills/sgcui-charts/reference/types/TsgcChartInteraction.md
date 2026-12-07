# TsgcChartInteraction

kind: class
unit: sgcCharts_Interaction

## Overview

**Unit:** sgcCharts_Interaction

**TsgcChartInteraction** is the input API of a TsgcChart: a `TPersistent`, framework free, that turns raw mouse, wheel and gesture calls into crosshair readouts, point clicks, zoom, pan and, in the financial edition, drawing tool and pane splitter behaviour. It carries no dependency on VCL, FMX or any windowing API; a view forwards whatever it receives from its own input events (a TsgcVCLChart, a TsgcFMXChart, or a custom host loop) as chart pixel coordinates, the same device pixel space as the rectangle given to **TsgcChart.Render**. Every chart owns exactly one interaction instance, created in its constructor and exposed as **TsgcChart.Interaction**; applications configure it there instead of creating one of their own.

### Tooltip text

The tooltip shows the text of the series for the point under the pointer. On a category axis its category line is the full category text, even when **LabelMaxWidth** of the axis cuts the tick label, see Long category labels. **TsgcChart.OnTooltipText** is raised before the tooltip is drawn: **aHit** carries the series and the point index, and **aText** holds the text, one line per line break. Changed text is drawn as plain lines, and an empty text hides the tooltip. **TsgcChartTooltipTextEvent** is declared as:

```pascal
TsgcChartTooltipTextEvent = procedure(Sender: TObject;
  const aHit: TsgcChartHitInfo; var aText: string) of object;
```

```pascal
procedure THandler.OnTooltipText(Sender: TObject;
  const aHit: TsgcChartHitInfo; var aText: string);
begin
  if aHit.SeriesIndex = 0 then
    // two plain lines for the first series
    aText := Format('Point %d' + sLineBreak + 'Value: %.2f',
      [aHit.Index, aHit.YValue])
  else
    // no tooltip for the other series
    aText := '';
end;

// vChart.OnTooltipText := vHandler.OnTooltipText;
```

### HitTest and TsgcChartHitInfo

**HitTest** reports what a chart pixel position falls on, using the plot rectangle computed by the last **TsgcChart.Render**; it changes nothing and is safe to call at any time, including outside of **MouseMove**, **MouseDown** or **MouseUp**. It returns a **TsgcChartHitInfo** record with these fields:

| Field | Type | Description |
| --- | --- | --- |
| Area | TsgcChartHitArea | The part of the chart under the position: `chaNone`, `chaPlot`, `chaAxis`, `chaLegend` or `chaTitle`. |
| Axis | TsgcChartAxis | The axis under the position when **Area** is `chaAxis`. |
| Series | TComponent | The **TsgcChartSeries** of the nearest point, nil when none. Declared as TComponent because TsgcChartInteraction is compiled before TsgcChart and the series types. |
| SeriesIndex | Integer | Index of **Series** in the chart, -1 when none. |
| Index | Integer | Logical buffer index of the point, 0 is the oldest, -1 when none. |
| XValue, YValue | Double | Values of the point. **YValue** is the Close of a candle. |
| IsOHLC | Boolean | True when the point comes from an OHLC or candlestick series. |
| Open, High, Low, Close | Double | Set only when **IsOHLC** is True. |
| PixelX, PixelY | Double | Position of the point in chart pixels. |
| Distance | Double | Pixel distance between the queried position and the point; 0 inside a bar or a candle. |
| CursorX, CursorY | Double | The queried position, as given to **HitTest**. |
| SubIndex | Integer | Item of the series under the position: a slice, a radar point, a heatmap cell, a treemap depth or a funnel stage; -1 when none. |
| ZValue | Double | Third value of the item (the heatmap cell value), NaN when none. |
| Percent | Double | Share of the item in its series (pie, funnel, treemap), NaN when none. |
| Text | string | Category text of the item (slice, spoke, cells, node path or stage), empty when none. |

**TsgcChart.OnSeriesClick** only fires when **Distance** is within a small click radius of the point; a click that lands on empty plot area still calls **HitTest** internally but does not raise the event.

### Plot areas: hover, click and series actions

Hover, click and tooltips reach the series of every plot area mode: pie, funnel and treemap cells, radar polar areas, and the heatmap in an XY area. Zoom, pan, the crosshair and the double-click zoom reset work only in XY areas. There are no new chart events: hover raises **OnCrosshairMove** and a click raises **OnSeriesClick**, both with the hit fields above; after **OnSeriesClick** the series runs its own click action through **AreaClick**, so a pie with **ExplodeOnClick** pulls the slice out and a treemap with **DrillOnClick** drills into the group. A series may supply its own tooltip text, which is drawn as plain lines. With a heatmap under a line series, a line point within the click radius wins, and otherwise the heatmap cell wins.

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Interaction, sgcCharts_Series_Category,
  sgcCharts_Series_Pie;

var
  vChart: TsgcChart;
  vPie: TsgcChartSeries_Pie;
  vRaster: TsgcUICanvas_Raster;
  vRect: TsgcUIRect;
  vHit: TsgcChartHitInfo;
  vX, vY: Double;
begin
  vChart := TsgcChart.Create(nil);
  vRaster := TsgcUICanvas_Raster.Create(400, 400);
  vPie := TsgcChartSeries_Pie.Create(nil);
  try
    vPie.Chart := vChart;
    vPie.ExplodeOnClick := True;
    vPie.SetValue('Web', 50);
    vPie.SetValue('Store', 30);
    vPie.SetValue('Phone', 20);
    // the hit test uses the geometry of the last render
    vChart.Render(vRaster, sgcUIRect(0, 0, 400, 400));

    // a point right of 12 o'clock: inside the first slice
    vRect := vChart.SeriesAreaRect(vPie);
    vX := (vRect.Left + vRect.Right) / 2 + 20;
    vY := (vRect.Top + vRect.Bottom) / 2 - 40;
    vHit := vChart.Interaction.HitTest(vX, vY);
    if vHit.Series = vPie then
      Writeln('slice ', vHit.SubIndex, ' ', vHit.Text, ': ',
        FormatFloat('0.#', vHit.Percent), '%');

    // a click: OnSeriesClick fires, then the pie explodes the slice
    vChart.Interaction.MouseDown(vX, vY, cmbLeft, []);
    vChart.Interaction.MouseUp(vX, vY, cmbLeft, []);
    Writeln('exploded: ',
      TsgcChartPieSlice(vPie.Slices[vHit.SubIndex]).Exploded);
  finally
    vPie.Free;
    vRaster.Free;
    vChart.Free;
  end;
end.
```

### Auto-scroll

A chart with a non-zero **TsgcChart.TimeWindow** normally keeps its horizontal axis showing the newest data. Zooming or panning the horizontal axes freezes that behaviour so the zoomed range stays on screen while new data keeps arriving; **Paused** reports True while this is in effect. There is no separate pause or resume method: **TsgcChart.Render** calls **CheckAutoScroll** on every render, and once **AutoScrollResumeDelay** milliseconds have passed with no interaction, the horizontal zoom is reset and the time window scrolls again; **AutoScrollResumeDelay** set to 0 disables the automatic resume, leaving **ResetZoom** as the only way back. No timer is involved, the check happens at render time only.

### Example: Feeding synthetic input and reading the hit

TsgcChartInteraction takes plain coordinates, so no VCL or FMX form is needed to exercise it, a console program can drive it directly once the chart has been rendered at least once (so **PlotRect** is known):

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster, sgcCharts_Interaction;

type
  THandler = class
    procedure OnCrosshair(Sender: TObject; const aHit: TsgcChartHitInfo);
    procedure OnClick(Sender: TObject; const aHit: TsgcChartHitInfo);
  end;

procedure THandler.OnCrosshair(Sender: TObject; const aHit: TsgcChartHitInfo);
begin
  Writeln('crosshair: seriesIndex=', aHit.SeriesIndex, ' index=', aHit.Index,
    ' x=', aHit.XValue: 0: 2, ' y=', aHit.YValue: 0: 2);
end;

procedure THandler.OnClick(Sender: TObject; const aHit: TsgcChartHitInfo);
begin
  if aHit.Series <> nil then
    Writeln('click: series=', TsgcChartSeries(aHit.Series).Name, ' index=',
      aHit.Index)
  else
    Writeln('click: no point near cursor');
end;

var
  vChart: TsgcChart;
  vSeries: TsgcChartSeries_Line;
  vRaster: TsgcUICanvas_Raster;
  vHandler: THandler;
  vHit: TsgcChartHitInfo;
  vAxisX, vAxisY: TsgcChartAxis;
  vClickX, vClickY: Double;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  vHandler := THandler.Create;
  try
    // TsgcChart already owns a bottom and a left axis, and Interaction
    // (created automatically, as vChart.Interaction)
    vSeries := TsgcChartSeries_Line.Create(nil);
    try
      vSeries.Name := 'Signal';
      vSeries.Chart := vChart;
      for i := 0 to 99 do
        vSeries.AddXY(i, Sin(i / 10) * 50 + 50);

      vChart.OnCrosshairMove := vHandler.OnCrosshair;
      vChart.OnSeriesClick := vHandler.OnClick;

      vRaster := TsgcUICanvas_Raster.Create(400, 300);
      try
        vChart.Scale := 1;
        vChart.Render(vRaster, sgcUIRect(0, 0, 400, 300));

        // hover: fires OnCrosshairMove through the handler above
        vChart.Interaction.MouseMove(200, 150);

        // HitTest reports the point nearest to a chart pixel position
        vHit := vChart.Interaction.HitTest(200, 150);
        Writeln('HitTest: seriesIndex=', vHit.SeriesIndex, ' index=',
          vHit.Index, ' x=', vHit.XValue: 0: 2, ' y=', vHit.YValue: 0: 2);

        // click exactly on that point: fires OnSeriesClick
        vAxisX := vSeries.XAxis;
        vAxisY := vSeries.YAxis;
        vClickX := vAxisX.ValueToPixel(vHit.XValue, vChart.PlotRect.Left,
          vChart.PlotRect.Right - vChart.PlotRect.Left);
        vClickY := vAxisY.ValueToPixel(vHit.YValue, vChart.PlotRect.Top,
          vChart.PlotRect.Bottom - vChart.PlotRect.Top);
        vChart.Interaction.MouseDown(vClickX, vClickY, cmbLeft, []);
        vChart.Interaction.MouseUp(vClickX, vClickY, cmbLeft, []);
      finally
        vRaster.Free;
      end;
    finally
      vSeries.Free;
    end;
  finally
    vHandler.Free;
    vChart.Free;
  end;
end.
```

This prints the crosshair hit, the equivalent **HitTest** result, and the series and index resolved by the click, for example:

```pascal
crosshair: seriesIndex=0 index=46 x=46.00 y=0.32
HitTest: seriesIndex=0 index=46 x=46.00 y=0.32
click: series=Signal index=46
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Paused: Boolean (read-only)` | `Boolean` | True while the auto-scroll is paused by a zoom or a pan. See Auto-scroll. |
| `Dragging: Boolean (read-only)` | `Boolean` | True while a box zoom, pan, splitter or drawing drag is in progress. |
| `DragMode: TsgcChartDragMode (read-only)` | `TsgcChartDragMode` | `cdmNone`, `cdmBox`, `cdmPan`, or, in the financial edition, `cdmSplitter` (a pane splitter is dragged, see Panes), `cdmDrawCreate` or `cdmDrawMove` (a drawing or one of its anchors is dragged), or `cdmRange` (the window of the range selector or one of its edges is dragged). |
| `Chart: TComponent (read-only)` | `TComponent` | The chart this interaction is attached to. |
| `FocusedSeries: Integer (read-only)` | `Integer` |  |
| `FocusedPoint: Integer (read-only)` | `Integer` |  |
| `Crosshair: Boolean` | `Boolean` | Paints the crosshair and axis readouts while hovering the plot. Default True. |
| `CrosshairColor: TsgcUIColor` | `TsgcUIColor` | 0 (the default) uses the theme colour. |
| `Tooltip: Boolean` | `Boolean` | Shows the tooltip of the nearest point while hovering. Default True. **TsgcChart.OnTooltipText** can change or hide the text, see Tooltip text. |
| `ZoomMode: TsgcChartZoomMode` | [TsgcChartZoomMode](./TsgcChartZoomMode.md) | `czmNone`, `czmX`, `czmY` or `czmXY`: which axes zoom and pan act on. Default `czmX`. |
| `WheelZoom: Boolean` | `Boolean` | The wheel zooms around the cursor; Shift + wheel pans horizontally instead. Default True. |
| `BoxZoom: Boolean` | `Boolean` | A left drag draws a rubber band and zooms to it. Default True. Ctrl + left drag always pans instead, and a right or middle drag pans regardless of this property. |
| `Pan: Boolean` | `Boolean` | Enables panning by drag. Default True. |
| `AutoScrollResumeDelay: Integer` | `Integer` | Milliseconds without interaction before a horizontal zoom is reset and a **TsgcChart.TimeWindow** scrolls again; 0 means never resume automatically. Default 3000. See Auto-scroll. |
| `SnapToPoint: Boolean` | `Boolean` | The crosshair jumps to the nearest point: nearest in X, then nearest in Y among the series at that X (else nearest in pixel distance when False). Default True. |
| `DrawingTool: TsgcChartDrawingTool` | [TsgcChartDrawingTool](./TsgcChartDrawingTool.md) | Financial edition only. `cdtNone` (the default) lets a left press select and drag an existing drawing; any other value (`cdtTrendLine`, `cdtHorizontalLine`, `cdtVerticalLine`, `cdtRectangle`, `cdtFibonacci`) makes the next left drag in the plot create a drawing of that kind (press = first anchor, release = second anchor), after which the property goes back to `cdtNone`. |

## Events

| Delphi | Type |
| --- | --- |
| `OnFocusChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure MouseMove(X, Y: Double);
procedure MouseDown(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
procedure MouseUp(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
procedure MouseWheel(X, Y: Double; aDelta: Integer; aShift: TsgcChartShiftState);
procedure MouseLeave;
procedure DoubleClick(X, Y: Double);
procedure Gesture(aKind: TsgcChartGestureKind; aCenterX, aCenterY, aFactorOrDX, aDY: Double);
procedure ResetZoom;
function DeleteSelectedDrawing: Boolean;
function HitTest(X, Y: Double): TsgcChartHitInfo;
function CheckAutoScroll: Boolean;
procedure DrawOverlay(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double; aInteractive: Boolean);
function MoveFocus(aSeriesDelta, aPointDelta: Integer): Boolean;
function SetFocusedPoint(aSeries, aPoint: Integer): Boolean;
procedure ClearFocus;
```

| Methods | Description |
| --- | --- |
| `MouseMove` | Feeds a pointer move, in chart pixels. Updates the crosshair, continues a drag in progress, or raises **TsgcChart.OnCrosshairMove** when idle over the plot. |
| `MouseDown` | Feeds a button press. **aButton** is `cmbLeft`, `cmbRight` or `cmbMiddle`; **aShift** is a set of `cskShift`, `cskCtrl`, `cskAlt`. Starts a box zoom, pan, splitter drag or drawing drag depending on the properties above. |
| `MouseUp` | Feeds a button release. Completes the drag started by **MouseDown**, or, when the pointer never moved past the drag threshold, resolves a click and raises **TsgcChart.OnSeriesClick**. |
| `MouseWheel` | Feeds a wheel notch. **aDelta** is 120 per notch, positive away from the user (zoom in). |
| `MouseLeave` | Feeds the pointer leaving the control, hiding the crosshair and tooltip. |
| `DoubleClick` | Feeds a double click, in chart pixels. Calls **ResetZoom**. |
| `Gesture` | Feeds a touch gesture. For `cgZoom`, **aFactorOrDX** is the pinch scale (greater than 1 zooms in) around **aCenterX, aCenterY**; for `cgPan`, **aFactorOrDX** and **aDY** are the finger movement in pixels. |
| `ResetZoom` | Resets the zoom of every axis and resumes the auto-scroll. |
| `DeleteSelectedDrawing` | Financial edition only. Removes the selected drawing of **TsgcChart.Drawings** unless it is Locked; a view calls it for the Delete key. True when a drawing was removed. |
| `HitTest` | What is under a chart pixel position after the last **TsgcChart.Render**, with no side effect. See HitTest and TsgcChartHitInfo. |
| `CheckAutoScroll` | Called by **TsgcChart.Render** before the ranges are calculated. Resets the horizontal zoom once **AutoScrollResumeDelay** has elapsed since the last interaction; True when it did. See Auto-scroll. |
| `DrawOverlay` | Called by **TsgcChart.Render** after the chart content. Paints the crosshair, tooltip and rubber band inside **aRect** of **aCanvas**. |

## Method details

### MouseMove

Feeds a pointer move, in chart pixels. Updates the crosshair, continues a drag in progress, or raises **TsgcChart.OnCrosshairMove** when idle over the plot.

```pascal
procedure MouseMove(X, Y: Double);
```

```cpp
void __fastcall MouseMove(double X, double Y);
```

### MouseDown

Feeds a button press. **aButton** is `cmbLeft`, `cmbRight` or `cmbMiddle`; **aShift** is a set of `cskShift`, `cskCtrl`, `cskAlt`. Starts a box zoom, pan, splitter drag or drawing drag depending on the properties above.

```pascal
procedure MouseDown(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
```

```cpp
void __fastcall MouseDown(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift);
```

### MouseUp

Feeds a button release. Completes the drag started by **MouseDown**, or, when the pointer never moved past the drag threshold, resolves a click and raises **TsgcChart.OnSeriesClick**.

```pascal
procedure MouseUp(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
```

```cpp
void __fastcall MouseUp(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift);
```

### MouseWheel

Feeds a wheel notch. **aDelta** is 120 per notch, positive away from the user (zoom in).

```pascal
procedure MouseWheel(X, Y: Double; aDelta: Integer; aShift: TsgcChartShiftState);
```

```cpp
void __fastcall MouseWheel(double X, double Y, int aDelta, TsgcChartShiftState aShift);
```

### MouseLeave

Feeds the pointer leaving the control, hiding the crosshair and tooltip.

```pascal
procedure MouseLeave;
```

```cpp
void __fastcall MouseLeave();
```

### DoubleClick

Feeds a double click, in chart pixels. Calls **ResetZoom**.

```pascal
procedure DoubleClick(X, Y: Double);
```

```cpp
void __fastcall DoubleClick(double X, double Y);
```

### Gesture

Feeds a touch gesture. For `cgZoom`, **aFactorOrDX** is the pinch scale (greater than 1 zooms in) around **aCenterX, aCenterY**; for `cgPan`, **aFactorOrDX** and **aDY** are the finger movement in pixels.

```pascal
procedure Gesture(aKind: TsgcChartGestureKind; aCenterX, aCenterY, aFactorOrDX, aDY: Double);
```

```cpp
void __fastcall Gesture(TsgcChartGestureKind aKind, double aCenterX, double aCenterY, double aFactorOrDX, double aDY);
```

### ResetZoom

Resets the zoom of every axis and resumes the auto-scroll.

```pascal
procedure ResetZoom;
```

```cpp
void __fastcall ResetZoom();
```

### DeleteSelectedDrawing

Financial edition only. Removes the selected drawing of **TsgcChart.Drawings** unless it is Locked; a view calls it for the Delete key. True when a drawing was removed.

```pascal
function DeleteSelectedDrawing: Boolean;
```

```cpp
bool __fastcall DeleteSelectedDrawing();
```

**Returns:** Boolean

### HitTest

What is under a chart pixel position after the last **TsgcChart.Render**, with no side effect. See HitTest and TsgcChartHitInfo.

```pascal
function HitTest(X, Y: Double): TsgcChartHitInfo;
```

```cpp
TsgcChartHitInfo __fastcall HitTest(double X, double Y);
```

**Returns:** TsgcChartHitInfo

### CheckAutoScroll

Called by **TsgcChart.Render** before the ranges are calculated. Resets the horizontal zoom once **AutoScrollResumeDelay** has elapsed since the last interaction; True when it did. See Auto-scroll.

```pascal
function CheckAutoScroll: Boolean;
```

```cpp
bool __fastcall CheckAutoScroll();
```

**Returns:** Boolean

### DrawOverlay

Called by **TsgcChart.Render** after the chart content. Paints the crosshair, tooltip and rubber band inside **aRect** of **aCanvas**.

```pascal
procedure DrawOverlay(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double; aInteractive: Boolean);
```

```cpp
void __fastcall DrawOverlay(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale, bool aInteractive);
```

