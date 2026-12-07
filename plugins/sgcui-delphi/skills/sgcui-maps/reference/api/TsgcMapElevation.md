# TsgcMapElevation

unit: sgcMaps_Elevation

Add `sgcMaps_Elevation` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Elevation

Returns the terrain elevation of a list of points, or of evenly spaced samples along a path, for example an elevation profile of a route. Long lists are split into batches automatically.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Points per request | Key |
| --- | --- | --- | --- |
| meOpenElevation | Open-Elevation | 200 | No |
| meOpenTopoData | OpenTopoData. The default. The public API is throttled to one request per second. | 100 | No |
| meGoogle | Google Elevation API | 256 | Yes |

### Results

Each result is a TsgcMapElevationResult with **Latitude**, **Longitude**, **Elevation** (meters above sea level), **HasElevation** (False when the provider has no data for the point) and **Distance** (meters from the first point, filled by GetElevationAlongPath).

### Example: Elevation profile

```pascal
procedure TForm1.btnElevationClick(Sender: TObject);
var
  vPath: array [0 .. 1] of TsgcMapCoord;
  oResults: TsgcMapElevationResults;
  i: Integer;
begin
  vPath[0].Latitude := 40.4168; // Madrid
  vPath[0].Longitude := -3.7038;
  vPath[1].Latitude := 40.7934; // Navacerrada pass
  vPath[1].Longitude := -4.0102;

  sgcMapElevation1.Provider := meOpenTopoData;
  sgcMapElevation1.Dataset := 'srtm90m';
  oResults := TsgcMapElevationResults.Create;
  try
    if not sgcMapElevation1.GetElevationAlongPath(vPath, 20, oResults) then
      memoLog.Lines.Add('Elevation failed: ' + sgcMapElevation1.LastError)
    else
      for i := 0 to oResults.Count - 1 do
        if oResults[i].HasElevation then
          memoLog.Lines.Add(Format('%.0f m along the path: %.0f m',
            [oResults[i].Distance, oResults[i].Elevation]));
  finally
    oResults.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Provider: TsgcMapElevationProvider` | [TsgcMapElevationProvider](../types/TsgcMapElevationProvider.md) | `__property TsgcMapElevationProvider Provider;` | The elevation service. |
