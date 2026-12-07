# TsgcChartDrawing

kind: class
unit: sgcCharts_Drawing

## Overview

**Unit:** sgcCharts_Drawing

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

**TsgcChart.Drawings** holds **TsgcChartDrawing** items, trend lines, horizontal and vertical lines, rectangles and Fibonacci retracements, anchored on data values (**X1**, **Y1**, **X2**, **Y2**) of the axes named by **AxisX** and **AxisY**, so a drawing follows zoom, pan and live data instead of staying at a fixed pixel position. **TsgcChart.RenderContent** paints the drawings after the series and the axes, clipped to the pane of their vertical axis. Alongside the drawings, a series carries its own price markers, **TsgcChartSeries.LastValueMarker** and **TsgcChartSeries.BidAskBand**, both `TPersistent` and both documented on this page.

### TsgcChartDrawing method

| Method | Returns | Description |
| --- | --- | --- |
| SetAnchors(const aX1, aY1, aX2, aY2: Double) |  | Sets all four anchors with a single change notification, instead of one per property. |

### TsgcChartDrawings (TsgcChart.Drawings)

**TsgcChartDrawings** is the `TOwnedCollection` behind **TsgcChart.Drawings**.

| Member | Returns | Description |
| --- | --- | --- |
| Add | TsgcChartDrawing | Appends a drawing. |
| AnchorPixels(aIndex: Integer; out aX1, aY1, aX2, aY2: Double; out aPlot: TsgcUIRect) | Boolean | Anchors of the drawing at aIndex, in chart pixels, as of the last **Render**; also returns the pane rectangle the drawing was painted in. |
| PixelToValue(aIndex: Integer; X, Y: Double; out aX, aY: Double) | Boolean | Data values of the chart pixel X, Y on the axes of the drawing at aIndex, as of the last **Render**. |
| HitTest(X, Y: Double; out aHandle: Integer) | Integer | Index of the drawing under X, Y (chart pixels), topmost first, -1 when none. aHandle is the anchor under the point, 0 or 1, or -1 for a hit on the body. |
| HitTestPart(X, Y: Double; out aPart: TsgcChartDrawingPart) | Integer | Index of the drawing under X, Y (chart pixels) after the last render, topmost first, -1 when none. aPart is `cdpCancel` for the cancel box, `cdpLabel` for the label box or the axis tag, else `cdpLine` (the result of **HitTest**). |
| DeleteSelected | Boolean | Removes **Selected** unless it is **Locked**; True when it was removed. |
| Draw(aCanvas: TsgcUICanvas; aScale: Double) |  | Paints every visible drawing. Called by **TsgcChart.RenderContent**. |
| DrawSelection(aCanvas: TsgcUICanvas; aScale: Double) |  | Paints the handles of **Selected**, part of the interaction overlay. |
| SaveToJSON | string | An object with a "drawings" array, one object per drawing: "kind" (trendline, hline, vline, rectangle or fibonacci), "x1", "y1", "x2", "y2", "axisX", "axisY", "color" (ARGB as an unsigned number), "lineWidth", "dash" (solid, dash or dot), "visible" and "locked", plus "key" (string), "text" (string), "textPosition" ("left" or "right", default "right"), "showAxisLabel" (boolean), "cancelButton" (boolean) and "snapStep" (number, 0 = off). Members that are missing load with their defaults, so older files load unchanged. Numbers use '.' regardless of locale and keep every digit of the double. |
| LoadFromJSON(const aJSON: string) |  | Replaces the drawings (a root array is accepted too); an item of an unknown kind is skipped, and malformed JSON raises **EsgcChartJSONError**. It clears the drawings first, so it fires one **OnDrawingRemoved** per drawing it replaces, as **Clear** does. |
| BeginUpdate, EndUpdate |  | Hold the drawing notifications of the chart until the outermost **EndUpdate**, see Drawing notifications below. |
| Clear |  | Removes every drawing. Fires one **OnDrawingRemoved** per drawing, from the last index down to 0, after the whole clear. |
| Selected | Integer (property) | Index of the selected drawing, -1 when none. |

