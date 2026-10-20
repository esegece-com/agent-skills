# TsgcChartSeries_Scatter - Example

Extracted from `PMO_Mod_Portfolio.pas` in the **Suite/Delphi/Portfolio** demo: the interface `uses` clause, the `TsgcChartSeries_Scatter` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Scatter](../reference/api/TsgcChartSeries_Scatter.md)
Source demo: `Suite/Delphi/Portfolio` (file `PMO_Mod_Portfolio.pas`)

```pascal
uses
  Windows, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls, ExtCtrls,
  Math,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme,
  sgcDashboard_KPI, sgcDashboard_KPI_VCL, sgcDashboard_VCL,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Axis, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Treemap, sgcCharts_Drawing,
  sgcCharts_Interaction, sgcCharts_VCL,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_VCL,
  sgcMaps_Classes, sgcMaps_VCL,
  // demo
  UIDemo_Module, UIDemo_Sim, PMO_Data, PMO_App;

    serLegend1: TsgcChartSeries_Scatter;
    serLegend2: TsgcChartSeries_Scatter;
    serLegend3: TsgcChartSeries_Scatter;
    serBubble1: TsgcChartSeries_Scatter;
    serBubble2: TsgcChartSeries_Scatter;
    serBubble3: TsgcChartSeries_Scatter;
    serBubble4: TsgcChartSeries_Scatter;
    serBubble5: TsgcChartSeries_Scatter;
    serBubble6: TsgcChartSeries_Scatter;
    serBubble7: TsgcChartSeries_Scatter;
    serBubble8: TsgcChartSeries_Scatter;
    serBubble9: TsgcChartSeries_Scatter;
    serBubble10: TsgcChartSeries_Scatter;
    serBubble11: TsgcChartSeries_Scatter;
    serBubble12: TsgcChartSeries_Scatter;

procedure TModPortfolio.DoEnsureBuilt;

  procedure DoBox(aIndex: Integer; aPanel: TPanel; aName, aSub: TLabel;
    aGauge: TsgcVCLRadialGauge; aBottom: TPanel;
    aRing: TsgcVCLProgressRingGauge; aInfo: TLabel);
  begin
    FBoxes[aIndex].Panel := aPanel;
    FBoxes[aIndex].Name := aName;
    FBoxes[aIndex].Sub := aSub;
    FBoxes[aIndex].Gauge := aGauge;
    FBoxes[aIndex].Bottom := aBottom;
    FBoxes[aIndex].Ring := aRing;
    FBoxes[aIndex].Info := aInfo;
  end;

var
  i: Integer;
begin
  // the map layer and the data need a parent window: the shell parents the
  // frame right after Create and before the first ApplyTheme
  if FLoaded or not Assigned(Parent) then
    Exit;
  FLoaded := True;
  DoBox(0, pnlProgramme1, lblProgName1, lblProgSub1, gauHealth1, pnlProgBottom1,
    gauProgress1, lblProgInfo1);
  DoBox(1, pnlProgramme2, lblProgName2, lblProgSub2, gauHealth2, pnlProgBottom2,
    gauProgress2, lblProgInfo2);
  DoBox(2, pnlProgramme3, lblProgName3, lblProgSub3, gauHealth3, pnlProgBottom3,
    gauProgress3, lblProgInfo3);
  DoLayoutHealth;
  FSerLegend[0] := serLegend1;
  FSerLegend[1] := serLegend2;
  FSerLegend[2] := serLegend3;
  // one series per project, in the order of the projects
  SetLength(FSerBubbles, 0);
  for i := 0 to ComponentCount - 1 do
    if (Components[i] is TsgcChartSeries_Scatter) and
      not TsgcChartSeries_Scatter(Components[i]).ShowInLegend then
    begin
      SetLength(FSerBubbles, Length(FSerBubbles) + 1);
      FSerBubbles[High(FSerBubbles)] := TsgcChartSeries_Scatter(Components[i]);
    end;
  // quadrants: high value / high risk
  FLineValue := chtBubbleData.Drawings.Items[0];
  FLineRisk := chtBubbleData.Drawings.Items[1];
  FMapTheme := -1;
  DoMapLayer;
  DoRefresh;
end;

procedure TModPortfolio.DoLoadBubble;
var
  oData: TPMOData;
  g, p, vMaxBudget, vMaxRisk, vRisk, vSize: Integer;
  vRisks: array of Integer;
  i, j, vTmp: Integer;
begin
  oData := PMOData;
  // one series per programme for the legend only
  for g := 0 to PMO_PROGRAMMES - 1 do
  begin
    FSerLegend[g].Title := oData.Programmes[g].Name;
    FSerLegend[g].Color := oData.Programmes[g].Color;
  end;
  vMaxBudget := 1;
  vMaxRisk := 1;
  SetLength(vRisks, oData.ProjectCount);
  for p := 0 to oData.ProjectCount - 1 do
  begin
    vMaxBudget := Max(vMaxBudget, oData.Projects[p].BudgetK);
    vRisks[p] := oData.ProjectRiskScore(p);
    vMaxRisk := Max(vMaxRisk, vRisks[p]);
  end;
  // a project added by the wizard gets its own series
  while Length(FSerBubbles) < oData.ProjectCount do
  begin
    p := Length(FSerBubbles);
    SetLength(FSerBubbles, p + 1);
    FSerBubbles[p] := TsgcChartSeries_Scatter.Create(Self);
    FSerBubbles[p].ShowInLegend := False;
    FSerBubbles[p].Markers.Shape := cmsCircle;
    FSerBubbles[p].Chart := chtBubbleData;
  end;
  for p := 0 to oData.ProjectCount - 1 do
  begin
    FSerBubbles[p].Title := oData.Projects[p].Code + ' ' +
      oData.Projects[p].Name;
    FSerBubbles[p].Color := oData.Programmes[oData.Projects[p].Programme].Color;
    vSize := 10 + Round(30 * Sqrt(oData.Projects[p].BudgetK / vMaxBudget));
    FSerBubbles[p].Markers.Size := vSize;
    FSerBubbles[p].Clear;
    FSerBubbles[p].AddXY(oData.Projects[p].ValueScore, vRisks[p]);
  end;
  chtBubbleData.Axes.Items[1].Maximum := ((vMaxRisk * 12) div 100 + 1) * 10;
  // the median risk splits the quadrants
  for i := 1 to Length(vRisks) - 1 do
  begin
    j := i;
    while (j > 0) and (vRisks[j] < vRisks[j - 1]) do
    begin
      vTmp := vRisks[j];
      vRisks[j] := vRisks[j - 1];
      vRisks[j - 1] := vTmp;
      Dec(j);
    end;
  end;
  vRisk := vRisks[Length(vRisks) div 2];
  FLineRisk.Y1 := vRisk;
end;

```