| `Dataset: string` | `string` | `__property UnicodeString Dataset;` | OpenTopoData dataset: srtm90m, srtm30m, aster30m, eudem25m and others. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |  |
| `Language: string` | `string` | `__property UnicodeString Language;` |  |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |  |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |  |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnElevationResult: TsgcMapElevationResultEvent` | [TsgcMapElevationResultEvent](../types/TsgcMapElevationResultEvent.md) | `__property TsgcMapElevationResultEvent OnElevationResult;` | The results of an asynchronous request, in the main thread. The list is freed when the event returns. |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |  |

## Methods

Delphi

```pascal
function GetElevations(const aPoints: array of TsgcMapCoord; aResults: TsgcMapElevationResults): Boolean;
function GetElevationAlongPath(const aPoints: array of TsgcMapCoord; aSamples: Integer; aResults: TsgcMapElevationResults): Boolean;
procedure GetElevationsAsync(const aPoints: array of TsgcMapCoord);
procedure GetElevationAlongPathAsync(const aPoints: array of TsgcMapCoord; aSamples: Integer);
function BatchSize: Integer;
function BuildURL(const aPoints: array of TsgcMapCoord; aStart, aCount: Integer): string;
function BuildBody(const aPoints: array of TsgcMapCoord; aStart, aCount: Integer): string;
function BuildRequests(const aPoints: array of TsgcMapCoord): TArray<string>;
class function SamplePath(const aPoints: array of TsgcMapCoord; aSamples: Integer; out aDistances: TArray<Double>): TsgcMapCoordArray;
class procedure ParseResponse(aProvider: TsgcMapElevationProvider; const aJSON: string; aResults: TsgcMapElevationResults);
class procedure ParseOpenElevation(const aJSON: string; aResults: TsgcMapElevationResults);
class procedure ParseOpenTopoData(const aJSON: string; aResults: TsgcMapElevationResults);
class procedure ParseGoogle(const aJSON: string; aResults: TsgcMapElevationResults);
```

C++Builder

```cpp
bool __fastcall GetElevations(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, TsgcMapElevationResults * aResults);
bool __fastcall GetElevationAlongPath(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples, TsgcMapElevationResults * aResults);
void __fastcall GetElevationsAsync(const TsgcMapCoord *aPoints, const NativeInt aPoints_High);
void __fastcall GetElevationAlongPathAsync(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples);
int __fastcall BatchSize();
UnicodeString __fastcall BuildURL(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aStart, int aCount);
UnicodeString __fastcall BuildBody(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aStart, int aCount);
TArray<string> __fastcall BuildRequests(const TsgcMapCoord *aPoints, const NativeInt aPoints_High);
static TsgcMapCoordArray __fastcall SamplePath(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples, TArray<Double> &aDistances);
static void __fastcall ParseResponse(TsgcMapElevationProvider aProvider, const UnicodeString aJSON, TsgcMapElevationResults * aResults);
static void __fastcall ParseOpenElevation(const UnicodeString aJSON, TsgcMapElevationResults * aResults);
static void __fastcall ParseOpenTopoData(const UnicodeString aJSON, TsgcMapElevationResults * aResults);
static void __fastcall ParseGoogle(const UnicodeString aJSON, TsgcMapElevationResults * aResults);
```

| Methods | Description |
| --- | --- |
| `GetElevations` | One result per point, in the same order. |
| `GetElevationAlongPath` | aSamples points (at least 2, first and last included) evenly spaced by distance along the polyline aPoints. |
| `GetElevationsAsync` | Asynchronous versions. The results arrive in OnElevationResult. |
| `GetElevationAlongPathAsync` | Asynchronous versions. The results arrive in OnElevationResult. |
| `BatchSize` | Maximum points per request of the current provider. |
| `SamplePath` | Class function: the evenly spaced samples of a polyline and their distances from the first point. |

## Method details

### GetElevations

One result per point, in the same order.

```pascal
function GetElevations(const aPoints: array of TsgcMapCoord; aResults: TsgcMapElevationResults): Boolean;
```

```cpp
bool __fastcall GetElevations(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, TsgcMapElevationResults * aResults);
```

### GetElevationAlongPath

aSamples points (at least 2, first and last included) evenly spaced by distance along the polyline aPoints.

```pascal
function GetElevationAlongPath(const aPoints: array of TsgcMapCoord; aSamples: Integer; aResults: TsgcMapElevationResults): Boolean;
```

```cpp
bool __fastcall GetElevationAlongPath(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples, TsgcMapElevationResults * aResults);
```

### GetElevationsAsync

Asynchronous versions. The results arrive in OnElevationResult.

```pascal
procedure GetElevationsAsync(const aPoints: array of TsgcMapCoord);
```

```cpp
void __fastcall GetElevationsAsync(const TsgcMapCoord *aPoints, const NativeInt aPoints_High);
```

### GetElevationAlongPathAsync

Asynchronous versions. The results arrive in OnElevationResult.

```pascal
procedure GetElevationAlongPathAsync(const aPoints: array of TsgcMapCoord; aSamples: Integer);
```

```cpp
void __fastcall GetElevationAlongPathAsync(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples);
```

### BatchSize

Maximum points per request of the current provider.

```pascal
function BatchSize: Integer;
```

```cpp
int __fastcall BatchSize();
```

### SamplePath

Class function: the evenly spaced samples of a polyline and their distances from the first point.

```pascal
class function SamplePath(const aPoints: array of TsgcMapCoord; aSamples: Integer; out aDistances: TArray<Double>): TsgcMapCoordArray;
```

```cpp
static TsgcMapCoordArray __fastcall SamplePath(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aSamples, TArray<Double> &aDistances);
```