### Interactive drawing and selection

**TsgcChartInteraction.DrawingTool** creates a drawing with the mouse: press sets the first anchor, drag the second, release finishes it (**OnDrawingCreated**) and the tool returns to `cdtNone`. With no tool active, a click selects the drawing under the pointer (**Drawings.Selected**), a drag on its body moves it, a drag on a handle moves that one anchor, and **TsgcChartInteraction.DeleteSelectedDrawing**, bound to the Delete key in the VCL and FMX views, removes it through **DeleteSelected**. See TsgcChartInteraction for the mouse and keyboard wiring; code with no view calls **Add**, **HitTest** and **Selected** directly instead.

### Drawing notifications

These events of **TsgcChart** tell the application when the drawings change, by code or by the user, so it can keep its own objects (orders, alerts, saved layouts) in step with the chart. Sender is the chart. Do not assign **Drawings.OnChange**: the chart uses it to repaint.

| Event | Parameters | Description |
| --- | --- | --- |
| OnDrawingAdded | Sender: TObject; aIndex: Integer | A drawing was added to **Drawings**, by code or with **Interaction.DrawingTool** (at the press that starts it). aIndex is its current index. |
| OnDrawingRemoved | Sender: TObject; aIndex: Integer; const aKey: string | A drawing was removed: **Delete**, **Clear**, **LoadFromJSON**, the Delete key or a cancelled creation. aIndex is the index it had, aKey its **Key**. |
| OnDrawingChanged | Sender: TObject; aIndex: Integer | A property of the drawing changed, by code or by the user. A drag fires it once per move. A change of **Key** does not fire it. |
| OnDrawingCreated | Sender: TObject; aIndex: Integer | A drawing made with **Interaction.DrawingTool** is complete: released after the drag to its second anchor, or after placing the one anchor of a horizontal or vertical line. Not fired for a click that creates no two point drawing, nor for a creation cancelled with Escape or **CancelDrawingDrag**. |
| OnDrawingContextMenu | Sender: TObject; aIndex: Integer; aPart: TsgcChartDrawingPart; X, Y: Double; var aHandled: Boolean | A right click over drawing aIndex in the VCL or FMX view, with X, Y in the coordinates of the view control. Set aHandled to True to suppress the **PopupMenu** of the view (and the **OnContextPopup** of a VCL view), for example to show a menu of your own for the drawing. |

Outside an update each add, remove or property change fires at once. **Drawings.Add** fires **OnDrawingAdded** while the drawing still has the default properties, so add drawings between **Drawings.BeginUpdate** and **Drawings.EndUpdate** to get one **OnDrawingAdded** with the properties already set.

Between **BeginUpdate** and **EndUpdate** the notifications are held and fire at the outermost **EndUpdate**, in this order:

- One **OnDrawingRemoved** per drawing removed, in the order of removal, with the index it had when it was removed.
- One **OnDrawingAdded** per drawing added, with its current index. No **OnDrawingChanged** fires for it in that update.
- One **OnDrawingChanged** per other drawing changed, with its current index, however many of its properties changed.

A drawing added and removed in the same update fires nothing. **Clear**, and **LoadFromJSON** because it clears first, fires one **OnDrawingRemoved** per drawing, from the last index down to 0, after the whole clear. Nothing fires while the chart is loaded from a stream or destroyed.

The index of a drawing shifts when a drawing before it is removed, its **Key** does not change. Keep the **Key** to find a drawing again, and use the aKey of **OnDrawingRemoved**, because the drawing is gone when the event fires.

### TsgcChartLastValueMarker

A dashed line across the pane at the last value of a series, with a label box for that value over the vertical axis, on its plot side.

