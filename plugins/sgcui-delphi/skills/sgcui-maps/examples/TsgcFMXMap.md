# TsgcFMXMap - Example

Extracted from `fMapFMX.pas` in the **Maps/06.FMX** demo: the interface `uses` clause, the `TsgcFMXMap` instance declarations and the routines that use them.

API reference: [TsgcFMXMap](../reference/api/TsgcFMXMap.md)
Source demo: `Maps/06.FMX` (file `fMapFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Math, System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Edit, FMX.ListBox, FMX.Layouts, FMX.TabControl,
  // sgc
{$IFDEF DXE8}
  sgcMaps_Places, sgcMaps_Directions,
{$ENDIF}
  sgcMaps_Classes, sgcMaps_FMX, sgcMaps_Location;

    FMap: TsgcFMXMap;

procedure TfrmMapFMX.FormCreate(Sender: TObject);
var
  i: TsgcMapTileProvider;
  oLayer: TsgcMapLayer;
begin
  // --- map, created in code so the demo runs without the design package
  // the host layout clips the map painting to its bounds, so tiles never
  // draw over the tools panel
  layMap := TLayout.Create(Self);
  layMap.Parent := Self;
  layMap.Align := TAlignLayout.Client;
  layMap.ClipChildren := True;
  FMap := TsgcFMXMap.Create(Self);
  FMap.Parent := layMap;
  FMap.Align := TAlignLayout.Client;
  FMap.Layers.Clear;
  // base layers without API key: OSM, OpenTopoMap, Esri (CARTO needs a key)
  for i := Succ(mtpCustom) to High(TsgcMapTileProvider) do
    if not sgcMapGetProviderInfo(i).RequiresApiKey then
    begin
      oLayer := FMap.Layers.Add;
      oLayer.Name := sgcMapGetProviderInfo(i).Name;
      oLayer.Provider := i;
      oLayer.IsBaseLayer := True;
      oLayer.CacheFolder := TPath.Combine(TPath.GetTempPath,
        'sgcMapsFMXDemo' + PathDelim + IntToStr(Ord(i)));
      oLayer.Visible := FMap.Layers.Count = 1;
      cbBaseLayer.Items.Add(oLayer.Name);
    end;
  cbBaseLayer.ItemIndex := 0;
  FMap.Options.ShowLayerSwitcher := True;
  FMap.Options.ShowZoomControls := True;
  FMap.Options.ShowScaleBar := True;
  FMap.Options.ShowAttribution := True;
  FMap.OnMarkerDragEnd := DoMapMarkerDragEnd;
  FMap.OnShapeEdited := DoMapShapeEdited;
  FMap.OnLayerChanged := DoMapLayerChanged;
  FMap.OnClusterClick := DoMapClusterClick;
  FMap.OnBearingChanged := DoMapBearingChanged;
  FMap.SetCenter(CS_MADRID_LAT, CS_MADRID_LON);
  FMap.Zoom := 12;
  swLayerSwitcher.IsChecked := True;

  // --- location
  FLocation := TsgcMapLocation.Create(Self);
  FLocation.OnLocationChanged := DoLocationChanged;
  FLocation.OnError := DoLocationError;
{$IFDEF ANDROID}
{$IFDEF D10_3}
  FLocation.OnPermissionResult := DoLocationPermission;
{$ENDIF}
{$ENDIF}
  // --- online services (XE8+)
{$IFDEF DXE8}
  FPlaces := TsgcMapPlaces.Create(Self);
  FPlaces.Provider := mplPhoton;
  FPlaces.MaxResults := 8;
  FPlaces.UserAgent := 'sgcMapsFMXDemo/1.0';
  FPlaces.OnSuggestResult := DoSuggestResult;
  FPlaces.OnError := DoServiceError;
  FDirections := TsgcMapDirections.Create(Self);
  FDirections.Provider := mdpOSRM;
  FDirections.UserAgent := 'sgcMapsFMXDemo/1.0';
  FDirections.OnRouteResult := DoRouteResult;
  FDirections.OnError := DoServiceError;
  tcTools.ActiveTab := tiSearch;
{$ELSE}
  // Places and Directions need Delphi XE8 or later
  tiSearch.Visible := False;
  tcTools.ActiveTab := tiLocation;
{$ENDIF}
  tbBearing.Min := 0;
  tbBearing.Max := 359;
  tbBearing.Enabled := False;

  // --- touch friendly layout: rows of switches, big buttons
  StackControls([edtSearch, lbSuggestions, btnRoute, lblRoute]);
  StackControls([btnLocate, layFollow, lblLocation]);
  StackControls([layClustering, btnMarkers, layHeatmap, btnDraggable,
    btnPolygon, btnClear]);
  StackControls([cbBaseLayer, layLayerSwitcher, layRotation, lblBearing,
    tbBearing, btnCompass, btnSnapshot]);
  SetupRows([layFollow, layClustering, layHeatmap, layLayerSwitcher,
    layRotation]);
  lblRoute.Height := 60;
  lblLocation.Height := 60;
  lblStatus.Align := TAlignLayout.Top;
  lblStatus.Height := 26;
  UpdateLayout;
  Status('sgcMaps FMX demo, ' + IntToStr(FMap.Layers.Count) + ' base layers');
end;

procedure TfrmMapFMX.FormResize(Sender: TObject);
begin
  if Assigned(FMap) then
    UpdateLayout;
end;

procedure TfrmMapFMX.tmSearchTimer(Sender: TObject);
begin
  tmSearch.Enabled := False;
{$IFDEF DXE8}
  // prefer places near what the user is looking at
  FPlaces.BiasLatitude := FMap.CenterLatitude;
  FPlaces.BiasLongitude := FMap.CenterLongitude;
  FPlaces.SuggestAsync(Trim(edtSearch.Text));
  Status('Searching "' + Trim(edtSearch.Text) + '"...');
{$ENDIF}
end;

procedure TfrmMapFMX.DoRouteResult(Sender: TObject; aRoutes: TsgcMapRoutes);
var
  oRoutes: TsgcMapRoutes;
  oLine: TsgcMapPolyline;
begin
  oRoutes := aRoutes;
  DeleteTagged(FMap.Polylines, CS_TAG_ROUTE);
  if oRoutes.Count = 0 then
  begin
    lblRoute.Text := 'No route found';
    Exit;
  end;
  oLine := sgcMapAddRouteToPolylines(oRoutes[0], FMap.Polylines,
    SGC_MAP_COLOR_BLUE, 5);
  oLine.Tag := CS_TAG_ROUTE;
  oRoutes[0].CalcBounds;
  FMap.SetCenter((oRoutes[0].BoundsNorth + oRoutes[0].BoundsSouth) / 2,
    (oRoutes[0].BoundsEast + oRoutes[0].BoundsWest) / 2);
  lblRoute.Text := Format('To %s: %.1f km, %d min',
    [FPlaceName, oRoutes[0].Distance / 1000, Round(oRoutes[0].Duration / 60)]);
  Status('Route: ' + IntToStr(oRoutes[0].PointCount) + ' points');
end;

procedure TfrmMapFMX.lbSuggestionsItemClick(const Sender: TCustomListBox;
  const Item: TListBoxItem);
var
  i: Integer;
  oMarker: TsgcMapMarker;
begin
  i := Item.Index;
  if (i < 0) or (i > High(FSuggestNames)) then
    Exit;
  FHasPlace := True;
  FPlaceName := FSuggestNames[i];
  FPlaceLat := FSuggestLats[i];
  FPlaceLon := FSuggestLons[i];
  DeleteTagged(FMap.Markers, CS_TAG_PLACE);
  oMarker := FMap.Markers.Add;
  oMarker.Latitude := FPlaceLat;
  oMarker.Longitude := FPlaceLon;
  oMarker.Tag := CS_TAG_PLACE;
  oMarker.Color := SGC_MAP_COLOR_RED;
  oMarker.TooltipText := FPlaceName;
  oMarker.PopupText := Item.Text;
  FMap.SetCenter(FPlaceLat, FPlaceLon);
  FMap.Zoom := 15;
  Status(FPlaceName + ' at ' + FmtCoord(FPlaceLat, FPlaceLon));
end;

procedure TfrmMapFMX.btnRouteClick(Sender: TObject);
{$IFDEF DXE8}
var
  vFrom: TsgcMapCoord;
{$ENDIF}
begin
{$IFDEF DXE8}
  if not FHasPlace then
  begin
    Status('Search and select a place first');
    Exit;
  end;
  // from my location when known, else from the map centre
  if FLocation.HasLocation then
    vFrom := sgcMapCoord(FLocation.LastLatitude, FLocation.LastLongitude)
  else
    vFrom := sgcMapCoord(FMap.CenterLatitude, FMap.CenterLongitude);
  lblRoute.Text := 'Calculating route...';
  FDirections.GetRouteAsync([vFrom, sgcMapCoord(FPlaceLat, FPlaceLon)]);
{$ENDIF}
end;

procedure TfrmMapFMX.StartLocate;
begin
  if FLocation.HasLocation then
  begin
    FMap.SetCenter(FLocation.LastLatitude, FLocation.LastLongitude);
    Exit;
  end;
  if FLocation.Available then
  begin
    FLocation.Active := True;
    tmLocate.Enabled := True;
    Status('Waiting for a location fix...');
  end
  else
    SimulateAtMadrid('No location sensor');
end;

procedure TfrmMapFMX.SimulateAtMadrid(const aReason: string);
begin
  lblLocation.Text := aReason + ', simulated position at Madrid';
  FLocation.SimulateLocation(CS_MADRID_LAT, CS_MADRID_LON, 50);
  FMap.SetCenter(CS_MADRID_LAT, CS_MADRID_LON);
end;

procedure TfrmMapFMX.DoLocationChanged(Sender: TObject;
  aLatitude, aLongitude, aAccuracy, aHeading, aSpeed: Double);
begin
  tmLocate.Enabled := False;
  FLocation.UpdateMarker(FMap.Markers);
  FLocation.UpdateAccuracyCircle(FMap.Circles);
  if swFollow.IsChecked then
    FMap.SetCenter(aLatitude, aLongitude);
  Status(Format('My location: %s (+/- %.0f m)',
    [FmtCoord(aLatitude, aLongitude), aAccuracy]));
end;

procedure TfrmMapFMX.swFollowSwitch(Sender: TObject);
begin
  if swFollow.IsChecked and FLocation.HasLocation then
    FMap.SetCenter(FLocation.LastLatitude, FLocation.LastLongitude);
end;

procedure TfrmMapFMX.swClusteringSwitch(Sender: TObject);
begin
  FMap.MarkerOptions.Clustering.Enabled := swClustering.IsChecked;
end;

{ ... truncated, see the full demo at Maps/06.FMX/fMapFMX.pas }
```

