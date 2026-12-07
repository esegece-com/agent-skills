# TsgcChartDataSource_DataSet

unit: sgcCharts_DataSource_DataSet

Add `sgcCharts_DataSource_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_DataSet

Loads chart data from the rows of a `TDataSet`. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Active**, **Throttle** and the before-append and data-changed events; it does not use the inherited **Mapping** property, since fields are named directly.

**XField**, **YField** and **OpenField** to **VolumeField** name the fields. An empty **XField** makes X the 0-based record index. A date/time field gives its `TDateTime` as X; a numeric field is converted by **Mapping.TimeFormat** (Unix seconds or milliseconds); a text field is parsed like CSV text. A row with a null X or Y gives no point, a row with a null open, high, low or close gives no candle, and a null volume is 0.

### Live updates

With **Live** set to True, opening the dataset reloads the chart (**Refresh**) and closing it clears the chart. A posted, deleted or inserted record, a filter change or any other dataset change reloads through the inherited **Throttle**: the first change reloads at once, and the following changes inside the Throttle window are coalesced into one reload when the window closes. From Delphi 2010 that reload runs in the main thread through `TThread.Queue`. Delphi 7 to 2009 reload at once on every change.

Field edits that are not posted yet are ignored, and nothing reloads while the dataset is in an edit state. Each reload reads every row, so its cost is O(n) in the number of records. Raise **Throttle** for a large dataset that changes often. **Live** does nothing at design time or while the form loads; the link is made in `Loaded`.

In .NET, **Live** subscribes to the `RowChanged`, `RowDeleted` and `TableCleared` events of the `DataTable` with the same throttled reload. **FollowCursor** and **OnRecordScroll** have no .NET counterpart, since a `DataTable` has no cursor. See .NET Differences from Delphi.

```pascal
// the chart follows a TClientDataSet shown in a TDBGrid
sgcChartDataSource_DataSet1.DataSet := ClientDataSet1;
sgcChartDataSource_DataSet1.XField := 'Day';
sgcChartDataSource_DataSet1.YField := 'Sales';
sgcChartDataSource_DataSet1.Throttle := 250;
sgcChartDataSource_DataSet1.FollowCursor := True;
sgcChartDataSource_DataSet1.Live := True;
```

### Example: Loading a buffer from a dataset

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_DataSet;
  vDataSet: TClientDataSet;
begin
  vBuffer := TsgcChartBuffer.Create(4096, cbmOverwrite);
  try
    vDataSet := TClientDataSet.Create(nil);
    try
      vDataSet.FieldDefs.Add('ts', ftFloat);
      vDataSet.FieldDefs.Add('price', ftFloat);
      vDataSet.CreateDataSet;
      vDataSet.Open;
      vDataSet.AppendRecord([1.0, 100.5]);
      vDataSet.AppendRecord([2.0, 101.25]);

      vSource := TsgcChartDataSource_DataSet.Create(nil);
      try
        vSource.Buffer := vBuffer;
        vSource.DataSet := vDataSet;
        vSource.XField := 'ts';
        vSource.YField := 'price';
        vSource.LoadFromDataSet;
      finally
        vSource.Free;
      end;
    finally
      vDataSet.Free;
    end;
  finally
    vBuffer.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The dataset rows are loaded from. |
| `XField: string` | `string` | `__property UnicodeString XField;` | Field holding X. Empty means the 0-based record index. |
| `YField: string` | `string` | `__property UnicodeString YField;` | Field holding Y. |
| `OpenField: string` | `string` | `__property UnicodeString OpenField;` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `HighField: string` | `string` | `__property UnicodeString HighField;` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `LowField: string` | `string` | `__property UnicodeString LowField;` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `CloseField: string` | `string` | `__property UnicodeString CloseField;` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `VolumeField: string` | `string` | `__property UnicodeString VolumeField;` | Field holding the volume. Optional; a null or unset field is 0. |
| `LabelField: string` | `string` | `__property UnicodeString LabelField;` | Item text field of a bound category series (pie, radar, funnel, treemap): each row calls **SetValue**(text, Y), and a row with a null or empty text writes no item. Without **LabelField** each row sets the item at its X (the record index when **XField** is empty). See Category series and heatmaps. |
| `ExtraFields: string` | `string` | `__property UnicodeString ExtraFields;` | Semicolon separated list of fields whose values fill the extra columns of **Buffer**, in order. A null or missing field gives NaN. The business series read these columns: Bubble `Size`, RangeArea `Low`, BoxPlot `Min;Q1;Q3;Max` (plus an optional fifth `Mean` field), Waterfall `Kind` (0 step, 1 subtotal, 2 total). |
| `Live: Boolean` | `Boolean` | `__property bool Live;` | Default False. True links the source to **DataSet** through a `TDataLink`, so the chart follows the dataset without code. See Live updates. |
| `FollowCursor: Boolean` | `Boolean` | `__property bool FollowCursor;` | Default False. Delphi only. With **Live**, every scroll of the dataset focuses the point loaded from the current record through **Chart.Interaction.SetFocusedPoint**, so a grid and a chart bound to the same dataset move together. The record is found by `RecNo`, so a dataset without `RecNo` support does not follow. |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |  |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |  |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |  |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnRecordScroll: TsgcChartRecordScrollEvent` | [TsgcChartRecordScrollEvent](../types/TsgcChartRecordScrollEvent.md) | `__property TsgcChartRecordScrollEvent OnRecordScroll;` | `TsgcChartRecordScrollEvent = procedure(Sender: TObject; aPointIndex: Integer) of object`. Delphi only. Fires on every scroll of a **Live** dataset with the point index of the current record, or -1 when the record gave no point. It fires whether **FollowCursor** is set or not. |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |  |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |  |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |  |

## Methods

Delphi

```pascal
procedure LoadFromDataSet;
procedure Refresh;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall LoadFromDataSet();
void __fastcall Refresh();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `LoadFromDataSet` | Appends every row of the open **DataSet**, with controls disabled and the current record restored afterwards, and sends one notification at the end. Does nothing when **DataSet** is nil or closed. |
| `Refresh` | Clears the buffers and calls **LoadFromDataSet** again. Does nothing when **DataSet** is nil or closed. |

## Method details

### LoadFromDataSet

Appends every row of the open **DataSet**, with controls disabled and the current record restored afterwards, and sends one notification at the end. Does nothing when **DataSet** is nil or closed.

```pascal
procedure LoadFromDataSet;
```

```cpp
void __fastcall LoadFromDataSet();
```

### Refresh

Clears the buffers and calls **LoadFromDataSet** again. Does nothing when **DataSet** is nil or closed.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

