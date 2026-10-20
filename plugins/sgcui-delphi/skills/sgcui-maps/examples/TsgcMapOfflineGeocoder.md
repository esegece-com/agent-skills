# TsgcMapOfflineGeocoder - Example

Extracted from `fMapOffline.pas` in the **Maps/04.OfflineServices** demo: the interface `uses` clause, the `TsgcMapOfflineGeocoder` instance declarations and the routines that use them.

API reference: [TsgcMapOfflineGeocoder](../reference/api/TsgcMapOfflineGeocoder.md)
Source demo: `Maps/04.OfflineServices` (file `fMapOffline.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, StdCtrls, ComCtrls, IniFiles,
  // sgc
  sgcMaps_Classes, sgcMaps_VCL, sgcMaps_Geocoding, sgcMaps_Directions,
  sgcMaps_OfflineGeocoder, sgcMaps_OfflineRouter, sgcMaps_RouteCalculator;

    FGeocoder: TsgcMapOfflineGeocoder;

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

procedure TfrmMapOffline.OpenGeoIndex(const aFileName: string);
begin
  try
    FGeocoder.Close;
    FGeocoder.DatabaseFile := aFileName;
    FGeocoder.Open;
    edtGeoIndex.Text := aFileName;
    Log('Geo index opened: ' + aFileName);
  except
    on E: Exception do
      Log('Geo index error: ' + E.Message);
  end;
end;

procedure TfrmMapOffline.btnSearchClick(Sender: TObject);
begin
  if not FGeocoder.Active then
  begin
    Log('Open or build a geo index first.');
    Exit;
  end;
  FResults.Clear;
  FGeocoder.Geocode(Trim(edtSearch.Text), FResults);
  ShowResults;
  Log(Format('Geocode "%s": %d results', [Trim(edtSearch.Text),
    FResults.Count]));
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

```

