# TsgcMapDirections

kind: class
unit: sgcMaps_Directions

## Overview

**Unit:** sgcMaps_Directions

Calculates a route through two or more waypoints with an online routing service. Distances are in meters and durations in seconds.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mdpOSRM | OSRM. The default OSRMURL is the public demo server of the OSRM project, which allows light use only and serves the car profile only. Use your own osrm-routed for production and for walking and cycling. | No |
| mdpOpenRouteService | OpenRouteService Directions | Yes |
| mdpGoogleRoutes | Google Routes API | Yes |
| mdpHere | HERE Routing | Yes |
| mdpAzure | Azure Maps Route | Yes |
| mdpMapBox | Mapbox Directions | Yes |
| mdpGeoApify | Geoapify Routing | Yes |

Every provider returns the turn by turn instructions in **Language**, except OSRM, which returns none: for OSRM the component builds short English instructions.

### Route results

| Class | Members |
| --- | --- |
| TsgcMapRoutes | Count and Items[Index] (default property) of TsgcMapRoute. |
| TsgcMapRoute | Distance, Duration, Summary, the geometry (Points, PointCount, GetPoints), the legs (Legs, LegCount) and the bounding box (BoundsNorth, BoundsSouth, BoundsEast, BoundsWest, CalcBounds). |
| TsgcMapRouteLeg | The part of the route between two consecutive waypoints: Distance, Duration, Summary, Steps and StepCount. |
| TsgcMapRouteStep | One maneuver: Instruction, Maneuver, StreetName, Distance, Duration, Latitude, Longitude and PointIndex (its position in the route geometry). |

**sgcMapAddRouteToPolylines**(aRoute, aPolylines, aColor, aWidth) adds a polyline with the geometry of a route to a map and returns it.

### Example: Calculating a route

```pascal
procedure TForm1.btnRouteClick(Sender: TObject);
var
  vWaypoints: array [0 .. 1] of TsgcMapCoord;
  oRoutes: TsgcMapRoutes;
  oLine: TsgcMapPolyline;
  i, j: Integer;
begin
  vWaypoints[0].Latitude := 40.4168;
  vWaypoints[0].Longitude := -3.7038;
  vWaypoints[1].Latitude := 40.4530;
  vWaypoints[1].Longitude := -3.6883;

  sgcMapDirections1.Provider := mdpOSRM;
  sgcMapDirections1.TravelMode := mtmDriving;
  oRoutes := TsgcMapRoutes.Create;
  try
    if sgcMapDirections1.GetRoute(vWaypoints, oRoutes) then
    begin
      oLine := sgcMapAddRouteToPolylines(oRoutes[0], sgcVCLMap1.Polylines);
      sgcVCLMap1.FitToPolyline(oLine);
      memoLog.Lines.Add(Format('%.1f km, %.0f min',
        [oRoutes[0].Distance / 1000, oRoutes[0].Duration / 60]));
      for i := 0 to oRoutes[0].LegCount - 1 do
        for j := 0 to oRoutes[0].Legs[i].StepCount - 1 do
          memoLog.Lines.Add(oRoutes[0].Legs[i].Steps[j].Instruction);
    end
    else
      memoLog.Lines.Add('Route failed: ' + sgcMapDirections1.LastError);
  finally
    oRoutes.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Provider: TsgcMapDirectionsProvider` | [TsgcMapDirectionsProvider](./TsgcMapDirectionsProvider.md) | The routing service. |
| `OSRMURL: string` | `string` | Base URL of the OSRM server. |
| `TravelMode: TsgcMapTravelMode` | [TsgcMapTravelMode](./TsgcMapTravelMode.md) | mtmDriving, mtmWalking, mtmCycling or mtmTruck. IsTravelModeSupported tells which modes a provider accepts. |
| `Alternatives: Boolean` | `Boolean` | Requests alternative routes. |
| `AvoidTolls: Boolean` | `Boolean` | Route restrictions, for the providers that support them. |
| `AvoidHighways: Boolean` | `Boolean` | Route restrictions, for the providers that support them. |
| `AvoidFerries: Boolean` | `Boolean` | Route restrictions, for the providers that support them. |
| `OptimizeWaypoints: Boolean` | `Boolean` | Lets the provider reorder the intermediate waypoints. |
| `LastError: string (read-only)` | `string` |  |
| `ApiKey: string` | `string` |  |
| `Language: string` | `string` |  |
| `Timeout: Integer` | `Integer` |  |
| `UserAgent: string` | `string` |  |
| `Referer: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnRouteResult: TsgcMapRouteResultEvent` | [TsgcMapRouteResultEvent](./TsgcMapRouteResultEvent.md) | The routes of an asynchronous request, in the main thread. The list is freed when the event returns. |
| `OnError: TsgcMapServiceErrorEvent` | [TsgcMapServiceErrorEvent](./TsgcMapServiceErrorEvent.md) |  |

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

| Methods | Description |
| --- | --- |
| `IsTravelModeSupported` | Class function: whether a provider supports a travel mode. |
| `ValidateRequest` | An empty string when the request can be sent, otherwise the reason it cannot. |
| `GetRoute` | Calculates the route. True when at least one route was found; index 0 is the main route. |
| `GetRouteAsync` | Asynchronous GetRoute. The routes arrive in OnRouteResult. |

## Method details

### IsTravelModeSupported

Class function: whether a provider supports a travel mode.

```pascal
class function IsTravelModeSupported(aProvider: TsgcMapDirectionsProvider; aMode: TsgcMapTravelMode): Boolean;
```

```cpp
static bool __fastcall IsTravelModeSupported(TsgcMapDirectionsProvider aProvider, TsgcMapTravelMode aMode);
```

### ValidateRequest

An empty string when the request can be sent, otherwise the reason it cannot.

```pascal
function ValidateRequest(const aWaypoints: array of TsgcMapCoord): string;
```

```cpp
UnicodeString __fastcall ValidateRequest(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
```

### GetRoute

Calculates the route. True when at least one route was found; index 0 is the main route.

```pascal
function GetRoute(const aWaypoints: array of TsgcMapCoord; aRoutes: TsgcMapRoutes): Boolean;
```

```cpp
bool __fastcall GetRoute(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High, TsgcMapRoutes * aRoutes);
```

### GetRouteAsync

Asynchronous GetRoute. The routes arrive in OnRouteResult.

```pascal
procedure GetRouteAsync(const aWaypoints: array of TsgcMapCoord);
```

```cpp
void __fastcall GetRouteAsync(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High);
```

