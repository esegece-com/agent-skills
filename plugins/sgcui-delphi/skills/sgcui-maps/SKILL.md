---
name: sgcui-maps
description: Use for the eSeGeCe sgcMaps components in Delphi or C++Builder: map control, geocoding, directions, places, elevation and time zone services, route calculation, offline routing and geocoding, and the geo index builder.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcMaps

sgcMaps is a native map control for VCL and FireMonkey. It draws raster and
vector tiles from online providers, from your own tile server, from OGC
services or from files on disk, and it puts markers, lines, polygons and
heatmaps on top. The service components add geocoding, routing, places,
elevation and time zones, online or fully offline.

## When to use this skill

- Show a map with markers, routes and shapes in a Delphi or C++Builder form
- Pick a tile provider (OpenStreetMap, Esri, CARTO, MapTiler, Thunderforest,
  Stadia) or a custom URL template, with a disk cache
- Add WMS or WMTS layers from GeoServer, MapServer, QGIS Server or ArcGIS
- Read MBTiles, PMTiles (local or over HTTP range requests) and vector tiles
- Work with no network: tile folders, offline geocoding and offline routing
- Geocode an address, reverse geocode a click, calculate a route
- Import ESRI shapefiles, read and write WKT, GeoJSON, GPX and KML

To embed the map in a dashboard tile, load `sgcui-dashboard`. To put a map
image into a report or a PDF, the map has `ExportToPDF` and `SaveToPNG`; for
the report itself load `sgcui-reports`.

## Install and uses clause

The sgcUI installer adds the Maps packages and puts `sgcUI\Source` on the
library path. The control unit is `sgcMaps_VCL` (VCL) or `sgcMaps_FMX`
(FireMonkey). The layer, marker and shape types live in `sgcMaps_Classes`:

```pascal
uses
  sgcMaps_Classes, sgcMaps_Providers, sgcMaps_VCL;
```

Each service is in its own unit: `sgcMaps_Geocoding`, `sgcMaps_Directions`,
`sgcMaps_RouteCalculator`, `sgcMaps_OfflineRouter`, `sgcMaps_OfflineGeocoder`,
`sgcMaps_Shapefile`, `sgcMaps_WKT`. Every API page states its `unit:`.

## Before you start, ask the developer

1. **Which tiles, and under which terms?** tile.openstreetmap.org allows
   interactive viewing only, no bulk download. MapTiler, Thunderforest and
   Stadia need an API key. A production app usually wants a commercial
   provider or its own tile server.
2. **Online or offline?** Offline tiles, PMTiles, MBTiles, the tile
   downloader, the offline geocoder and the offline router are the offline
   pack, which the Community edition does not include.
3. **Which Delphi version?** Tile download needs Delphi 2009 or later. From
   2009 to XE7 it uses Indy and https needs the OpenSSL 1.0.2 DLLs, from XE8
   it uses THTTPClient and needs no DLL. MBTiles needs XE7 (FireDAC SQLite),
   PMTiles XE2. Delphi 7 shows folder tiles only.
4. **VCL or FireMonkey?** `TsgcVCLMap` and `TsgcFMXMap` share the API.
5. **Which geocoding or routing provider?** The defaults (Nominatim, OSRM
   demo server) need no key but have strict usage limits.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLMap` / `TsgcFMXMap` | The map view: layers, markers, shapes, events |
| `TsgcMapGeocoder` | Address to coordinates and back, several providers |
| `TsgcMapDirections` | Online routes (OSRM, OpenRouteService, Google, HERE, Azure, Mapbox, Geoapify) |
| `TsgcMapRouteCalculator` | Waypoint markers plus the route line, recalculated on drag |
| `TsgcMapPlaces` | Place search and suggestions as you type |
| `TsgcMapElevation`, `TsgcMapTimeZone` | Elevation and time zone of a point |
| `TsgcMapLocation` | Device location, with follow modes |
| `TsgcMapOfflineGeocoder`, `TsgcMapGeoIndexBuilder` | Geocoding from a local index built from GeoNames |
| `TsgcMapOfflineRouter` | Routing on a graph built from an .osm.pbf extract |

`TsgcMapShapefile`, `TsgcMapWKT`, `TsgcMapTileDownloader` and the tile source
classes are plain classes: create them with `Create` and free them yourself.

## Quickstart, VCL

```pascal
procedure TForm1.FormCreateMap(Sender: TObject);
var
  oLayer: TsgcMapLayer;
