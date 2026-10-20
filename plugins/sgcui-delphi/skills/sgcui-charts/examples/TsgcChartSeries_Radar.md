# TsgcChartSeries_Radar - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/RadarCompare** demo: the interface `uses` clause, the `TsgcChartSeries_Radar` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Radar](../reference/api/TsgcChartSeries_Radar.md)
Source demo: `Charts/Delphi/RadarCompare` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Interaction,
  sgcCharts_Series_Category, sgcCharts_Series_Radar, sgcCharts_Renderer,
  sgcCharts_VCL;

    serFalcon: TsgcChartSeries_Radar;
    serHeron: TsgcChartSeries_Radar;
    serKestrel: TsgcChartSeries_Radar;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FSeed := 20261001;
  DoLoadSeries(serFalcon, CS_FALCON);
  DoLoadSeries(serHeron, CS_HERON);
  DoLoadSeries(serKestrel, CS_KESTREL);
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the chart to a PNG file and exits;
  // /test [file.txt] (or --test) checks the spokes, the hit test, the fill
  // and grid switches and one timer step, renders the chart headless, writes
  // one PASS / FAIL line per check to the file and exits with the failure
  // count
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
      FTestFile := ExtractFilePath(ParamStr(0)) + 'radarcompare_test.txt';
    // the self test starts from the loaded values
    chkAnimate.Checked := False;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoLoadSeries(aSeries: TsgcChartSeries_Radar;
  const aValues: array of Double);
var
  i: Integer;
begin
  // one point per criterion; the spokes are the union of the point texts
  aSeries.BeginUpdate;
  try
    aSeries.ClearItems;
    for i := 0 to CS_CRITERIA_COUNT - 1 do
      aSeries.SetValue(CS_CRITERIA[i], aValues[i]);
  finally
    aSeries.EndUpdate;
  end;
end;

procedure TFormMain.DoMoveSeries(aSeries: TsgcChartSeries_Radar);
var
  i: Integer;
  vStep, vValue: Double;
begin
  // every score takes a small step, kept inside the scale; SetValueAt is
  // thread safe, so a feed thread could call it the same way
  aSeries.BeginUpdate;
  try
    for i := 0 to aSeries.ItemCount - 1 do
    begin
      vStep := 0.4 * DoNoise;
      vValue := aSeries.Points[i].Value + vStep;
      if vValue < CS_SCORE_MIN then
        vValue := CS_SCORE_MIN;
      if vValue > CS_SCORE_MAX then
        vValue := CS_SCORE_MAX;
      aSeries.SetValueAt(i, vValue);
    end;
  finally
    aSeries.EndUpdate;
  end;
end;

procedure TFormMain.chkFilledClick(Sender: TObject);
begin
  // filled areas at FillOpacity, or outlines only
  serFalcon.Filled := chkFilled.Checked;
  serHeron.Filled := chkFilled.Checked;
  serKestrel.Filled := chkFilled.Checked;
end;

procedure TFormMain.cbGridChange(Sender: TObject);
var
  vShape: TsgcChartRadarGrid;
begin
  // the first drawn radar decides the grid of the area; all three are set
  // so the shape stays when a series is hidden
  if cbGrid.ItemIndex = 1 then
    vShape := crgCircle
  else
    vShape := crgPolygon;
  serFalcon.GridShape := vShape;
  serHeron.GridShape := vShape;
  serKestrel.GridShape := vShape;
end;

procedure TFormMain.tmrMoveTimer(Sender: TObject);
begin
  DoMoveSeries(serFalcon);
  DoMoveSeries(serHeron);
  DoMoveSeries(serKestrel);
end;

function TFormMain.DoValuesInRange: Boolean;
var
  i, j: Integer;
  oSeries: TsgcChartSeries_Radar;
begin
  Result := True;
  for i := 0 to Chart.SeriesCount - 1 do
  begin
    oSeries := Chart.Series[i] as TsgcChartSeries_Radar;
    if oSeries.ItemCount <> CS_CRITERIA_COUNT then
      Result := False;
    for j := 0 to oSeries.ItemCount - 1 do
      if (oSeries.Points[j].Value < CS_SCORE_MIN) or
        (oSeries.Points[j].Value > CS_SCORE_MAX) then
        Result := False;
  end;
end;

function TFormMain.DoValuesEqual(aSeries: TsgcChartSeries_Radar;
  const aValues: array of Double): Boolean;
var
  i: Integer;
begin
  Result := aSeries.ItemCount = Length(aValues);
  if Result then
    for i := 0 to aSeries.ItemCount - 1 do
      if aSeries.Points[i].Value <> aValues[i] then
        Result := False;
end;

{ ... truncated, see the full demo at Charts/Delphi/RadarCompare/frmMain.pas }
```

