# TsgcChartDataSource_Table - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/HeatmapLive** demo: the interface `uses` clause, the `TsgcChartDataSource_Table` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_Table](../reference/api/TsgcChartDataSource_Table.md)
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

    dsMatrix: TsgcChartDataSource_Table;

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

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  tmrSpectrum.Enabled := False;
  dsMatrix.Table := nil;
end;

{ ... truncated, see the full demo at Charts/Delphi/HeatmapLive/frmMain.pas }
```