begin
  FMap := TsgcVCLMap.Create(Self);
  FMap.Parent := Self;
  FMap.Align := alClient;

  // base layer from a built-in provider
  oLayer := FMap.Layers.Add;
  oLayer.Name := 'OpenStreetMap';
  oLayer.Provider := mtpOpenStreetMap;
  sgcMapApplyProvider(oLayer); // TileSourceType, URLTemplate, MaxZoom, Attribution
  oLayer.CacheFolder := ExtractFilePath(ParamStr(0)) + 'cache\osm';

  FMap.SetCenter(41.3874, 2.1686);
  FMap.Zoom := 12;
  FMap.Options.ShowZoomControls := True;
  FMap.AddMarker(41.4036, 2.1744, 'Sagrada Familia', 'Warehouse A');
  FMap.OnMapClick := MapClick;
  FMap.OnTileError := MapTileError;
end;

procedure TForm1.MapClick(Sender: TObject; aLat, aLon: Double);
begin
  FMap.AddMarker(aLat, aLon, Format('%.5f, %.5f', [aLat, aLon]));
end;

procedure TForm1.MapTileError(Sender: TObject; aLayer: TsgcMapLayer;
  aZoom, aX, aY: Integer; const aError: string);
begin
  // once per failing tile; a 404 is not an error, only a missing tile
  Caption := Format('%s %d/%d/%d: %s', [aLayer.Name, aZoom, aX, aY, aError]);
end;
```

FireMonkey is the same with `TsgcFMXMap` from `sgcMaps_FMX` and
`Align := TAlignLayout.Client`.

## Layers: WMS, WMTS, PMTiles and offline files

`TileSourceType` of a layer picks the source: `mtsHTTP`, `mtsFolder`,
`mtsMBTiles`, `mtsVectorHTTP`, `mtsVectorMBTiles`, `mtsWMS`, `mtsWMTS`,
`mtsPMTiles`, `mtsVectorPMTiles`. Folder, MBTiles and PMTiles read
`TileSourcePath`, the others `URLTemplate`. The first visible base layer is
drawn, then every visible overlay (`IsBaseLayer := False`) in order.

```pascal
oLayer := FMap.Layers.Add;
oLayer.Name := 'Land use';
oLayer.TileSourceType := mtsWMS;
oLayer.URLTemplate := 'https://maps.example.com/geoserver/wms';
oLayer.WMS.Layers := 'landuse,rivers'; // required
oLayer.WMS.Version := mwv130;
oLayer.WMS.Transparent := True;
oLayer.IsBaseLayer := False; // an overlay over the base layer
oLayer.Opacity := 0.7;
FMap.Options.ShowLayerSwitcher := True;

oLayer := FMap.Layers.Add;
oLayer.Name := 'Streets';
oLayer.TileSourceType := mtsVectorPMTiles;
// a local file or an http(s) URL read with range requests
oLayer.TileSourcePath := 'https://data.example.com/tiles/region.pmtiles';
oLayer.VectorStyleFile := ''; // built-in style
```

WMTS uses `TileSourceType := mtsWMTS` and the `WMTS` options (`LayerName`,
`TileMatrixSet`, `RequestEncoding`, `ResourceURL`). `TsgcMapWMSCapabilities`
and `TsgcMapWMTSCapabilities` read a GetCapabilities document and have
`ApplyToLayer` to configure a layer from it.

## Geocoding and routing

The `Async` methods run on a thread and raise their result events on the main
thread. The route calculator places the waypoint markers and draws the route
polyline into the collections you give it:

```pascal
FGeocoder := TsgcMapGeocoder.Create(Self);
FGeocoder.Provider := mgpNominatim;
FGeocoder.UserAgent := 'MyCompanyApp/1.0'; // Nominatim requires one
FGeocoder.MaxResults := 1;
FGeocoder.OnGeocodeResult := GeocodeResult;
FGeocoder.OnError := ServiceError;

