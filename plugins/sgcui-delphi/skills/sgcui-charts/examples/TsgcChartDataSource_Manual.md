# TsgcChartDataSource_Manual - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/FMXMobile** demo: the interface `uses` clause, the `TsgcChartDataSource_Manual` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_Manual](../reference/api/TsgcChartDataSource_Manual.md)
Source demo: `Charts/Delphi/FMXMobile` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.SyncObjs, System.Math, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.StdCtrls, FMX.TabControl, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_DataSource,
  sgcCharts_FMX;

    FSource: TsgcChartDataSource_Manual;
    dsLive: TsgcChartDataSource_Manual;

constructor TFeedThread.Create(aSource: TsgcChartDataSource_Manual;
  aRate: Integer);
begin
  FSource := aSource;
  FRate := aRate;
  FActive := True;
  FSeed := 12345;
  inherited Create(False);
end;

procedure TFeedThread.Execute;
var
  vLast, vNow: Cardinal;
  vDue, vStep: Double;
  vCount, i: Integer;
begin
  vLast := sgcChartTicks;
  vDue := 0;
  vStep := 1 / FRate;
  while not Terminated do
  begin
    Sleep(5);
    vNow := sgcChartTicks;
    if not FActive then
    begin
      // paused: the feed time stands still
      vLast := vNow;
      vDue := 0;
      Continue;
    end;
    vDue := vDue + Integer(vNow - vLast) / 1000 * FRate;
    vLast := vNow;
    vCount := Trunc(vDue);
    vDue := vDue - vCount;
    // never catch up more than a quarter of a second at once
    if vCount > FRate div 4 then
      vCount := FRate div 4;
    if vCount > 0 then
    begin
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
      TInterlocked.Add(FSent, vCount);
    end;
  end;
end;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  DoLoadCandles;
  // hidden switch used by the build verification: /snapshot <file.png>
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end;
  FFeed := TFeedThread.Create(dsLive, CS_FEED_RATE);
end;

```

