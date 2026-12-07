# TsgcHTMLComponent_Chart - Example

Extracted from `DashboardUnit1.pas` in the **40.DataSnap/Server_Indy_HTTP_HTML** demo: the interface `uses` clause, the `TsgcHTMLComponent_Chart` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Chart](../reference/api/TsgcHTMLComponent_Chart.md)
Source demo: `40.DataSnap/Server_Indy_HTTP_HTML` (file `DashboardUnit1.pas`)

```pascal
uses
  Classes, SysUtils,
  // sgc
  sgcHTML_Component_LogViewer;

  oChart: TsgcHTMLComponent_Chart;

function BuildChartHTML(const aHistory: TStrings): string;
var
  oChart: TsgcHTMLComponent_Chart;
  vValues: array of Double;
  i: Integer;
begin
  oChart := TsgcHTMLComponent_Chart.Create(nil);
  try
    oChart.ChartID := 'dash-chart';
    oChart.ChartType := ctLine;
    oChart.ShowLegend := False;
    oChart.CSSHeight := '240';
    SetLength(vValues, aHistory.Count);
    for i := 0 to aHistory.Count - 1 do
    begin
      oChart.AddLabel(aHistory.Names[i]);
      vValues[i] := StrToIntDef(aHistory.ValueFromIndex[i], 0);
    end;
    oChart.AddDataset('Requests', vValues, '#3b82f6',
      'rgba(59,130,246,0.15)', True);
    Result := oChart.HTML;
  finally
    oChart.Free;
  end;
end;

```

