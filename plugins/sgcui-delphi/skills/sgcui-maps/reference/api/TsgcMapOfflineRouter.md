# TsgcMapOfflineRouter

unit: sgcMaps_OfflineRouter

Add `sgcMaps_OfflineRouter` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_OfflineRouter

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

Calculates routes with no network connection, on a route graph file (**.sgcgraph**) built from OpenStreetMap data. Needs Delphi XE2 or later.

Build the graph once from an OpenStreetMap extract (.osm.pbf, or .osm XML) with **TsgcMapRouteGraphBuilder**, declared in the same unit, or with the RouteGraphBuilder tool in Tools\Maps. The router fills the same TsgcMapRoute class as TsgcMapDirections, so a route from either engine is drawn and inspected the same way. A route through several waypoints has one leg per pair of consecutive waypoints.

### Example: Offline route, and the offline engine of the route calculator

```pascal
procedure TForm1.btnOfflineRouteClick(Sender: TObject);
var
  vWaypoints: array [0 .. 1] of TsgcMapCoord;
  oRoute: TsgcMapRoute;
begin
  sgcMapOfflineRouter1.GraphFile := 'andorra.sgcgraph';
  sgcMapOfflineRouter1.Profile := morCar;
  sgcMapOfflineRouter1.Open;

  vWaypoints[0].Latitude := 42.5063; // Andorra la Vella
  vWaypoints[0].Longitude := 1.5218;
  vWaypoints[1].Latitude := 42.5347; // Encamp
  vWaypoints[1].Longitude := 1.5800;
  oRoute := TsgcMapRoute.Create;
  try
    if sgcMapOfflineRouter1.GetRoute(vWaypoints, oRoute) then
      sgcMapAddRouteToPolylines(oRoute, sgcVCLMap1.Polylines)
    else
      memoLog.Lines.Add('No route: ' + sgcMapOfflineRouter1.LastError);
  finally
    oRoute.Free;
  end;
end;

procedure TForm1.sgcMapRouteCalculator1CalculateRoute(Sender: TObject;
  const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute;
  var aHandled: Boolean);
begin
  // the offline router as the engine of the interactive route calculator
  aHandled := sgcMapOfflineRouter1.GetRoute(aWaypoints, aRoute);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` | Error of the last failed call. Read only. |
| `VertexCount: Integer (read-only)` | `Integer` | `__property int VertexCount /* read-only */;` | Size of the loaded graph. Read only. |
| `EdgeCount: Integer (read-only)` | `Integer` | `__property int EdgeCount /* read-only */;` | Size of the loaded graph. Read only. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the graph. |
| `GraphFile: string` | `string` | `__property UnicodeString GraphFile;` | The .sgcgraph file. |
| `Profile: TsgcMapOfflineRouterProfile` | [TsgcMapOfflineRouterProfile](../types/TsgcMapOfflineRouterProfile.md) | `__property TsgcMapOfflineRouterProfile Profile;` | morCar, morBike or morFoot. |

## Methods

Delphi

```pascal
procedure Open;
procedure Close;
function GetRoute(const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute): Boolean;
```

C++Builder

```cpp
void __fastcall Open();
void __fastcall Close();
bool __fastcall GetRoute(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High, TsgcMapRoute * aRoute);
```

| Methods | Description |
| --- | --- |
| `Open` | Loads or releases the graph. |
| `Close` | Loads or releases the graph. |
| `GetRoute` | Calculates the route. False when no route was found, with the reason in LastError. |

## Method details

### Open

Loads or releases the graph.

```pascal
procedure Open;
```

```cpp
void __fastcall Open();
```

### Close

Loads or releases the graph.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

### GetRoute

Calculates the route. False when no route was found, with the reason in LastError.

```pascal
function GetRoute(const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute): Boolean;
```

```cpp
bool __fastcall GetRoute(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High, TsgcMapRoute * aRoute);
```

