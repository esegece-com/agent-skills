# TsgcChartDrawing

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AxisX { get; set; }` | `string` | Empty means the first bottom axis, the same convention as a series. |
| `string AxisY { get; set; }` | `string` | Empty means the first left axis; the drawing is painted in the pane of this axis. See Panes. |
| `TsgcChartDrawings Collection { get; }` | [TsgcChartDrawings](TsgcChartDrawings.md) | |
| `uint Color { get; set; }` | `uint` | 0 (the default) means the first palette colour of the chart. |
| `TsgcChartDrawingDash Dash { get; set; }` | `TsgcChartDrawingDash` | `cddSolid`, `cddDash` or `cddDot`. Default `cddSolid`. |
| `string DisplayName { get; }` | `string` | |
| `int Index { get; }` | `int` | |
| `TsgcChartDrawingKind Kind { get; set; }` | `TsgcChartDrawingKind` | `cdkTrendLine` (the segment between the two anchors), `cdkHorizontalLine` (a line across the pane at Y1), `cdkVerticalLine` (a line across the pane at X1), `cdkRectangle` (the box of the two anchors, outline plus a light fill) or `cdkFibonacci` (the retracement levels between X1 and X2). Default `cdkTrendLine`. |
| `double LineWidth { get; set; }` | `double` | Device pixels at scale 1. Default 1.5. |
| `bool Locked { get; set; }` | `bool` | A locked drawing can still be selected and clicked (**OnDrawingClick**), but not moved or deleted interactively. Default False. |
| `bool Visible { get; set; }` | `bool` | Default True. |
| `double X1 { get; set; }` | `double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `double X2 { get; set; }` | `double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `double Y1 { get; set; }` | `double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |
| `double Y2 { get; set; }` | `double` | Anchors, as data values of **AxisX** (X) and **AxisY** (Y). For `cdkFibonacci`, 0% sits at Y2 and 100% at Y1 (drag from the start of the swing to its end); the levels span the whole pane width when X1 equals X2. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void SetAnchors(double aX1, double aY1, double aX2, double aY2)` | `void` | Sets all four anchors with a single change notification, instead of one per property. |