| Property | Type | Description |
| --- | --- | --- |
| Visible | Boolean | Default False. |
| Color | TsgcUIColor | 0 (the default) means the series colour; for a candle series, the up or down colour of the last candle. |

### TsgcChartBidAskBand

Bid and Ask, set by code, drawn as a light band between the two prices, a line at each and a label box for each over the vertical axis.

| Property | Type | Description |
| --- | --- | --- |
| Visible | Boolean | Default False. |
| Bid, Ask | Double | Set together with **SetPrices** to raise one change notification. |
| BidColor, AskColor | TsgcUIColor | Default to a green (bid) and a red (ask) accent colour. |

**SetPrices(const aBid, aAsk: Double)** sets both prices with one notification, instead of two.

Both markers, like the drawings, are painted for an X/Y series (its last Y) and for a candle series (its last close); a series shows either, both, or neither, independently of the other series on the same chart.

### Example: A trend line, the last value marker and a bid/ask band

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Financial,
  sgcCharts_Drawing, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vPrice: TsgcChartSeries_Candlestick;
  vTrend: TsgcChartDrawing;
  vAxisBottom, vAxisLeft: TsgcChartAxis;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
  vClose, vOpen: Double;
  vJSON: string;
  vHandle, vHit: Integer;
  vX1, vY1, vX2, vY2: Double;
  vPlot: TsgcUIRect;
begin
  vChart := TsgcChart.Create(nil);
  try
    { TsgcChart already carries two default axes ('X' and 'Y'); adding named
      ones and keeping a reference to each avoids indexing into Axes, whose
      order includes those defaults }
    vAxisBottom := vChart.Axes.Add;
    vAxisBottom.Name := 'bottom';
    vAxisBottom.Position := capBottom;

    vAxisLeft := vChart.Axes.Add;
    vAxisLeft.Name := 'left';
    vAxisLeft.Position := capLeft;

    vPrice := TsgcChartSeries_Candlestick.Create(nil);
    try
      vPrice.Chart := vChart;
      vPrice.AxisX := 'bottom';
      vPrice.AxisY := 'left';

      vClose := 100;
      for i := 0 to 79 do
      begin
        vOpen := vClose;
        vClose := vOpen + Sin(i / 6) * 2 + (Random - 0.5);
        vPrice.AddOHLC(i, vOpen, Max(vOpen, vClose) + 1,
          Min(vOpen, vClose) - 1, vClose, 1000 + Random(500));
      end;

      vPrice.LastValueMarker.Visible := True;
      vPrice.BidAskBand.Visible := True;
      vPrice.BidAskBand.SetPrices(vClose - 0.5, vClose + 0.5);

      vTrend := vChart.Drawings.Add;
      vTrend.Kind := cdkTrendLine;
      vTrend.AxisX := 'bottom';
      vTrend.AxisY := 'left';
      vTrend.SetAnchors(10, 95, 70, 105);

      vRaster := TsgcUICanvas_Raster.Create(800, 400);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 400));

        Writeln('drawings: ', vChart.Drawings.Count);
        if vChart.Drawings.AnchorPixels(0, vX1, vY1, vX2, vY2, vPlot) then
        begin
          vHit := vChart.Drawings.HitTest(vX1, vY1, vHandle);
          Writeln('hit test at anchor 1: drawing=', vHit, ' handle=', vHandle);
        end;

        vJSON := vChart.Drawings.SaveToJSON;
        Writeln('JSON length: ', Length(vJSON));
        vChart.Drawings.LoadFromJSON(vJSON);
        Writeln('drawings after reload: ', vChart.Drawings.Count);

        vChart.Drawings.Selected := 0;
        Writeln('deleted: ', vChart.Drawings.DeleteSelected);
        Writeln('drawings after delete: ', vChart.Drawings.Count);

        vRaster.SaveToPNGFile('drawing.png');
      finally
        vRaster.Free;
      end;
    finally
      vPrice.Free;
    end;
  finally
    vChart.Free;
  end;
