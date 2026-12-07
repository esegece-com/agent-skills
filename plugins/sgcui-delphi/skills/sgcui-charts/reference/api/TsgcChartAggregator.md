# TsgcChartAggregator

unit: sgcCharts_Aggregator

Add `sgcCharts_Aggregator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Aggregator

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

**TsgcChartAggregator** is a `TComponent` that builds the candles of **Series**, a candlestick or OHLC series, from a stream of trades: call **AddTrade(aTime, aPrice, aQty)** for every trade, aTime a UTC `TDateTime`. Every candle covers one **Interval** bucket and its X is the start of that bucket (the open time, the same convention as a Binance kline). A trade in the bucket of the candle being formed updates its high, low, close and volume in place; a trade in a later bucket seals that candle and appends a new one opened at the start of its own bucket, with **FillGaps** optionally inserting a flat candle for every empty bucket in between; a trade older than the forming candle is ignored and counted in **DroppedCount**. The first trade after creation, or after **Reset**, continues the newest candle of **Series** when that candle falls in the same bucket (history already loaded before the live trades start), and is dropped when the newest candle belongs to a later bucket.

Buckets are computed on whole milliseconds, aligned on UTC: seconds, minutes and hours align on the clock, days at 00:00, weeks on Monday 00:00 and months on the first day of the calendar month. **SessionAlign** shifts every boundary by a number of minutes, for sessions that do not start at 00:00 UTC.

### Feeding the aggregator

Binance trades are aggregated by a TsgcChartDataSource_Binance in four steps: drop a candlestick or OHLC series on the chart (a TsgcChartSeries_Volume in its own pane can show the volume of the candles); assign that series to **Series** and choose **Interval**; set the data source's `Stream` to `cbsTrade`; assign the aggregator to its `Aggregator` property. Every trade then reaches **AddTrade** with its time, price and quantity, so the candles carry the traded volume, and the trades are not plotted as a line. Any other feed calls **AddTrade** itself, from whichever thread produces the trades, as long as it is the thread **Series** is otherwise updated from.

### Example: Aggregating trades into one minute candles

```pascal
uses
  SysUtils, DateUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Financial,
  sgcCharts_Aggregator, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vPrice: TsgcChartSeries_Candlestick;
  vAggregator: TsgcChartAggregator;
  vAxisBottom, vAxisLeft: TsgcChartAxis;
  vRaster: TsgcUICanvas_Raster;
  vBase: TDateTime;
