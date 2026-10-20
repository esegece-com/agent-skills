# TsgcMapDirections

unit: sgcMaps_Directions

Add `sgcMaps_Directions` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Provider: TsgcMapDirectionsProvider` | [TsgcMapDirectionsProvider](../types/TsgcMapDirectionsProvider.md) | `__property TsgcMapDirectionsProvider Provider;` |
| `OSRMURL: string` | `string` | `__property UnicodeString OSRMURL;` |
| `TravelMode: TsgcMapTravelMode` | [TsgcMapTravelMode](../types/TsgcMapTravelMode.md) | `__property TsgcMapTravelMode TravelMode;` |
| `Alternatives: Boolean` | `Boolean` | `__property bool Alternatives;` |
| `AvoidTolls: Boolean` | `Boolean` | `__property bool AvoidTolls;` |
| `AvoidHighways: Boolean` | `Boolean` | `__property bool AvoidHighways;` |
| `AvoidFerries: Boolean` | `Boolean` | `__property bool AvoidFerries;` |
| `OptimizeWaypoints: Boolean` | `Boolean` | `__property bool OptimizeWaypoints;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `Referer: string` | `string` | `__property UnicodeString Referer;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnRouteResult: TsgcMapRouteResultEvent` | [TsgcMapRouteResultEvent](../types/TsgcMapRouteResultEvent.md) | `__property TsgcMapRouteResultEvent OnRouteResult;` |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](../types/TsgcMapServiceErrorEvent.md) | `__property TsgcMapServiceErrorEvent OnError;` |

## Methods

Delphi

```pascal
class function IsTravelModeSupported(aProvider: TsgcMapDirectionsProvider; aMode: TsgcMapTravelMode): Boolean;
function ValidateRequest(const aWaypoints: array of TsgcMapCoord): string;
function GetRoute(const aWaypoints: array of TsgcMapCoord; aRoutes: TsgcMapRoutes): Boolean;
procedure GetRouteAsync(const aWaypoints: array of TsgcMapCoord);
function BuildURL(const aWaypoints: array of TsgcMapCoord): string;
function BuildBody(const aWaypoints: array of TsgcMapCoord): string;
function BuildHeaders: TArray<string>;
class procedure ParseResponse(aProvider: TsgcMapDirectionsProvider; const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseOSRM(const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseOpenRouteService(const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseGoogleRoutes(const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseHere(const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseAzure(const aJSON: string; aRoutes: TsgcMapRoutes);
class procedure ParseGeoApify(const aJSON: string; aRoutes: TsgcMapRoutes);
```

C++Builder

```cpp
static bool __fastcall IsTravelModeSupported(TsgcMapDirectionsProvider aProvider, TsgcMapTravelMode aMode);
UnicodeString __fastcall ValidateRequest(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
bool __fastcall GetRoute(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High, TsgcMapRoutes * aRoutes);
void __fastcall GetRouteAsync(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
UnicodeString __fastcall BuildURL(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
UnicodeString __fastcall BuildBody(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
TArray<string> __fastcall BuildHeaders();
static void __fastcall ParseResponse(TsgcMapDirectionsProvider aProvider, const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseOSRM(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseOpenRouteService(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseGoogleRoutes(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseHere(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseAzure(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
static void __fastcall ParseGeoApify(const UnicodeString aJSON, TsgcMapRoutes * aRoutes);
```