end;
```

### Example: An order line

Units: sgcCharts_Chart and sgcCharts_Drawing. `AmendOrder` and `CancelOrder` stand for the calls of the application to its exchange.

```pascal
type
  TOrderLinesSample = class
  private
    FChart: TsgcChart;
    function AmendOrder(const aKey: string; aPrice: Double): Boolean;
    procedure CancelOrder(const aKey: string);
    procedure OnDragEnd(Sender: TObject; aIndex: Integer;
      aOldX, aOldY, aNewX, aNewY: Double; var aAccept: Boolean);
    procedure OnLineClick(Sender: TObject; aIndex: Integer;
      aPart: TsgcChartDrawingPart);
  public
    procedure AddOrderLine(aChart: TsgcChart; const aKey: string;
      aPrice: Double);
  end;

procedure TOrderLinesSample.AddOrderLine(aChart: TsgcChart;
  const aKey: string; aPrice: Double);
var
  oLine: TsgcChartDrawing;
begin
  FChart := aChart;
  oLine := FChart.Drawings.Add;
  oLine.Kind := cdkHorizontalLine;
  oLine.Key := aKey;
  oLine.Text := 'Buy 0.25 BTC';
  oLine.TextPosition := ctpRight;
  oLine.Color := $FF1BAF7A;
  oLine.ShowAxisLabel := True;
  oLine.CancelButton := True;
  oLine.SnapStep := 0.5;
  oLine.SetAnchors(0, aPrice, 0, aPrice);
  FChart.OnDrawingDragEnd := OnDragEnd;
  FChart.OnDrawingClick := OnLineClick;
end;

procedure TOrderLinesSample.OnDragEnd(Sender: TObject; aIndex: Integer;
  aOldX, aOldY, aNewX, aNewY: Double; var aAccept: Boolean);
begin
  // aAccept = False puts the line back at aOldY
  aAccept := AmendOrder(FChart.Drawings[aIndex].Key, aNewY);
end;

procedure TOrderLinesSample.OnLineClick(Sender: TObject; aIndex: Integer;
  aPart: TsgcChartDrawingPart);
begin
  if aPart = cdpCancel then
    CancelOrder(FChart.Drawings[aIndex].Key);
end;
```

### Example: Drawing notifications

Units: Classes, SysUtils, sgcCharts_Chart and sgcCharts_Drawing. The two levels are added in one update, so each one fires a single **OnDrawingAdded** with its Key and Text already set.

```pascal
type
  TDrawingSync = class
  private
    FChart: TsgcChart;
    FLog: TStrings;
    procedure OnAdded(Sender: TObject; aIndex: Integer);
    procedure OnRemoved(Sender: TObject; aIndex: Integer; const aKey: string);
    procedure OnChanged(Sender: TObject; aIndex: Integer);
    procedure OnCreated(Sender: TObject; aIndex: Integer);
    procedure OnContextMenu(Sender: TObject; aIndex: Integer;
      aPart: TsgcChartDrawingPart; X, Y: Double; var aHandled: Boolean);
  public
    constructor Create(aChart: TsgcChart; aLog: TStrings);
    procedure AddLevels(aSupport, aResistance: Double);
  end;

constructor TDrawingSync.Create(aChart: TsgcChart; aLog: TStrings);
begin
  inherited Create;
  FChart := aChart;
  FLog := aLog;
  FChart.OnDrawingAdded := OnAdded;
  FChart.OnDrawingRemoved := OnRemoved;
  FChart.OnDrawingChanged := OnChanged;
  FChart.OnDrawingCreated := OnCreated;
  FChart.OnDrawingContextMenu := OnContextMenu;
end;

procedure TDrawingSync.AddLevels(aSupport, aResistance: Double);
var
  oLine: TsgcChartDrawing;
