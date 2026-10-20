# TsgcChartSeries_Heatmap - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/HeatmapLive** demo: the interface `uses` clause, the `TsgcChartSeries_Heatmap` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Heatmap](../reference/api/TsgcChartSeries_Heatmap.md)
Source demo: `Charts/Delphi/HeatmapLive` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, SyncObjs, Variants, Math,
  // sgc
  sgcUICore_Theme, sgcUICore_Table, sgcCharts_Types, sgcCharts_Chart,
  sgcCharts_Axis, sgcCharts_Interaction, sgcCharts_ColorScale,
  sgcCharts_HeatmapData, sgcCharts_Series_Heatmap, sgcCharts_DataSource,
  sgcCharts_DataSource_Table, sgcCharts_Renderer, sgcCharts_VCL;

    serSpectrum: TsgcChartSeries_Heatmap;
    serMatrix: TsgcChartSeries_Heatmap;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i, j: Integer;
  vRow: array [0 .. CS_MONTH_COUNT - 1] of Double;
begin
  FSeed := 20261001;
  SetLength(FLine, CS_BINS);
  // the spectrogram has a fixed decibel range, dark for silence and light
  // for loud, through a magenta middle stop
  serSpectrum.ColorScale.Automatic := False;
  serSpectrum.ColorScale.Minimum := -100;
  serSpectrum.ColorScale.Maximum := 0;
  serSpectrum.ColorScale.MinColor := $FF000004;
  serSpectrum.ColorScale.MidColor := $FFB63679;
  serSpectrum.ColorScale.MaxColor := $FFFCFDBF;
  // the matrix scale is automatic: the lowest and highest index of the table
  serMatrix.ColorScale.MinColor := $FFF7FBFF;
  serMatrix.ColorScale.MaxColor := $FF08306B;
  serMatrix.CellBorderColor := $FFFFFFFF;
  // ten seconds of history, so the spectrogram starts full; the line keys
  // follow a simulated 30 Hz clock, so the lines are evenly spaced
  FStart := Now - CS_CAPACITY / (CS_LINES_PER_SECOND * CS_SECONDS_PER_DAY);
  serSpectrum.BeginUpdate;
  try
    for i := 1 to CS_CAPACITY do
      DoAppendSpectrum;
  finally
    serSpectrum.EndUpdate;
  end;
  // the region by month table feeds the matrix through dsMatrix: the line
  // labels come from LabelColumn and the cell labels from the column names
  FTable := TRegionTable.Create(Self);
  for i := 0 to CS_REGION_COUNT - 1 do
  begin
    for j := 0 to CS_MONTH_COUNT - 1 do
      vRow[j] := CS_BASE[i] + CS_AMPLITUDE[i] *
        CS_SEASON[(j + CS_SHIFT[i]) mod CS_MONTH_COUNT] div 10;
    FTable.AddRow(CS_REGIONS[i], vRow);
  end;
  dsMatrix.Table := FTable;
  dsMatrix.Refresh;
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the spectrogram to the file and the matrix to
  // <file>_matrix.png and exits;
  // /test [file.txt] (or --test) appends lines, edits the table, renders
  // both charts headless and on screen, writes one PASS / FAIL line per
  // check to the file and exits with the failure count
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
      FTestFile := ExtractFilePath(ParamStr(0)) + 'heatmaplive_test.txt';
    // the self test appends the lines itself
    chkRun.Checked := False;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoAppendSpectrum;
var
  j: Integer;
  vTime, vSweep, vFreq, vLevel, vNoise: Double;
  vKey: TDateTime;
  vPulse, vBurst: Boolean;
begin
  // a tone sweeping from 1 to 7 kHz every 8 seconds, a 1.2 kHz tone with
  // two harmonics switching on and off every 1.5 seconds, a short broadband
  // burst every 4 seconds and a noise floor around -85 dB
  vTime := FTick / CS_LINES_PER_SECOND;
  vKey := FStart + FTick / (CS_LINES_PER_SECOND * CS_SECONDS_PER_DAY);
  vSweep := 4000 + 3000 * Sin(2 * Pi * vTime / 8);
  vPulse := (FTick div 45) mod 2 = 0;
  vBurst := FTick mod 120 < 3;
  for j := 0 to CS_BINS - 1 do
  begin
    vFreq := CS_BIN_ORIGIN + j * CS_BIN_STEP;
    vNoise := DoNoise;
    vLevel := -85 + 6 * vNoise;
    vLevel := Max(vLevel, DoPeak(vFreq, vSweep, -12, 250));
    if vPulse then
    begin
      vLevel := Max(vLevel, DoPeak(vFreq, 1200, -6, 150));
      vLevel := Max(vLevel, DoPeak(vFreq, 2400, -18, 150));
      vLevel := Max(vLevel, DoPeak(vFreq, 3600, -26, 150));
    end;
    if vBurst then
      vLevel := Max(vLevel, -40 + 8 * vNoise);
    if vLevel < -100 then
      vLevel := -100
    else if vLevel > 0 then
      vLevel := 0;
    FLine[j] := vLevel;
  end;
  // one line, the oldest one leaves the ring when Capacity lines are kept
  serSpectrum.AppendLine(vKey, FLine);
  Inc(FTick);
end;

procedure TFormMain.cbScaleChange(Sender: TObject);
begin
  // a continuous scale, or 8 stepped colours
  if cbScale.ItemIndex = 1 then
  begin
    serSpectrum.ColorScale.Steps := 8;
    serMatrix.ColorScale.Steps := 8;
  end
  else
  begin
    serSpectrum.ColorScale.Steps := 0;
    serMatrix.ColorScale.Steps := 0;
  end;
end;

procedure TFormMain.chkValuesClick(Sender: TObject);
begin
  serMatrix.ShowValues := chkValues.Checked;
end;

function TFormMain.DoFindCell(aLine, aCell: Integer; out aX, aY: Double)
  : Boolean;
var
  vRect: TsgcUIRect;
  vHit: TsgcChartHitInfo;
  vX, vY: Integer;
begin
  // scans the plot of the matrix (chart pixels of the last render) for a
  // position whose hit is the cell
  Result := False;
  aX := 0;
  aY := 0;
  vRect := ChartMatrix.SeriesAreaRect(serMatrix);
  vY := Ceil(vRect.Top);
  while vY <= vRect.Bottom do
  begin
    vX := Ceil(vRect.Left);
    while vX <= vRect.Right do
    begin
      vHit := ChartMatrix.Interaction.HitTest(vX, vY);
      if (vHit.Series = serMatrix) and (vHit.Index = aLine) and
        (vHit.SubIndex = aCell) then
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

{ ... truncated, see the full demo at Charts/Delphi/HeatmapLive/frmMain.pas }
```

