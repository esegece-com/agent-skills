# TsgcChartBuffer

kind: class
unit: sgcCharts_Buffer

## Overview

**Unit:** sgcCharts_Buffer

Ring buffers for chart series. **TsgcChartBuffer** keeps X/Y points, **TsgcChartOHLCBuffer** keeps X, Open, High, Low, Close and Volume. X is a `Double` (a `TDateTime` is stored as a `Double`). Append is O(1). In `cbmOverwrite` mode a full buffer drops its oldest point on the next append, in `cbmGrow` mode the capacity doubles.

Every public method takes the buffer's lock, so a feed thread can append while the render thread reads. The render thread should call **Snapshot** or **SnapshotRange**, which copy the data into a caller-owned record under the lock and release it at once, and then decimate and draw from that copy; see Decimation.

X is expected to be monotonic non-decreasing. Append maintains the **Monotonic** flag: it turns False as soon as a point arrives with an X lower than the previous one, and only **Clear** resets it. When **Monotonic** is True, **SnapshotRange** finds the visible range by binary search and adds the nearest point outside each edge, so lines leaving the plot are drawn. When it is False, **SnapshotRange** falls back to a linear scan that copies only the points inside the range, and the decimation functions return the data undecimated.

### TsgcChartBuffer

| Member | Description |
| --- | --- |
| Create(aCapacity: Integer = 1024; aMode: TsgcChartBufferMode = cbmOverwrite) | Constructor. |
| Append(const aX, aY: Double) | Appends one point. |
| AppendBatch(const aX, aY: array of Double) | Appends several points in one locked call. |
| First(out aX, aY: Double): Boolean | Oldest point. False when the buffer is empty. |
| Last(out aX, aY: Double): Boolean | Newest point. False when the buffer is empty. |
| Snapshot(var aSnap: TsgcChartBufferSnapshot) | Copies every point into `aSnap`. The arrays are reused between calls and can be longer than `aSnap.Count`. |
| SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartBufferSnapshot) | Copies the points visible in [aXMin, aXMax], plus the edge points described above when **Monotonic**. |
| X[aIndex], Y[aIndex]: Double | Logical order: 0 is the oldest point, `Count - 1` the newest. |

### TsgcChartOHLCBuffer

| Member | Description |
| --- | --- |
| Create(aCapacity: Integer = 1024; aMode: TsgcChartBufferMode = cbmOverwrite) | Constructor. |
| Append(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0) | Appends one candle. |
| AppendBatch(const aX, aOpen, aHigh, aLow, aClose, aVolume: array of Double) | Appends several candles in one locked call. `aVolume` can be empty, the volume is then 0. |
| First / Last(out aX, aOpen, aHigh, aLow, aClose, aVolume: Double): Boolean | Oldest / newest candle. False when the buffer is empty. |
| UpdateLast(const aX, aOpen, aHigh, aLow, aClose, aVolume: Double): Boolean | Replaces the values of the newest candle when its X equals `aX`, for a live candle that is still forming. Returns False and changes nothing when the buffer is empty or the newest candle has another X. |
| Snapshot(var aSnap: TsgcChartOHLCSnapshot) | Copies every candle into `aSnap`. |
| SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartOHLCSnapshot) | Copies the candles visible in [aXMin, aXMax]. |
| X[aIndex], Open[aIndex], High[aIndex], Low[aIndex], Close[aIndex], Volume[aIndex]: Double | Logical order: 0 is the oldest candle, `Count - 1` the newest. |

### Example: Appending and taking a snapshot

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSnap: TsgcChartBufferSnapshot;
  i: Integer;
begin
  vBuffer := TsgcChartBuffer.Create(1024, cbmOverwrite);
  try
    for i := 0 to 999 do
      vBuffer.Append(i, Sin(i / 20) * 50);

    vBuffer.Snapshot(vSnap);
    Writeln(Format('points: %d  first x: %g  last x: %g',
      [vSnap.Count, vSnap.X[0], vSnap.X[vSnap.Count - 1]]));
  finally
    vBuffer.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `X[aIndex: Integer]: Double (read-only)` | `Double` | Logical order: 0 is the oldest point, `Count - 1` the newest. |
