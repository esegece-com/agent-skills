# TsgcVCLDashboardDesignPanel - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Designer** demo: the interface `uses` clause, the `TsgcVCLDashboardDesignPanel` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboardDesignPanel](../reference/api/TsgcVCLDashboardDesignPanel.md)
Source demo: `Dashboard/Delphi/Designer` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls{$IF CompilerVersion >= 20}, PngImage{$IFEND},
  // sgc
  sgcDashboard_Layout, sgcDashboard_Data, sgcDashboard_VCL,
  sgcDashboard_Designer_VCL, sgcCharts_TableLink, sgcDashboardCharts_Tile_VCL,
  sgcDashboardGauges_Tile_VCL, sgcDashboardGrid_Tile_VCL,
  sgcDashboardPivotGrid_Tile_VCL, sgcDashboardMaps_Tile_VCL;

    FPanel: TsgcVCLDashboardDesignPanel;

procedure TFormMain.DoCreatePanel;
begin
  FPanel := TsgcVCLDashboardDesignPanel.Create(Self);
  FPanel.Name := 'DesignPanel';
  FPanel.Parent := Self;
  FPanel.Align := alRight;
  FPanel.Width := 300;
  FPanel.Dashboard := Dashboard;
end;

procedure TFormMain.DoRunTest;
var
  i, vCount: Integer;
  vKinds, vName, vLayout, vFile: string;
  oTile: TsgcVCLDashboardTile;
  oChart: TsgcVCLDashboardChartTile;
begin
  FTestLines := TStringList.Create;
  try
    Application.ProcessMessages;
    // the panel lists the plain tile and every linked kind
    vKinds := '';
    for i := 0 to FPanel.Palette.Items.Count - 1 do
      vKinds := vKinds + FPanel.PaletteKind(i) + ' ';
    DoCheck('palette lists the kinds: ' + Trim(vKinds),
      (Pos('tile', vKinds) > 0) and (Pos('chart', vKinds) > 0) and
      (Pos('gauge', vKinds) > 0) and (Pos('grid', vKinds) > 0) and
      (Pos('pivot', vKinds) > 0) and (Pos('map', vKinds) > 0));

    // EditMode through the check box of the panel
    FPanel.EditModeCheck.Checked := True;
    Application.ProcessMessages;
    DoCheck('edit mode check box turns EditMode on', Dashboard.EditMode);

    // AddTile + Undo / Redo
    vCount := TileCount;
    oTile := Dashboard.AddTile('pivot');
    Application.ProcessMessages;
    DoCheck('AddTile creates a pivot tile', oTile is TsgcVCLDashboardPivotTile);
    if oTile <> nil then
    begin
      vName := oTile.Name;
      DoCheck('OnTileAdded binds the data source',
        (TsgcVCLDashboardPivotTile(oTile).DataSource = FSales) and
        (TsgcVCLDashboardPivotTile(oTile).View.TableRowCount = 204));
    end;
    DoCheck('tile count grows by one', TileCount = vCount + 1);
    DoCheck('CanUndo after AddTile', Dashboard.CanUndo);
    Dashboard.Undo;
    Application.ProcessMessages;
    DoCheck('Undo removes the added tile', (TileCount = vCount) and
      (FindTile(vName) = nil));
    DoCheck('CanRedo after Undo', Dashboard.CanRedo);
    Dashboard.Redo;
    Application.ProcessMessages;
    oTile := FindTile(vName);
    DoCheck('Redo adds the tile again', (oTile is TsgcVCLDashboardPivotTile) and
      (TsgcVCLDashboardPivotTile(oTile).RowField = 'Region') and
      (TsgcVCLDashboardPivotTile(oTile).DataSource = FSales));
    Dashboard.Undo;
    Application.ProcessMessages;

    // property edit through the panel + Undo / Redo
    oChart := TsgcVCLDashboardChartTile(FindTile('tileRegion'));
    Dashboard.SelectedTile := oChart;
    Application.ProcessMessages;
    DoCheck('panel shows the chart properties',
      FPanel.PropertyEditor('ArgumentColumn') <> nil);
    DoCheck('ApplyProperty accepts ArgumentColumn',
      FPanel.ApplyProperty('ArgumentColumn', 'Country'));
    Application.ProcessMessages;
    DoCheck('chart groups the 12 countries', (oChart.ArgumentColumn = 'Country')
      and (oChart.View.TableRowCount = 12));
    Dashboard.Undo;
    Application.ProcessMessages;
    oChart := TsgcVCLDashboardChartTile(FindTile('tileRegion'));
    DoCheck('Undo restores the property', (oChart <> nil) and
      (oChart.ArgumentColumn = 'Region') and (oChart.View.TableRowCount = 4));
    Dashboard.Redo;
    Application.ProcessMessages;
    oChart := TsgcVCLDashboardChartTile(FindTile('tileRegion'));
    DoCheck('Redo applies the property again', (oChart <> nil) and
      (oChart.ArgumentColumn = 'Country'));
    Dashboard.Undo;
    Application.ProcessMessages;

    // SaveLayout / LoadLayout round trip of a tile added at runtime
    oTile := Dashboard.AddTile('map');
    Application.ProcessMessages;
    vName := '';
    if oTile <> nil then
      vName := oTile.Name;
    vLayout := Dashboard.SaveLayout;
    DoCheck('layout stores the map tile', (vName <> '') and
      (Pos('"kind":"map"', vLayout) > 0));
    DoCheck('RemoveTile removes the map tile', (oTile <> nil) and
      Dashboard.RemoveTile(oTile) and (FindTile(vName) = nil));
    Application.ProcessMessages;
    Dashboard.LoadLayout(vLayout);
    Application.ProcessMessages;
    oTile := FindTile(vName);
    DoCheck('LoadLayout creates the map tile again',
      (oTile is TsgcVCLDashboardMapTile) and
      (TsgcVCLDashboardMapTile(oTile).DataSource = FSales) and
      (TsgcVCLDashboardMapTile(oTile).LatitudeColumn = 'Lat') and
      (TsgcVCLDashboardMapTile(oTile).Map.Markers.Count = 204));
    vFile := ChangeFileExt(FTestFile, '_layout.json');
    Dashboard.SaveLayoutToFile(vFile);
    Dashboard.LoadLayoutFromFile(vFile);
    DoCheck('layout file round trip', Dashboard.SaveLayout = vLayout);
    DeleteFile(vFile);

    FPanel.EditModeCheck.Checked := False;
    Application.ProcessMessages;
    DoCheck('edit mode check box turns EditMode off', not Dashboard.EditMode);

    FTestLines.Add(Format('RESULT: %d checks, %d failed',
      [FTestCount, FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  // first tick: the gauge finished its animation; second tick: edit mode
  // and the first tile selected; third tick: save the window and exit
  Inc(FSnapshotStep);
  if FSnapshotStep = 1 then
    Exit;
  if FSnapshotStep = 2 then
  begin
    FPanel.EditModeCheck.Checked := True;
    Dashboard.SelectedTile := FindTile('tileRegion');
  end
  else
  begin
    tmrSnapshot.Enabled := False;
    DoSnapshot(FSnapshotFile);
    Close;
  end;
end;

```

