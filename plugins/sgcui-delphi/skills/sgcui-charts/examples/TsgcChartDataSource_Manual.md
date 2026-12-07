# TsgcChartDataSource_Manual - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/LiveLine** demo: the interface `uses` clause, the `TsgcChartDataSource_Manual` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_Manual](../reference/api/TsgcChartDataSource_Manual.md)
Source demo: `Charts/Delphi/LiveLine` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Spin,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_DataSource,
  sgcCharts_VCL;

    FSource: TsgcChartDataSource_Manual;
    dsLive: TsgcChartDataSource_Manual;

constructor TFeedThread.Create(aSource: TsgcChartDataSource_Manual;
  aRate: Integer);
begin
  FSource := aSource;
  FRate := aRate;
  FSeed := 12345;
  inherited Create(False);
end;

procedure TFeedThread.Execute;
var
  vLast, vNow: Cardinal;
  vDue, vStep: Double;
  vRate, vCount, i: Integer;
begin
  vLast := sgcChartTicks;
  vDue := 0;
  while not Terminated do
  begin
    Sleep(5);
    vRate := FRate;
    if vRate < 1 then
      vRate := 1;
    vNow := sgcChartTicks;
    vDue := vDue + Integer(vNow - vLast) / 1000 * vRate;
    vLast := vNow;
    vCount := Trunc(vDue);
    vDue := vDue - vCount;
    // never catch up more than a quarter of a second at once
    if vCount > vRate div 4 then
      vCount := vRate div 4;
    if vCount > 0 then
    begin
      vStep := 1 / vRate;
      // one throttled repaint notification per batch
      FSource.BeginUpdate;
      try
        for i := 0 to vCount - 1 do
        begin
          FX := FX + vStep;
          FSource.AppendValue(FX, 50 * Sin(2 * Pi * 0.25 * FX) + 12 *
            Sin(2 * Pi * 3.1 * FX) + 4 * DoNoise);
        end;
      finally
        FSource.EndUpdate;
      end;
      InterlockedExchangeAdd(FSent, vCount);
    end;
  end;
end;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // hidden switch used by the build verification: /snapshot <file.png>
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end;
  FFeed := TFeedThread.Create(dsLive, seRate.Value);
end;

```