| `Y[aIndex: Integer]: Double (read-only)` | `Double` | Logical order: 0 is the oldest point, `Count - 1` the newest. |
| `Extra[aColumn, aIndex: Integer]: Double (read-only)` | `Double` |  |
| `ExtraCount: Integer (read-only)` | `Integer` |  |
| `Gaps: Boolean (read-only)` | `Boolean` | True once a point with a NaN Y (a gap) has been appended. Only **Clear** resets it. While it is False, decimation and drawing take the usual path and never look for gaps. |
| `Capacity: Integer` | `Integer` | Current capacity in points or candles. Growing it reallocates; shrinking it below **Count** discards the oldest data. |
| `Count: Integer (read-only)` | `Integer` | Number of points or candles currently held. |
| `Mode: TsgcChartBufferMode` | [TsgcChartBufferMode](./TsgcChartBufferMode.md) | `cbmOverwrite` (drop the oldest point when full) or `cbmGrow` (double the capacity when full). |
| `Monotonic: Boolean (read-only)` | `Boolean` | True while every appended X has been >= the previous X. See above. |

## Methods

```pascal
procedure Append(const aX, aY: Double);
procedure AppendValues(const aX, aY: Double; const aExtra: array of Double);
procedure AppendBatch(const aX, aY: array of Double);
function First(out aX, aY: Double): Boolean;
function Last(out aX, aY: Double): Boolean;
procedure Snapshot(var aSnap: TsgcChartBufferSnapshot);
procedure SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartBufferSnapshot);
constructor CreateColumns(aColumns, aCapacity: Integer; aMode: TsgcChartBufferMode);
procedure Lock;
procedure Unlock;
procedure Clear;
```

| Methods | Description |
| --- | --- |
| `Append` | Appends one point. |
| `AppendBatch` | Appends several points in one locked call. |
| `First` | Oldest point. False when the buffer is empty. |
| `Last` | Newest point. False when the buffer is empty. |
| `Snapshot` | Copies every point into `aSnap`. The arrays are reused between calls and can be longer than `aSnap.Count`. |
| `SnapshotRange` | Copies the points visible in [aXMin, aXMax], plus the edge points described above when **Monotonic**. |
| `Lock` | Takes or releases the buffer's own lock, for a caller that needs more than one call to be atomic. |
| `Unlock` | Takes or releases the buffer's own lock, for a caller that needs more than one call to be atomic. |
| `Clear` | Empties the buffer, resets **Monotonic** to True and **Gaps** to False. |

## Method details

### Append

Appends one point.

```pascal
procedure Append(const aX, aY: Double);
```

```cpp
void __fastcall Append(const double aX, const double aY);
```

### AppendBatch

Appends several points in one locked call.

```pascal
procedure AppendBatch(const aX, aY: array of Double);
```

```cpp
void __fastcall AppendBatch(const double *aX, const NativeInt aX_High, const double *aY, const NativeInt aY_High);
```

### First

Oldest point. False when the buffer is empty.

```pascal
function First(out aX, aY: Double): Boolean;
```

```cpp
bool __fastcall First(double &aX, double &aY);
```

### Last

Newest point. False when the buffer is empty.

```pascal
function Last(out aX, aY: Double): Boolean;
```

```cpp
bool __fastcall Last(double &aX, double &aY);
```

### Snapshot

Copies every point into `aSnap`. The arrays are reused between calls and can be longer than `aSnap.Count`.

```pascal
procedure Snapshot(var aSnap: TsgcChartBufferSnapshot);
```

```cpp
void __fastcall Snapshot(TsgcChartBufferSnapshot &aSnap);
```

### SnapshotRange

Copies the points visible in [aXMin, aXMax], plus the edge points described above when **Monotonic**.

```pascal
procedure SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartBufferSnapshot);
```

```cpp
void __fastcall SnapshotRange(const double aXMin, const double aXMax, TsgcChartBufferSnapshot &aSnap);
```

### Lock

Takes or releases the buffer's own lock, for a caller that needs more than one call to be atomic.

```pascal
procedure Lock;
```

```cpp
void __fastcall Lock();
```

### Unlock

Takes or releases the buffer's own lock, for a caller that needs more than one call to be atomic.

```pascal
procedure Unlock;
```

```cpp
void __fastcall Unlock();
```

### Clear

Empties the buffer, resets **Monotonic** to True and **Gaps** to False.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

