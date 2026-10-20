# TsgcMapOfflineRouter - Example

Extracted from `fMapOffline.pas` in the **Maps/04.OfflineServices** demo: the interface `uses` clause, the `TsgcMapOfflineRouter` instance declarations and the routines that use them.

API reference: [TsgcMapOfflineRouter](../reference/api/TsgcMapOfflineRouter.md)
Source demo: `Maps/04.OfflineServices` (file `fMapOffline.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, StdCtrls, ComCtrls, IniFiles,
  // sgc
  sgcMaps_Classes, sgcMaps_VCL, sgcMaps_Geocoding, sgcMaps_Directions,
  sgcMaps_OfflineGeocoder, sgcMaps_OfflineRouter, sgcMaps_RouteCalculator;

    FRouter: TsgcMapOfflineRouter;

procedure TfrmMapOffline.FormCreate(Sender: TObject);
begin
  FResults := TsgcMapGeocodingResults.Create;

  FGeocoder := TsgcMapOfflineGeocoder.Create(Self);
  FGeocoder.MaxResults := 10;

  FRouter := TsgcMapOfflineRouter.Create(Self);

  // the calculator owns the waypoint markers (draggable) and the route line;
  // OnCalculateRoute plugs in the offline router, so no Directions is needed
  FRouteCalc := TsgcMapRouteCalculator.Create(Self);
  FRouteCalc.Markers := sgcMap.Markers;
  FRouteCalc.Polylines := sgcMap.Polylines;
  FRouteCalc.OnCalculateRoute := DoCalculateRoute;
  FRouteCalc.OnRouteCalculated := DoRouteCalculated;
  FRouteCalc.OnError := DoRouteError;

  sgcMap.OnMapClick := DoMapClick;
  sgcMap.SetCenter(42.5063, 1.5218);
  sgcMap.Zoom := 13;

  cboProfile.Items.Clear;
  cboProfile.Items.Add('Car');
  cboProfile.Items.Add('Bike');
  cboProfile.Items.Add('Foot');
  cboProfile.ItemIndex := 0;

  Log('sgcMaps Offline Services Demo');
  Log('1) Build or open a geo index (GeoNames) and a route graph (.osm.pbf).');
  Log('2) Search places offline, or check "click map = reverse geocode".');
  Log('3) Click the map to add route waypoints, drag them to recalculate.');
  Log('');

  LoadSettings;
  ApplyTileSource;
end;

procedure TfrmMapOffline.StartBuild(aKind: TBuildKind;
const aInputFile, aOutputFile: string);
begin
  if FThread <> nil then
    Exit;
  FreeDoneThread;
  dlgOpen.InitialDir := ExtractFilePath(aInputFile);
  if aKind = bkGeoIndex then
    FGeocoder.Close
  else
    FRouter.Close;
  SetBuilding(True);
  Log('Building ' + aOutputFile + ' ...');
  FThread := TBuildThread.Create(Self, aKind, aInputFile, aOutputFile);
  FThread.OnTerminate := DoBuildTerminate;
  FThread.Start;
end;

procedure TfrmMapOffline.OpenGraph(const aFileName: string);
begin
  try
    FRouter.Close;
    FRouter.GraphFile := aFileName;
    FRouter.Open;
    edtGraph.Text := aFileName;
    Log(Format('Route graph opened: %s (%d vertices, %d edges)',
      [aFileName, FRouter.VertexCount, FRouter.EdgeCount]));
  except
    on E: Exception do
      Log('Route graph error: ' + E.Message);
  end;
end;

procedure TfrmMapOffline.DoMapClick(Sender: TObject; aLat, aLon: Double);
begin
  if chkReverse.Checked then
  begin
    if not FGeocoder.Active then
    begin
      Log('Open or build a geo index first.');
      Exit;
    end;
    FResults.Clear;
    FGeocoder.ReverseGeocode(aLat, aLon, FResults);
    ShowResults;
    if FResults.Count > 0 then
    begin
      SetSearchMarker(aLat, aLon, FResults[0].DisplayName);
      Log(Format('Reverse %.5f, %.5f: %s',
        [aLat, aLon, FResults[0].DisplayName]));
    end
    else
      Log(Format('Reverse %.5f, %.5f: nothing found', [aLat, aLon]));
  end
  else
  begin
    if not FRouter.Active then
    begin
      Log('Open or build a route graph first.');
      Exit;
    end;
    // a waypoint marker (draggable); 2+ waypoints calculate the route
    FRouteCalc.AddWaypoint(aLat, aLon);
  end;
end;

procedure TfrmMapOffline.DoCalculateRoute(Sender: TObject;
const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute;
var aHandled: Boolean);
begin
  aHandled := True;
  if not FRouter.GetRoute(aWaypoints, aRoute) then
    Log('Route error: ' + FRouter.LastError);
end;

procedure TfrmMapOffline.cboProfileChange(Sender: TObject);
begin
  case cboProfile.ItemIndex of
    1:
      FRouter.Profile := morBike;
    2:
      FRouter.Profile := morFoot;
  else
    FRouter.Profile := morCar;
  end;
  if FRouteCalc.WaypointCount > 1 then
    FRouteCalc.Calculate;
end;

```

