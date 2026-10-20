# TsgcMapLocation - Example

Extracted from `fMapServices.pas` in the **Maps/03.Services** demo: the interface `uses` clause, the `TsgcMapLocation` instance declarations and the routines that use them.

API reference: [TsgcMapLocation](../reference/api/TsgcMapLocation.md)
Source demo: `Maps/03.Services` (file `fMapServices.pas`)

```pascal
uses
  System.Types,
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants,
  System.Classes, System.Math, Vcl.Graphics, Vcl.Controls, Vcl.Forms,
  Vcl.Dialogs, Vcl.ExtCtrls, Vcl.StdCtrls, Vcl.ComCtrls,
  // sgc
  sgcMaps_Classes, sgcMaps_TileSource, sgcMaps_VCL, sgcMaps_Services,
  sgcMaps_Geocoding, sgcMaps_Places, sgcMaps_Directions,
  sgcMaps_RouteCalculator, sgcMaps_Elevation, sgcMaps_TimeZone,
  sgcMaps_Location;

    FLocation: TsgcMapLocation;

procedure TfrmMapServices.FormCreate(Sender: TObject);
begin
  FSuggestions := TsgcMapPlaceResults.Create;
  FGeocodeResults := TsgcMapGeocodingResults.Create;
  FRoute := TsgcMapRoute.Create;

  FPlaces := TsgcMapPlaces.Create(Self);
  SetupService(FPlaces);
  FPlaces.OnSuggestResult := DoSuggestResult;

  FGeocoder := TsgcMapGeocoder.Create(Self);
  SetupService(FGeocoder);
  FGeocoder.OnGeocodeResult := DoGeocodeResult;

  FRevGeocoder := TsgcMapGeocoder.Create(Self);
  SetupService(FRevGeocoder);
  FRevGeocoder.MaxResults := 1;
  FRevGeocoder.OnGeocodeResult := DoReverseResult;

  FDirections := TsgcMapDirections.Create(Self);
  SetupService(FDirections);
  FDirections.OnRouteResult := DoRouteResult;

  // the route calculator hooks the events of its own directions component
  FCalcDirections := TsgcMapDirections.Create(Self);
  SetupService(FCalcDirections);
  FCalculator := TsgcMapRouteCalculator.Create(Self);
  FCalculator.Markers := sgcMap.Markers;
  FCalculator.Polylines := sgcMap.Polylines;
  FCalculator.Directions := FCalcDirections;
  FCalculator.OnRouteCalculated := DoRouteCalculated;
  FCalculator.OnError := DoCalculatorError;

  FElevation := TsgcMapElevation.Create(Self);
  SetupService(FElevation);
  FElevation.OnElevationResult := DoElevationResult;

  FTimeZone := TsgcMapTimeZone.Create(Self);
  SetupService(FTimeZone);
  FTimeZone.OnTimeZoneResult := DoTimeZoneResult;

  FLocation := TsgcMapLocation.Create(Self);
  FLocation.OnLocationChanged := DoLocationChanged;
  FLocation.OnError := DoLocationError;

  cbPlacesProvider.ItemIndex := 0;
  cbGeoProvider.ItemIndex := 0;
  cbRevProvider.ItemIndex := 0;
  cbDirProvider.ItemIndex := 0;
  cbTravelMode.ItemIndex := 0;
  cbElevProvider.ItemIndex := 1;
  cbTZProvider.ItemIndex := 0;
  pgServices.ActivePageIndex := 0;

  sgcMap.CenterLatitude := 40.4168;
  sgcMap.CenterLongitude := -3.7038;
  sgcMap.Zoom := 15;
  sgcMap.Options.ShowZoomControls := True;
  sgcMap.OnMapClick := DoMapClick;
  LoadTiles;

  Log('sgcMaps Services Demo');
  Log('Default providers need no API key: Photon (search), Nominatim ' +
    '(geocoding), OSRM demo server (directions), OpenTopoData (elevation), ' +
    'timeapi.io (time zone).');
  Log('');
end;

procedure TfrmMapServices.FormDestroy(Sender: TObject);
begin
  tmrDrive.Enabled := False;
  tmrSuggest.Enabled := False;
  FLocation.Active := False;
  FreeAndNil(FSuggestions);
  FreeAndNil(FGeocodeResults);
  FreeAndNil(FRoute);
end;

procedure TfrmMapServices.btnSimulateClick(Sender: TObject);
begin
  if FRoute.PointCount < 2 then
  begin
    Log('Calculate a route first (Directions tab)');
    Exit;
  end;
  FLocation.LoadTrack(FRoute.GetPoints, tmrDrive.Interval);
  tmrDrive.Enabled := True;
  Log(Format('Simulating GPS drive: %d positions', [FLocation.TrackCount]));
end;

procedure TfrmMapServices.btnStopSimulationClick(Sender: TObject);
begin
  tmrDrive.Enabled := False;
  FLocation.ResetTrack;
end;

procedure TfrmMapServices.tmrDriveTimer(Sender: TObject);
begin
  if not FLocation.StepTrack then
  begin
    tmrDrive.Enabled := False;
    Log('Simulated drive finished');
  end;
end;

procedure TfrmMapServices.DoLocationChanged(Sender: TObject;
  aLatitude, aLongitude, aAccuracy, aHeading, aSpeed: Double);
begin
  FLocation.UpdateMarker(sgcMap.Markers);
  FLocation.UpdateAccuracyCircle(sgcMap.Circles);
  if chkFollow.Checked then
    sgcMap.SetCenter(aLatitude, aLongitude);
  lblLocationInfo.Caption := Format('Lat %.5f  Lon %.5f' + #13#10 +
    'Heading %.0f  Speed %.1f m/s  Accuracy %.0f m',
    [aLatitude, aLongitude, aHeading, aSpeed, aAccuracy]);
end;

procedure TfrmMapServices.chkDeviceLocationClick(Sender: TObject);
begin
  if FChangingDevice then
    Exit;
  FLocation.Active := chkDeviceLocation.Checked;
  if chkDeviceLocation.Checked and FLocation.Active then
    Log('Device location started, waiting for a fix...');
end;

```

