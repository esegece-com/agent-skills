# TsgcChartSeries_OHLC - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/Candlestick** demo: the interface `uses` clause, the `TsgcChartSeries_OHLC` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_OHLC](../reference/api/TsgcChartSeries_OHLC.md)
Source demo: `Charts/Delphi/Candlestick` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart,
  sgcCharts_Series,
  sgcCharts_DataSource, sgcCharts_DataSource_CSV, sgcCharts_VCL;

    serOHLC: TsgcChartSeries_OHLC;

procedure TFormMain.DoLoadData;
var
  oStream: TResourceStream;
  oAxis: TsgcChartAxis;
  i: Integer;
  vMax: Double;
begin
  oStream := TResourceStream.Create(HInstance, 'SGC_SAMPLE_OHLCV', RT_RCDATA);
  try
    // the same CSV feeds both price series: bind, load, bind the next one
    csvPrices.Series := serOHLC;
    csvPrices.LoadFromStream(oStream);
    oStream.Position := 0;
    csvPrices.Series := serCandles;
    csvPrices.LoadFromStream(oStream);
    oStream.Position := 0;
    csvVolume.LoadFromStream(oStream);
  finally
    oStream.Free;
  end;

  // the volume bars use the lowest quarter of the plot: the right axis
  // shows four times the highest volume
  vMax := 0;
  for i := 0 to serVolume.Buffer.Count - 1 do
    if serVolume.Buffer.Y[i] > vMax then
      vMax := serVolume.Buffer.Y[i];
  oAxis := Chart.FindAxis('Volume');
  if (oAxis <> nil) and (vMax > 0) then
  begin
    oAxis.Automatic := False;
    oAxis.Minimum := 0;
    oAxis.Maximum := vMax * 4;
  end;
  serVolume.Color := sgcUIARGB(90, 128, 140, 160);

  lblInfo.Caption := Format('%d daily candles loaded from the embedded CSV',
    [serCandles.OHLCBuffer.Count]);
end;

procedure TFormMain.rgStyleClick(Sender: TObject);
begin
  Chart.BeginUpdate;
  try
    serCandles.Visible := rgStyle.ItemIndex = 0;
    serOHLC.Visible := rgStyle.ItemIndex = 1;
  finally
    Chart.EndUpdate;
  end;
end;

```

