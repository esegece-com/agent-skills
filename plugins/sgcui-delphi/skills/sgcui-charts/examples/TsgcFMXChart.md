# TsgcFMXChart - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BusinessChartsFMX** demo: the interface `uses` clause, the `TsgcFMXChart` instance declarations and the routines that use them.

API reference: [TsgcFMXChart](../reference/api/TsgcFMXChart.md)
Source demo: `Charts/Delphi/BusinessChartsFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Math, FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  FMX.TabControl, FMX.ListBox, FMX.Controls.Presentation, Data.DB,
  Datasnap.DBClient, {$IFDEF MSWINDOWS}MidasLib, {$ENDIF}
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Business, sgcCharts_Annotation, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_FMX;

    FMXLive: TsgcFMXChart;
    FMXBubble: TsgcFMXChart;
    FMXBoxPlot: TsgcFMXChart;
    FMXWaterfall: TsgcFMXChart;

function TFormMain.DoActiveChart: TsgcFMXChart;
begin
  if tcCharts.ActiveTab = tiBubble then
    Result := FMXBubble
  else if tcCharts.ActiveTab = tiBoxPlot then
    Result := FMXBoxPlot
  else if tcCharts.ActiveTab = tiWaterfall then
    Result := FMXWaterfall
  else
    Result := FMXLive;
end;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  tmrSnapshot.Enabled := False;
  FMXLive.SaveToPNG(FSnapshotFile);
  // the other tabs as <file>_1.png, <file>_2.png and <file>_3.png
  FMXBubble.SaveToPNG(ChangeFileExt(FSnapshotFile, '_1.png'));
  FMXBoxPlot.SaveToPNG(ChangeFileExt(FSnapshotFile, '_2.png'));
  FMXWaterfall.SaveToPNG(ChangeFileExt(FSnapshotFile, '_3.png'));
  Close;
end;

```

