# TsgcChartSeries_Funnel - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/TreemapFunnel** demo: the interface `uses` clause, the `TsgcChartSeries_Funnel` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Funnel](../reference/api/TsgcChartSeries_Funnel.md)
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

    serFunnel: TsgcChartSeries_Funnel;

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

procedure TFormMain.cbLabelsChange(Sender: TObject);
begin
  // the combo items follow TsgcChartSliceLabels: none, inside, outside, auto
  serFunnel.Labels := TsgcChartSliceLabels(cbLabels.ItemIndex);
end;

procedure TFormMain.chkProportionalClick(Sender: TObject);
begin
  serFunnel.ProportionalHeight := chkProportional.Checked;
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

function TFormMain.DoFindStage(aIndex: Integer; out aX, aY: Double): Boolean;
var
  vRect: TsgcUIRect;
  vHit: TsgcChartHitInfo;
  vX, vY: Integer;
begin
  // scans the cell of the funnel for a position whose hit is the stage
  Result := False;
  aX := 0;
  aY := 0;
  vRect := Chart.SeriesAreaRect(serFunnel);
  vY := Ceil(vRect.Top);
  while vY <= vRect.Bottom do
  begin
    vX := Ceil(vRect.Left);
    while vX <= vRect.Right do
    begin
      vHit := Chart.Interaction.HitTest(vX, vY);
      if (vHit.Series = serFunnel) and (vHit.Index = aIndex) then
      begin
        aX := vX;
        aY := vY;
        Result := True;
        Exit;
      end;
      Inc(vX, 2);
    end;
    Inc(vY, 2);
  end;
end;

function TFormMain.DoFunnelNarrows: Boolean;
var
  i: Integer;
begin
  // every stage is at most the stage above it
  Result := serFunnel.ItemCount = CS_STAGE_COUNT;
  for i := 1 to serFunnel.ItemCount - 1 do
    if serFunnel.Stages.Items[i].Value > serFunnel.Stages.Items[i - 1].Value
    then
      Result := False;
end;

{ ... truncated, see the full demo at Charts/Delphi/TreemapFunnel/frmMain.pas }
```

