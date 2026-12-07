# TsgcChartDataSource_Manual

unit: sgcCharts_DataSource

Add `sgcCharts_DataSource` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource

The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle**, **BeginUpdate**/**EndUpdate**, **Clear** and the before-append and data-changed events. It adds no new properties, only the three methods an application calls directly when it already has the values in hand and does not need **Mapping** to find them in a record.

### Example: Appending points from code

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_Manual;
  i: Integer;
begin
  vBuffer := TsgcChartBuffer.Create(1024, cbmOverwrite);
  try
    vSource := TsgcChartDataSource_Manual.Create(nil);
    try
      vSource.Buffer := vBuffer;
      for i := 0 to 99 do
        vSource.AppendValue(i, Sin(i / 10) * 100);
    finally
      vSource.Free;
    end;
  finally
    vBuffer.Free;
  end;
end;
```

### Example: Feeding a pie and a heatmap

```pascal
uses
  SysUtils,
  sgcCharts_Chart, sgcCharts_DataSource, sgcCharts_Series_Category,
  sgcCharts_Series_Pie, sgcCharts_Series_Heatmap;

var
  vPie: TsgcChartSeries_Pie;
  vHeat: TsgcChartSeries_Heatmap;
  vPieSource, vHeatSource: TsgcChartDataSource_Manual;
  i: Integer;
begin
  vPie := TsgcChartSeries_Pie.Create(nil);
  vHeat := TsgcChartSeries_Heatmap.Create(nil);
  vPieSource := TsgcChartDataSource_Manual.Create(nil);
  vHeatSource := TsgcChartDataSource_Manual.Create(nil);
  try
    // a category series: AppendCategory writes the value of a text
    vPieSource.Series := vPie;
    vPieSource.AppendCategory('Chrome', 64);
    vPieSource.AppendCategory('Safari', 19);
    vPieSource.AppendCategory('Chrome', 66); // replaces 64
    // JSON records: Mapping.LabelPath names the item text
    vPieSource.Mapping.LabelPath := 'browser';
    vPieSource.Mapping.YPath := 'share';
    vPieSource.AppendJSON('[{"browser":"Edge","share":5},' +
      '{"browser":"Firefox","share":3}]');
    for i := 0 to vPie.ItemCount - 1 do
      Writeln(vPie.Slices[i].Text, ' = ', FormatFloat('0', vPie.Slices[i].Value));

    // a heatmap: AppendLine adds one line with its key
    vHeatSource.Series := vHeat;
    vHeatSource.AppendLine(0, [1, 2, 3]);
    vHeatSource.AppendLine(1, [4, 5, 6]);
    Writeln('line 1, cell 2 = ', FormatFloat('0', vHeat.Cells[1, 2]));
  finally
    vHeatSource.Free;
    vPieSource.Free;
    vHeat.Free;
    vPie.Free;
  end;
end.
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |

## Methods

Delphi

```pascal
function AppendValue(const aX, aY: Double): Boolean;
function AppendOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0): Boolean;
function AppendJSON(const aJSON: string): Boolean;
function AppendCategory(const aText: string; aValue: Double): Boolean;
function AppendLine(aKey: Double; const aValues: array of Double): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
bool __fastcall AppendValue(const double aX, const double aY);
bool __fastcall AppendOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
bool __fastcall AppendJSON(const UnicodeString aJSON);
bool __fastcall AppendCategory(const UnicodeString aText, double aValue);
bool __fastcall AppendLine(double aKey, const double *aValues, const NativeInt aValues_High);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `AppendValue` | Appends one point to **Buffer**. False when the data source is inactive, **Buffer** is nil, or **OnBeforeAppend** rejected the point. |
| `AppendOHLC` | Appends one candle to **OHLCBuffer**. False when the data source is inactive, **OHLCBuffer** is nil, or **OnBeforeAppendOHLC** rejected the candle. |
| `AppendJSON` | Reads a JSON object, or an array of objects or arrays, through **Mapping**, the same way TsgcChartDataSource_JSON reads a document. Returns False on malformed JSON; it never raises for it. |
| `AppendCategory` | Writes the value of **aText** in the bound category series (an upsert; X of **OnBeforeAppend** is the item index). False when the data source is inactive, no category series is bound, or **OnBeforeAppend** rejected it. |
| `AppendLine` | Appends one line at **aKey** to the bound heatmap. False when the data source is inactive or no heatmap is bound. |

## Method details

### AppendValue

Appends one point to **Buffer**. False when the data source is inactive, **Buffer** is nil, or **OnBeforeAppend** rejected the point.

```pascal
function AppendValue(const aX, aY: Double): Boolean;
```

```cpp
bool __fastcall AppendValue(const double aX, const double aY);
```

**Returns:** Boolean

### AppendOHLC

Appends one candle to **OHLCBuffer**. False when the data source is inactive, **OHLCBuffer** is nil, or **OnBeforeAppendOHLC** rejected the candle.

```pascal
function AppendOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0): Boolean;
```

```cpp
bool __fastcall AppendOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
```

**Returns:** Boolean

### AppendJSON

Reads a JSON object, or an array of objects or arrays, through **Mapping**, the same way TsgcChartDataSource_JSON reads a document. Returns False on malformed JSON; it never raises for it.

```pascal
function AppendJSON(const aJSON: string): Boolean;
```

```cpp
bool __fastcall AppendJSON(const UnicodeString aJSON);
```

**Returns:** Boolean

### AppendCategory

Writes the value of **aText** in the bound category series (an upsert; X of **OnBeforeAppend** is the item index). False when the data source is inactive, no category series is bound, or **OnBeforeAppend** rejected it.

```pascal
function AppendCategory(const aText: string; aValue: Double): Boolean;
```

```cpp
bool __fastcall AppendCategory(const UnicodeString aText, double aValue);
```

**Returns:** Boolean

### AppendLine

Appends one line at **aKey** to the bound heatmap. False when the data source is inactive or no heatmap is bound.

```pascal
function AppendLine(aKey: Double; const aValues: array of Double): Boolean;
```

```cpp
bool __fastcall AppendLine(double aKey, const double *aValues, const NativeInt aValues_High);
```

**Returns:** Boolean

