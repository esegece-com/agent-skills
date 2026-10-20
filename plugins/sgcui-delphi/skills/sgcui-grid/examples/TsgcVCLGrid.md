# TsgcVCLGrid - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Suite** demo: the interface `uses` clause, the `TsgcVCLGrid` instance declarations and the routines that use them.

API reference: [TsgcVCLGrid](../reference/api/TsgcVCLGrid.md)
Source demo: `Dashboard/Delphi/Suite` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL, sgcDashboard_AI, sgcDashboard_AI_VCL,
  sgcUICore_AI_VCL,
  // sgcGrid
  sgcGrid_VCL, sgcGrid_AI,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_VCL,
  // sgcMaps
  sgcMaps_Classes, sgcMaps_VCL,
  // sgcPDF
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerVCL,
  // sgcReports
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_VCL;

    gridOrders: TsgcVCLGrid;

procedure TFormMain.DoLoadOrders;
var
  i: Integer;
  vOrder: string;
begin
  // 24 orders with fixed values, so /test knows the expected row counts
  gridOrders.Data.BeginUpdate;
  try
    gridOrders.Data.Clear;
    // values by column index: order, region, product, quantity, amount
    for i := 0 to CS_ORDERS - 1 do
    begin
      vOrder := Format('SO-%d', [1001 + i]);
      gridOrders.Data.AppendRow(vOrder, [vOrder, CS_REGIONS[i mod 3],
        CS_PRODUCTS[i mod 4], DoOrderQuantity(i), DoOrderAmount(i)]);
    end;
  finally
    gridOrders.Data.EndUpdate;
  end;
end;

procedure TFormMain.DoRunTest;
var
  i, vRows, vTotal: Integer;
  vGrid, vKPI: Boolean;
begin
  FTestLines := TStringList.Create;
  try
    FTestCount := 0;
    FTestFailed := 0;
    // freeze the KPI cards, so the values read back below do not move
    tmrFeed.Enabled := False;
    vTotal := gridOrders.Data.RowCount;
    DoCheck('the orders grid shows its 24 rows', (vTotal = CS_ORDERS) and
      (gridOrders.Data.ViewCount = CS_ORDERS));
    DoCheck('the query bar drives TsgcVCLDashboardAI',
      QueryBar.Target = DashboardAI);
    DoCheck('no provider: the dashboard routes with its rule router',
      DashboardAI.Provider = nil);
    DoCheck('no provider: the grid answers with its rule parser',
      GridAI.Provider = nil);
    DoCheck('the bar suggests the grid question',
      QueryBar.Suggestions.IndexOf(CS_GRID_QUESTION) >= 0);
    DoCheck('the bar suggests the KPI question',
      QueryBar.Suggestions.IndexOf(CS_KPI_QUESTION) >= 0);
    DashboardAI.CollectTiles;
    DoCheck('three tiles take questions (orders grid and two KPI cards)',
      DashboardAI.Tiles.Count = 3);
    DoCheck('the orders tile starts below the visible area',
      not DoTileInView(tileOrders));
    DoCheck('nothing to undo before the first answer',
      not DashboardAI.CanUndo);

    // a grid question: routed to the orders tile, the grid filtered, the
    // tile scrolled into view and the grid focused
    if QueryBar.Edit.CanFocus then
      QueryBar.Edit.SetFocus;
    QueryBar.Text := CS_GRID_QUESTION;
    DoCheck('the bar asks the grid question', QueryBar.Ask);
    DoCheck('the grid question finishes', DoWaitIdle);
    FTestLines.Add('INFO grid: ' + StringReplace(Trim(QueryBar.Explanation),
      sLineBreak, '; ', [rfReplaceAll]));
    DoCheck('the grid question is routed to the orders tile',
      Assigned(DashboardAI.LastTile) and (DashboardAI.LastTile.Tile =
      tileOrders) and (DashboardAI.LastTile.Kind = datkGrid));
    vRows := DoCountOrders('Europe', 1000);
    DoCheck(Format('the grid keeps the %d Europe orders above 1000', [vRows]),
      (vRows > 0) and (gridOrders.Data.ViewCount = vRows));
    DoCheck('the orders tile is scrolled into view',
      DoTileInView(tileOrders));
    DoCheck('the orders grid has the focus', ActiveControl = gridOrders);
    DoCheck('the bar shows the explanation of the grid engine',
      (QueryBar.Explanation <> '') and (QueryBar.Explanation =
      GridAI.LastExplanation));
    DoCheck('Undo is possible after the grid answer', DashboardAI.CanUndo);

    // a KPI question: answered locally from the card, no provider call
    QueryBar.Text := CS_KPI_QUESTION;
    DoCheck('the bar asks the KPI question', QueryBar.Ask);
    DoCheck('the KPI question finishes', DoWaitIdle);
    FTestLines.Add('INFO kpi: ' + QueryBar.Explanation);
    DoCheck('the KPI question is routed to the Latency card',
      Assigned(DashboardAI.LastTile) and (DashboardAI.LastTile.Tile =
      tileLatency) and (DashboardAI.LastTile.Kind = datkKPI));
    DoCheck('the explanation is the value of the card',
      Pos(kpiLatency.Title + ': ' + kpiLatency.Value,
      QueryBar.Explanation) = 1);
    DoCheck('the explanation names the trend of the card',
      Pos(kpiLatency.TrendValue, QueryBar.Explanation) > 0);
    DoCheck('still no provider: the KPI answer is local',
      (DashboardAI.Provider = nil) and (GridAI.Provider = nil));
    DoCheck('the Latency tile is scrolled into view',
      DoTileInView(tileLatency));
    DoCheck('the KPI answer leaves the grid filtered',
      gridOrders.Data.ViewCount = vRows);
    DoCheck('Undo still goes to the grid engine', DashboardAI.CanUndo);

    // Undo through the routed grid engine
    QueryBar.Undo;
    DoCheck('Undo shows every order again',
      gridOrders.Data.ViewCount = vTotal);
    // nothing remains after this Undo, so the line is empty
    DoCheck('Undo shows the restored explanation, empty when nothing remains',
      (QueryBar.Explanation = DashboardAI.LastExplanation) and
      (QueryBar.Explanation = ''));
    DoCheck('nothing left to undo', not DashboardAI.CanUndo);

    // every suggestion of the bar is answered, by the grid or by a KPI card
    vGrid := False;
    vKPI := False;
    for i := 0 to QueryBar.Suggestions.Count - 1 do
    begin
      QueryBar.Text := QueryBar.Suggestions[i];
      DoCheck('the bar asks suggestion ' + IntToStr(i + 1), QueryBar.Ask and
        DoWaitIdle);
      DoCheck('suggestion ' + IntToStr(i + 1) + ' is answered',
        Assigned(DashboardAI.LastTile) and (DashboardAI.LastError = '') and
        (QueryBar.Explanation <> ''));
      if Assigned(DashboardAI.LastTile) then
      begin
        FTestLines.Add('INFO ' + QueryBar.Suggestions[i] + ' -> ' +
          DashboardAI.LastTile.Title + ': ' +
          StringReplace(Trim(QueryBar.Explanation), sLineBreak, '; ',
          [rfReplaceAll]));
        if DashboardAI.LastTile.Kind = datkKPI then
          vKPI := True
        else if DashboardAI.LastTile.Tile = tileOrders then
          vGrid := True;
      end;
    end;
    DoCheck('the suggestions reach the grid tile and the KPI cards',
      vGrid and vKPI);
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestCount,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

