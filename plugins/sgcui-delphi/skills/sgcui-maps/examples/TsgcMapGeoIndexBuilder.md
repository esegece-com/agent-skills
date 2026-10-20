# TsgcMapGeoIndexBuilder - Example

Extracted from `fMapOffline.pas` in the **Maps/04.OfflineServices** demo: the interface `uses` clause, the `TsgcMapGeoIndexBuilder` instance declarations and the routines that use them.

API reference: [TsgcMapGeoIndexBuilder](../reference/api/TsgcMapGeoIndexBuilder.md)
Source demo: `Maps/04.OfflineServices` (file `fMapOffline.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, StdCtrls, ComCtrls, IniFiles,
  // sgc
  sgcMaps_Classes, sgcMaps_VCL, sgcMaps_Geocoding, sgcMaps_Directions,
  sgcMaps_OfflineGeocoder, sgcMaps_OfflineRouter, sgcMaps_RouteCalculator;

  lIndex: TsgcMapGeoIndexBuilder;

procedure TBuildThread.Execute;
var
  lIndex: TsgcMapGeoIndexBuilder;
  lGraph: TsgcMapRouteGraphBuilder;
begin
  try
    if FKind = bkGeoIndex then
    begin
      lIndex := TsgcMapGeoIndexBuilder.Create(nil);
      try
        lIndex.InputFile := FInputFile;
        lIndex.DatabaseFile := FOutputFile;
        lIndex.Admin1CodesFile := FAdmin1CodesFile;
        lIndex.CountryInfoFile := FCountryInfoFile;
        lIndex.OnProgress := DoGeoProgress;
        lIndex.Build;
        FSummary := Format('Geo index built: %d places, %d names in %.1f s',
          [lIndex.PlacesWritten, lIndex.NamesWritten, lIndex.ElapsedMs / 1000]);
      finally
        lIndex.Free;
      end;
    end
    else
    begin
      lGraph := TsgcMapRouteGraphBuilder.Create;
      try
        lGraph.OnProgress := DoGraphProgress;
        lGraph.Build(FInputFile, FOutputFile);
        FSummary := Format('Route graph built: %d ways, %d vertices, %d edges',
          [lGraph.WayCount, lGraph.VertexCount, lGraph.EdgeCount]);
      finally
        lGraph.Free;
      end;
    end;
  except
    on E: Exception do
      FError := E.Message;
  end;
end;

```