begin
  vChart := TsgcChart.Create(nil);
  try
    { TsgcChart already carries two default axes ('X' and 'Y'); adding named
      ones and keeping a reference to each avoids indexing into Axes, whose
      order includes those defaults }
    vAxisBottom := vChart.Axes.Add;
    vAxisBottom.Name := 'bottom';
    vAxisBottom.Position := capBottom;
    vAxisBottom.AxisType := catDateTime;

    vAxisLeft := vChart.Axes.Add;
    vAxisLeft.Name := 'left';
    vAxisLeft.Position := capLeft;

    vPrice := TsgcChartSeries_Candlestick.Create(nil);
    vAggregator := TsgcChartAggregator.Create(nil);
    try
      vPrice.Chart := vChart;
      vPrice.AxisX := 'bottom';
      vPrice.AxisY := 'left';

      vAggregator.Series := vPrice;
      vAggregator.Interval := cai1m;
      vAggregator.FillGaps := True;

      vBase := EncodeDateTime(2026, 9, 28, 9, 0, 0, 0);
      vAggregator.AddTrade(vBase, 100, 1);
      vAggregator.AddTrade(vBase + 10 / SecsPerDay, 100.5, 2);
      vAggregator.AddTrade(vBase + 40 / SecsPerDay, 99.8, 1);
      // two minutes after the base trade: seals the forming candle and,
      // with FillGaps, inserts the flat candle for the empty minute between
      vAggregator.AddTrade(vBase + 2 * 60 / SecsPerDay, 101, 3);
      // older than the forming candle: dropped, counted in DroppedCount
      vAggregator.AddTrade(vBase, 90, 1);

      Writeln('bucket start of the base trade: ',
        DateTimeToStr(vAggregator.BucketStart(vBase)));
      Writeln('candles built: ', vPrice.OHLCBuffer.Count);
      Writeln('dropped trades: ', vAggregator.DroppedCount);

      vRaster := TsgcUICanvas_Raster.Create(800, 400);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 400));
        vRaster.SaveToPNGFile('aggregator.png');
      finally
        vRaster.Free;
      end;
    finally
      vAggregator.Free;
      vPrice.Free;
    end;
  finally
    vChart.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DroppedCount: Integer (read-only)` | `Integer` | `__property int DroppedCount /* read-only */;` | Number of trades ignored because they were older than the bucket of the forming candle. |
| `Series: TsgcChartSeries_OHLCBase` | [TsgcChartSeries_OHLCBase](../types/TsgcChartSeries_OHLCBase.md) | `__property TsgcChartSeries_OHLCBase * Series;` | The candle series that receives the candles. Changing it, or the series being freed, forgets the forming candle the same way **Reset** does. |
| `Interval: TsgcChartAggregatorInterval` | [TsgcChartAggregatorInterval](../types/TsgcChartAggregatorInterval.md) | `__property TsgcChartAggregatorInterval Interval;` | Bucket size: `cai1s`, `cai5s`, `cai15s`, `cai30s`, `cai1m`, `cai3m`, `cai5m`, `cai15m`, `cai30m`, `cai1h`, `cai2h`, `cai4h`, `cai6h`, `cai12h`, `cai1d`, `cai1w` or `cai1Month`. Default `cai1m`. Changing it forgets the forming candle. |
| `SessionAlign: Integer` | `Integer` | `__property int SessionAlign;` | Minutes added to every UTC boundary, 0 (the default) meaning plain UTC boundaries. Changing it forgets the forming candle. |
| `FillGaps: Boolean` | `Boolean` | `__property bool FillGaps;` | Inserts a flat candle (open = high = low = close = the previous close, volume 0) for every empty bucket between two trades. Default False. |

## Methods

Delphi

```pascal
procedure AddTrade(aTime: TDateTime; aPrice, aQty: Double);
procedure Reset;
function BucketStart(aTime: TDateTime): TDateTime;
```

C++Builder

```cpp
void __fastcall AddTrade(System::TDateTime aTime, double aPrice, double aQty);
void __fastcall Reset();
System::TDateTime __fastcall BucketStart(System::TDateTime aTime);
```

| Methods | Description |
| --- | --- |
| `AddTrade` | Feeds one trade. Updates **Series** the same way **AddOHLC** and **UpdateLastOHLC** would, so it must be called from the same thread those are called from. |
| `Reset` | Forgets the forming candle and clears **DroppedCount**. **Series** itself is not changed. |
| `BucketStart` | Start of the bucket aTime falls in, honouring **Interval** and **SessionAlign**. |

## Method details

### AddTrade

Feeds one trade. Updates **Series** the same way **AddOHLC** and **UpdateLastOHLC** would, so it must be called from the same thread those are called from.

```pascal
procedure AddTrade(aTime: TDateTime; aPrice, aQty: Double);
```

```cpp
void __fastcall AddTrade(System::TDateTime aTime, double aPrice, double aQty);
```

### Reset

Forgets the forming candle and clears **DroppedCount**. **Series** itself is not changed.

```pascal
procedure Reset;
```

```cpp
void __fastcall Reset();
```

### BucketStart

Start of the bucket aTime falls in, honouring **Interval** and **SessionAlign**.

```pascal
function BucketStart(aTime: TDateTime): TDateTime;
```

```cpp
System::TDateTime __fastcall BucketStart(System::TDateTime aTime);
```

**Returns:** TDateTime

