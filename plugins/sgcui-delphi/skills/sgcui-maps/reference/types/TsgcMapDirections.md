# TsgcMapDirections

kind: class
unit: sgcMaps_Directions

## Properties

| Delphi | Type |
| --- | --- |
| `Provider: TsgcMapDirectionsProvider` | [TsgcMapDirectionsProvider](./TsgcMapDirectionsProvider.md) |
| `OSRMURL: string` | `string` |
| `TravelMode: TsgcMapTravelMode` | [TsgcMapTravelMode](./TsgcMapTravelMode.md) |
| `Alternatives: Boolean` | `Boolean` |
| `AvoidTolls: Boolean` | `Boolean` |
| `AvoidHighways: Boolean` | `Boolean` |
| `AvoidFerries: Boolean` | `Boolean` |
| `OptimizeWaypoints: Boolean` | `Boolean` |
| `LastError: string (read-only)` | `string` |
| `ApiKey: string` | `string` |
| `Language: string` | `string` |
| `Timeout: Integer` | `Integer` |
| `UserAgent: string` | `string` |
| `Referer: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnRouteResult: TsgcMapRouteResultEvent` | [TsgcMapRouteResultEvent](./TsgcMapRouteResultEvent.md) |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](./TsgcMapServiceErrorEvent.md) |

## Methods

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

