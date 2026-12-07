# TsgcChartSeries_FastLine - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/LiveLine** demo: the interface `uses` clause, the `TsgcChartSeries_FastLine` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_FastLine](../reference/api/TsgcChartSeries_FastLine.md)
Source demo: `Charts/Delphi/LiveLine` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Spin,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_DataSource,
  sgcCharts_VCL;

    serLive: TsgcChartSeries_FastLine;

procedure TFormMain.tmrStatsTimer(Sender: TObject);
var
  vFrames: Cardinal;
begin
  vFrames := VCLChart.FrameCount;
  lblFPS.Caption := Format('%d fps', [Integer(vFrames - FLastFrames)]);
  FLastFrames := vFrames;
  if FFeed <> nil then
    lblPoints.Caption := FormatFloat('#,##0', FFeed.TakeSent) + ' points/s';
  lblBuffer.Caption := FormatFloat('#,##0', serLive.Buffer.Count) +
    ' points in the buffer';
end;

```

