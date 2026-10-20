# TsgcChartSeries_Pie - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/PieDonut** demo: the interface `uses` clause, the `TsgcChartSeries_Pie` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Pie](../reference/api/TsgcChartSeries_Pie.md)
Source demo: `Charts/Delphi/PieDonut` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, SyncObjs, Variants, Math,
  // sgc
  sgcUICore_Theme, sgcUICore_Table, sgcCharts_Types, sgcCharts_Chart,
  sgcCharts_Interaction,
  sgcCharts_Series_Category, sgcCharts_Series_Pie, sgcCharts_DataSource,
  sgcCharts_DataSource_Table, sgcCharts_Renderer, sgcCharts_VCL;

    serPie: TsgcChartSeries_Pie;
    serDonut: TsgcChartSeries_Pie;

procedure TFormMain.tbOthersChange(Sender: TObject);
begin
  // slices below the threshold (a percent of the total) merge into Others
  serPie.OthersThreshold := tbOthers.Position;
  serDonut.OthersThreshold := tbOthers.Position;
  if tbOthers.Position = 0 then
    lblOthers.Caption := 'Others: off'
  else
    lblOthers.Caption := Format('Others below %d%%', [tbOthers.Position]);
end;

procedure TFormMain.cbLabelsChange(Sender: TObject);
begin
  // the combo items follow TsgcChartSliceLabels: none, inside, outside, auto
  serPie.Labels := TsgcChartSliceLabels(cbLabels.ItemIndex);
  serDonut.Labels := TsgcChartSliceLabels(cbLabels.ItemIndex);
end;

procedure TFormMain.chkExplodeClick(Sender: TObject);
begin
  serPie.ExplodeOnClick := chkExplode.Checked;
  serDonut.ExplodeOnClick := chkExplode.Checked;
end;

function TFormMain.DoSliceValue(aSeries: TsgcChartSeries_Pie;
  const aText: string): Double;
var
  vIndex: Integer;
begin
  vIndex := aSeries.IndexOfText(aText);
  if vIndex >= 0 then
    Result := aSeries.Slices[vIndex].Value
  else
    Result := -1;
end;

function TFormMain.DoFindSlice(aSeries: TsgcChartSeries_Pie;
  aSubIndex: Integer; out aX, aY: Double): Boolean;
var
  vRect: TsgcUIRect;
  vHit: TsgcChartHitInfo;
  vX, vY: Integer;
begin
  // scans the cell of the series (chart pixels of the last render) for a
  // position whose hit is the slice
  Result := False;
  aX := 0;
  aY := 0;
  vRect := Chart.SeriesAreaRect(aSeries);
  vY := Ceil(vRect.Top);
  while vY <= vRect.Bottom do
  begin
    vX := Ceil(vRect.Left);
    while vX <= vRect.Right do
    begin
      vHit := Chart.Interaction.HitTest(vX, vY);
      if (vHit.Series = aSeries) and (vHit.SubIndex = aSubIndex) then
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

procedure TFormMain.DoRunTest;
var
  vX, vY, vOld: Double;
  vIndex: Integer;
  vFrames, vVersion: Cardinal;
  vSVG, vPNGFile, vSVGFile: string;
  oRenderer: TsgcChartRenderer;
