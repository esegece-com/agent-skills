# TsgcMapElevation

unit: sgcMaps_Elevation

Add `sgcMaps_Elevation` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Provider: TsgcMapElevationProvider` | [TsgcMapElevationProvider](../types/TsgcMapElevationProvider.md) | `__property TsgcMapElevationProvider Provider;` |
| `Dataset: string` | `string` | `__property UnicodeString Dataset;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnElevationResult: TsgcMapElevationResultEvent` | [TsgcMapElevationResultEvent](../types/TsgcMapElevationResultEvent.md) | `__property TsgcMapElevationResultEvent OnElevationResult;` |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |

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
function BuildRequests(const aPoints: array of TsgcMapCoord) : TArray<string>;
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

