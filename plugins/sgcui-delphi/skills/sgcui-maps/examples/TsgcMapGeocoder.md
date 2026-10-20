# TsgcMapGeocoder - Example

Extracted from `fMapServices.pas` in the **Maps/03.Services** demo: the interface `uses` clause, the `TsgcMapGeocoder` instance declarations and the routines that use them.

API reference: [TsgcMapGeocoder](../reference/api/TsgcMapGeocoder.md)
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

    FGeocoder: TsgcMapGeocoder;
    FRevGeocoder: TsgcMapGeocoder;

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

procedure TfrmMapServices.ApplyKeys;
begin
  FPlaces.Provider := TsgcMapPlacesProvider(cbPlacesProvider.ItemIndex);
  FPlaces.ApiKey := Trim(edtPlacesKey.Text);
  FGeocoder.Provider := TsgcMapGeocodingProvider(cbGeoProvider.ItemIndex);
  FGeocoder.ApiKey := Trim(edtGeoKey.Text);
  FRevGeocoder.Provider := TsgcMapGeocodingProvider(cbRevProvider.ItemIndex);
  FRevGeocoder.ApiKey := Trim(edtRevKey.Text);
  FDirections.Provider := TsgcMapDirectionsProvider(cbDirProvider.ItemIndex);
  FDirections.ApiKey := Trim(edtDirKey.Text);
  FDirections.TravelMode := TsgcMapTravelMode(cbTravelMode.ItemIndex);
  FDirections.Alternatives := chkAlternatives.Checked;
  FCalcDirections.Provider := FDirections.Provider;
  FCalcDirections.ApiKey := FDirections.ApiKey;
  FCalcDirections.TravelMode := FDirections.TravelMode;
  FElevation.Provider := TsgcMapElevationProvider(cbElevProvider.ItemIndex);
  FElevation.ApiKey := Trim(edtElevKey.Text);
  FTimeZone.Provider := TsgcMapTimeZoneProvider(cbTZProvider.ItemIndex);
  FTimeZone.ApiKey := Trim(edtTZKey.Text);
end;

procedure TfrmMapServices.btnGeocodeClick(Sender: TObject);
begin
  if Trim(edtSearch.Text) = '' then
    Exit;
  ApplyKeys;
  lbGeocodeResults.Items.Clear;
  FGeocoder.GeocodeAsync(Trim(edtSearch.Text));
end;

procedure TfrmMapServices.DoMapClick(Sender: TObject; aLat, aLon: Double);
begin
  if chkWaypointMode.Checked then
  begin
    ApplyKeys;
    FCalculator.AddWaypoint(aLat, aLon);
    Log(Format('Waypoint %d: %.5f, %.5f', [FCalculator.WaypointCount,
      aLat, aLon]));
  end
  else if chkReverseClick.Checked then
  begin
    ApplyKeys;
    SetPlaceMarker(CI_TAG_REVERSE, aLat, aLon, 'Looking up address...',
      SGC_MAP_COLOR_GREEN);
    memoAddress.Lines.Text := Format('Looking up %.5f, %.5f ...', [aLat, aLon]);
    FRevGeocoder.ReverseGeocodeAsync(aLat, aLon);
  end;
end;

function TfrmMapServices.GeocodeText(const aText: string;
  out aLat, aLon: Double): Boolean;
var
  oResults: TsgcMapGeocodingResults;
begin
  Result := False;
  oResults := TsgcMapGeocodingResults.Create;
  try
    if FGeocoder.Geocode(aText, oResults) and (oResults.Count > 0) then
    begin
      aLat := oResults[0].Latitude;
      aLon := oResults[0].Longitude;
      Log(Format('"%s" -> %s', [aText, oResults[0].DisplayName]));
      Result := True;
    end
    else
      Log('Address not found: ' + aText);
  finally
    oResults.Free;
  end;
end;

```