begin
  FTestLines := TStringList.Create;
  try
    FTestFailed := 0;
    chkLive.Checked := False;
    tmrLive.Enabled := False;
    // 1. the table feeds both series
    DoCheck('the table sources are bound to the demo table',
      (dsPie.GetTable <> nil) and (dsDonut.GetTable <> nil));
    DoCheck('the pie has one slice per table row', serPie.ItemCount = CS_ROWS);
    DoCheck('the donut has one slice per table row',
      serDonut.ItemCount = CS_ROWS);
    DoCheck('the pie reads Revenue and the donut reads Units',
      (DoSliceValue(serPie, 'Europe') = 310) and
      (DoSliceValue(serDonut, 'Europe') = 980));
    DoCheck('the chart painted on screen', DoWaitFrame(0, 5000));
    // 2. a grid edit reaches the series through the table listener
    vFrames := VCLChart.FrameCount;
    Grid.Cells[CS_COL_REVENUE, 2] := '355';
    GridSetEditText(Grid, CS_COL_REVENUE, 2, '355');
    DoCheck('a grid edit of Revenue moves the Europe slice to 355',
      DoSliceValue(serPie, 'Europe') = 355);
    DoCheck('the edit repaints the chart', DoWaitFrame(vFrames, 3000));
    // 3. a click on a slice explodes it (needs the on-screen geometry)
    chkExplode.Checked := True;
    vIndex := serPie.IndexOfText('Europe');
    DoCheck('a position of the Europe slice is found',
      DoFindSlice(serPie, vIndex, vX, vY));
    DoCheck('the Europe slice is not exploded yet',
      not TsgcChartPieSlice(serPie.Slices[vIndex]).Exploded);
    vFrames := VCLChart.FrameCount;
    DoMouse(WM_MOUSEMOVE, 0, vX, vY);
    DoMouse(WM_LBUTTONDOWN, MK_LBUTTON, vX, vY);
    DoMouse(WM_LBUTTONUP, 0, vX, vY);
    DoCheck('a click explodes the Europe slice',
      TsgcChartPieSlice(serPie.Slices[vIndex]).Exploded);
    DoCheck('the explode repaints the chart', DoWaitFrame(vFrames, 3000));
    // the mouse leaves the chart, so the hover tooltip is not drawn in the
    // headless renders below
    DoMouse(WM_MOUSEMOVE, 0, 2, 2);
    VCLChart.Perform(CM_MOUSELEAVE, 0, 0);
    // 4. Others grouping: 5% of the total merges the four small regions
    vSVG := DoRenderSVG;
    DoCheck('headless SVG without Others', (Pos('<svg', vSVG) > 0) and
      (Pos('Others', vSVG) = 0) and (Pos('Caribbean', vSVG) > 0));
    tbOthers.Position := 5;
    tbOthersChange(nil);
    vSVG := DoRenderSVG;
    DoCheck('a 5% threshold draws an Others slice', Pos('Others', vSVG) > 0);
    DoCheck('the legend lists four regions and Others',
      serPie.LegendItemCount = 5);
    // 5. label modes
    cbLabels.ItemIndex := 0;
    cbLabelsChange(nil);
    DoCheck('no labels: no percent label is drawn',
      (serPie.Labels = cslNone) and (Pos('%)', DoRenderSVG) = 0));
    cbLabels.ItemIndex := 1;
    cbLabelsChange(nil);
    DoCheck('inside labels are drawn', (serDonut.Labels = cslInside) and
      (Pos('%)', DoRenderSVG) > 0));
    cbLabels.ItemIndex := 3;
    cbLabelsChange(nil);
    DoCheck('automatic labels are drawn', (serPie.Labels = cslAuto) and
      (Pos('%)', DoRenderSVG) > 0));
    cbLabels.ItemIndex := 2;
    cbLabelsChange(nil);
    DoCheck('outside labels are drawn', (serPie.Labels = cslOutside) and
      (Pos('%)', DoRenderSVG) > 0));
    // 6. a renamed region replaces its slice
    Grid.Cells[CS_COL_REGION, CS_ROWS] := 'Iceland';
    GridSetEditText(Grid, CS_COL_REGION, CS_ROWS, 'Iceland');
    DoCheck('a renamed region replaces its slice',
      (serPie.IndexOfText('Iceland') >= 0) and
      (serPie.IndexOfText('Caribbean') < 0) and (serPie.ItemCount = CS_ROWS));
    // 7. one live tick changes the table once and both series follow
    vVersion := FTable.TableVersion;
    vOld := DoSliceValue(serPie, 'North America');
    tmrLiveTimer(nil);
    DoCheck('a live tick changes the table', FTable.TableVersion <> vVersion);
    DoCheck('a live tick moves the pie and the grid',
      (DoSliceValue(serPie, 'North America') <> vOld) and
      (Grid.Cells[CS_COL_REVENUE, 1] = DoFormatNumber(DoSliceValue(serPie,
      'North America'))));
    DoCheck('a live tick moves the donut',
      DoSliceValue(serDonut, 'North America') = FTable.GetNumber(0,
      CS_COL_UNITS));
    // 8. export from the control and headless PNG
    vPNGFile := ChangeFileExt(FTestFile, '.png');
    vSVGFile := ChangeFileExt(FTestFile, '.svg');
    DeleteFile(vPNGFile);
    DeleteFile(vSVGFile);
    VCLChart.SaveToPNG(vPNGFile);
    VCLChart.SaveToSVG(vSVGFile);
    DoCheck('SaveToPNG writes a PNG file', DoFileStarts(vPNGFile, 'PNG'));
    DoCheck('SaveToSVG writes an SVG file', DoFileStarts(vSVGFile, '<svg'));
    vPNGFile := ChangeFileExt(FTestFile, '') + '_headless.png';
    DeleteFile(vPNGFile);
    oRenderer := TsgcChartRenderer.Create(nil);
    try
      oRenderer.Chart := Chart;
      oRenderer.RenderToPNGFile(vPNGFile, CS_TEST_WIDTH, CS_TEST_HEIGHT);
    finally
      oRenderer.Free;
    end;
    DoCheck('the headless renderer writes a PNG file',
      DoFileStarts(vPNGFile, 'PNG'));
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestLines.Count,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