FDirections := TsgcMapDirections.Create(Self);
FDirections.Provider := mdpOSRM;
FDirections.TravelMode := mtmDriving;
FDirections.UserAgent := 'MyCompanyApp/1.0';

// the calculator owns the waypoint markers and the route polyline
FCalculator := TsgcMapRouteCalculator.Create(Self);
FCalculator.Markers := FMap.Markers;
FCalculator.Polylines := FMap.Polylines;
FCalculator.Directions := FDirections;
FCalculator.OnRouteCalculated := RouteCalculated;
FCalculator.OnError := ServiceError;

FGeocoder.GeocodeAsync('Plaza Mayor, Madrid');

procedure TForm1.GeocodeResult(Sender: TObject;
  aResults: TsgcMapGeocodingResults);
begin
  // main thread; aResults is freed after the event returns
  if aResults.Count > 0 then
  begin
    FMap.SetCenter(aResults[0].Latitude, aResults[0].Longitude);
    FCalculator.AddWaypoint(aResults[0].Latitude, aResults[0].Longitude);
  end;
end;
```

Offline, drop `Directions` and answer `OnCalculateRoute` from a
`TsgcMapOfflineRouter` (set `GraphFile`, `Profile := morCar`, call `Open`):

```pascal
procedure TForm1.CalculateOffline(Sender: TObject;
  const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute;
  var aHandled: Boolean);
begin
  aHandled := True;
  if not FRouter.GetRoute(aWaypoints, aRoute) then
    Caption := 'Route error: ' + FRouter.LastError;
end;
```

## Shapefile and WKT

```pascal
oShp := TsgcMapShapefile.Create;
try
  oShp.LabelField := 'NAME'; // popup text of the markers, must exist
  oShp.OnItem := ShapefileItem;
  // finds .shx, .dbf, .prj and .cpg next to the .shp
  oShp.LoadFromFile('C:\Data\landuse.shp', FMap.Markers, FMap.Polylines,
    FMap.Polygons);
finally
  oShp.Free;
end;

// WKT is x y, that is longitude then latitude
sgcMapLoadWKT('LINESTRING (-3.71 40.42, -3.69 40.41)', nil,
  FMap.Polylines, nil);
```

`TsgcMapWKT` also reads EWKT (`SRID=3857;...`) and writes the map items back
with `AsText`. A shapefile in a projection other than WGS84 or Web Mercator
needs an `OnTransform` handler; sgcMaps has no projection library.

## Things that catch people out

- A new layer defaults to `mtsFolder`. A layer with no `Provider` and no
  `TileSourceType` shows "Tile source directory not found" on the map.
- Setting `Provider` alone downloads tiles, but call `sgcMapApplyProvider` to
  copy the provider's `MaxZoom` and attribution into the layer.
- WMS and WMTS must be served in EPSG:3857. Any other CRS stops the layer
  from opening.
- PMTiles reads version 3 archives with PNG, JPEG or MVT tiles, compressed
  with gzip or not. WebP, AVIF, Brotli and Zstandard archives do not open.
- The `Async` service events arrive through `TThread.Queue`. A console app
  or a service must call `CheckSynchronize` in a loop, or use the
  synchronous `Geocode` and `GetRoute`, which set `LastError` instead of
  raising.
- Nominatim and OpenTopoData are spaced to one request per second for the
  whole process, so a synchronous call from the main thread can block.
- `TsgcMapOfflineGeocoder` holds one SQLite connection: one component per
  thread.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