begin
  // the notifications fire at EndUpdate, with the properties set
  FChart.Drawings.BeginUpdate;
  try
    oLine := FChart.Drawings.Add;
    oLine.Kind := cdkHorizontalLine;
    oLine.Key := 'support';
    oLine.Text := 'Support';
    oLine.SetAnchors(0, aSupport, 0, aSupport);
    oLine := FChart.Drawings.Add;
    oLine.Kind := cdkHorizontalLine;
    oLine.Key := 'resistance';
    oLine.Text := 'Resistance';
    oLine.SetAnchors(0, aResistance, 0, aResistance);
  finally
    FChart.Drawings.EndUpdate;
  end;
end;

procedure TDrawingSync.OnAdded(Sender: TObject; aIndex: Integer);
begin
  FLog.Add('added ' + FChart.Drawings[aIndex].Key);
end;

procedure TDrawingSync.OnRemoved(Sender: TObject; aIndex: Integer;
  const aKey: string);
begin
  // the drawing is gone: aKey identifies it, aIndex is the index it had
  FLog.Add('removed ' + aKey);
end;

procedure TDrawingSync.OnChanged(Sender: TObject; aIndex: Integer);
begin
  // a drag fires it once per move
  FLog.Add('changed ' + FChart.Drawings[aIndex].Key + ' ' +
    FloatToStr(FChart.Drawings[aIndex].Y1));
end;

procedure TDrawingSync.OnCreated(Sender: TObject; aIndex: Integer);
begin
  // drawn by the user with Interaction.DrawingTool
  FChart.Drawings[aIndex].Key := 'user-' + IntToStr(aIndex);
  FChart.Drawings[aIndex].Text := 'Mine';
end;

procedure TDrawingSync.OnContextMenu(Sender: TObject; aIndex: Integer;
  aPart: TsgcChartDrawingPart; X, Y: Double; var aHandled: Boolean);
begin
  // no popup menu over a locked drawing
  aHandled := FChart.Drawings[aIndex].Locked;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Kind: TsgcChartDrawingKind` | [TsgcChartDrawingKind](./TsgcChartDrawingKind.md) | `cdkTrendLine` (the segment between the two anchors), `cdkHorizontalLine` (a line across the pane at Y1), `cdkVerticalLine` (a line across the pane at X1), `cdkRectangle` (the box of the two anchors, outline plus a light fill) or `cdkFibonacci` (the retracement levels between X1 and X2). Default `cdkTrendLine`. |
| `X1: Double` | `Double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `Y1: Double` | `Double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `X2: Double` | `Double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `Y2: Double` | `Double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `AxisX: string` | `string` | Empty means the first bottom axis, the same convention as a series. |
| `AxisY: string` | `string` | Empty means the first left axis; the drawing is painted in the pane of this axis. See Panes. |
| `Color: TsgcUIColor` | `TsgcUIColor` | 0 (the default) means the first palette colour of the chart. |
| `LineWidth: Double` | `Double` | Device pixels at scale 1. Default 1.5. |
| `Dash: TsgcChartDrawingDash` | [TsgcChartDrawingDash](./TsgcChartDrawingDash.md) | `cddSolid`, `cddDash` or `cddDot`. Default `cddSolid`. |
| `Visible: Boolean` | `Boolean` | Default True. |
| `Locked: Boolean` | `Boolean` | A locked drawing can still be selected and clicked (**OnDrawingClick**), but not moved or deleted interactively. Default False. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetAnchors(const aX1, aY1, aX2, aY2: Double);
```

| Methods | Description |
| --- | --- |
| `SetAnchors` | Sets all four anchors with a single change notification, instead of one per property. |

## Method details

### SetAnchors

Sets all four anchors with a single change notification, instead of one per property.

```pascal
procedure SetAnchors(const aX1, aY1, aX2, aY2: Double);
```

```cpp
void __fastcall SetAnchors(const double aX1, const double aY1, const double aX2, const double aY2);
```

