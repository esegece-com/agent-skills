# TsgcChartSeries_Treemap - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/TreemapFunnel** demo: the interface `uses` clause, the `TsgcChartSeries_Treemap` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Treemap](../reference/api/TsgcChartSeries_Treemap.md)
Source demo: `Charts/Delphi/TreemapFunnel` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Interaction,
  sgcCharts_Series_Category, sgcCharts_TreemapLayout,
  sgcCharts_Series_Treemap, sgcCharts_Series_Funnel, sgcCharts_Renderer,
  sgcCharts_VCL;

    serTreemap: TsgcChartSeries_Treemap;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  FSeed := 20261001;
  // one item per city; the groups (regions and countries) are the sums of
  // their cities
  serTreemap.BeginUpdate;
  try
    for i := 0 to CS_CITY_COUNT - 1 do
      serTreemap.SetValue(CS_CITIES[i], CS_SALES[i]);
  finally
    serTreemap.EndUpdate;
  end;
  // one item per stage, in pipeline order; the live timer keeps the
  // conversion rate of every stage
  SetLength(FRates, CS_STAGE_COUNT);
  serFunnel.BeginUpdate;
  try
    for i := 0 to CS_STAGE_COUNT - 1 do
    begin
      serFunnel.SetValue(CS_STAGES[i], CS_STAGE_VALUES[i]);
      if i > 0 then
        FRates[i] := CS_STAGE_VALUES[i] / CS_STAGE_VALUES[i - 1];
    end;
  finally
    serFunnel.EndUpdate;
  end;
  serTreemapDrill(nil);
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the chart to a PNG file and exits;
  // /test [file.txt] (or --test) drills the treemap with clicks, hovers the
  // funnel, renders the chart headless and on screen, writes one PASS / FAIL
  // line per check to the file and exits with the failure count
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end
  else if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'treemapfunnel_test.txt';
    // the self test starts from the loaded values
    chkLive.Checked := False;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.serTreemapDrill(Sender: TObject);
begin
  // OnDrill: a click on a tile or a crumb, DrillDown, DrillUp or DrillReset
  if serTreemap.DrillPath = '' then
    lblDrill.Caption := 'Showing: All'
  else
    lblDrill.Caption := 'Showing: ' + serTreemap.DrillPath;
  btnUp.Enabled := serTreemap.DrillPath <> '';
  btnReset.Enabled := serTreemap.DrillPath <> '';
end;

procedure TFormMain.btnUpClick(Sender: TObject);
begin
  serTreemap.DrillUp;
end;

procedure TFormMain.btnResetClick(Sender: TObject);
begin
  serTreemap.DrillReset;
end;

procedure TFormMain.cbColorsChange(Sender: TObject);
begin
  // the combo items follow TsgcChartTreemapColorMode: by group, by value
  serTreemap.ColorMode := TsgcChartTreemapColorMode(cbColors.ItemIndex);
end;

procedure TFormMain.cbDepthChange(Sender: TObject);
begin
  // levels drawn below the current root
  serTreemap.MaxDepth := cbDepth.ItemIndex + 1;
end;

procedure TFormMain.tmrLiveTimer(Sender: TObject);
var
  i: Integer;
  vNoise, vValue, vRate: Double;
begin
  // every city drifts by up to 6%; the tiles resize without reordering
  // (StableLayout), one repaint per batch
  serTreemap.BeginUpdate;
  try
    for i := 0 to serTreemap.ItemCount - 1 do
    begin
      vNoise := DoNoise;
      vValue := Round(serTreemap.Nodes.Items[i].Value * (1 + 0.06 * vNoise));
      if vValue < 5 then
        vValue := 5;
      serTreemap.SetValueAt(i, vValue);
    end;
  finally
    serTreemap.EndUpdate;
  end;
  // the visitors drift by up to 5% and every conversion rate by up to 3
  // points, so every stage stays below the one above it
  serFunnel.BeginUpdate;
  try
    vNoise := DoNoise;
    vValue := Round(serFunnel.Stages.Items[0].Value * (1 + 0.05 * vNoise));
    if vValue < 1000 then
      vValue := 1000;
    serFunnel.SetValueAt(0, vValue);
    for i := 1 to serFunnel.ItemCount - 1 do
    begin
      vNoise := DoNoise;
      vRate := FRates[i] + 0.03 * vNoise;
      if vRate < CS_RATE_MIN then
        vRate := CS_RATE_MIN
      else if vRate > CS_RATE_MAX then
        vRate := CS_RATE_MAX;
      FRates[i] := vRate;
      vValue := Round(vValue * vRate);
      if vValue < 1 then
        vValue := 1;
      serFunnel.SetValueAt(i, vValue);
    end;
  finally
    serFunnel.EndUpdate;
  end;
end;

function TFormMain.DoFindNode(const aPath: string; out aX, aY: Double)
  : Boolean;
var
  vRect: TsgcUIRect;
  vHit: TsgcChartHitInfo;
  vX, vY: Integer;
begin
  // scans the cell of the treemap (chart pixels of the last render) for a
  // tile of aPath or of a node below it; crumbs have no percent
  Result := False;
  aX := 0;
  aY := 0;
  vRect := Chart.SeriesAreaRect(serTreemap);
  vY := Ceil(vRect.Top);
  while vY <= vRect.Bottom do
  begin
    vX := Ceil(vRect.Left);
    while vX <= vRect.Right do
    begin
      vHit := Chart.Interaction.HitTest(vX, vY);
      if (vHit.Series = serTreemap) and not IsNan(vHit.Percent) and
        ((vHit.Text = aPath) or (Pos(aPath + '/', vHit.Text) = 1)) then
      begin
        aX := vX;
        aY := vY;
        Result := True;
        Exit;
      end;
      Inc(vX, 4);
    end;
    Inc(vY, 4);
  end;
end;

{ ... truncated, see the full demo at Charts/Delphi/TreemapFunnel/frmMain.pas }
```

