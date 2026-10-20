# TsgcFMXToolbar - Example

Extracted from `RTL_MainFMX.pas` in the **Suite/Delphi/RightToLeftFMX** demo: the interface `uses` clause, the `TsgcFMXToolbar` instance declarations and the routines that use them.

API reference: [TsgcFMXToolbar](../reference/api/TsgcFMXToolbar.md)
Source demo: `Suite/Delphi/RightToLeftFMX` (file `RTL_MainFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Objects,
  FMX.Layouts, FMX.StdCtrls, FMX.Edit, FMX.ListBox,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX,
  sgcNavigation_Model, sgcNavigation_FMX, sgcToolbar_Model, sgcToolbar_FMX,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_FMX,
  sgcPivotGrid_Types, sgcPivotGrid_Fields, sgcPivotGrid_Engine,
  sgcPivotGrid_FMX,
  sgcEditors_Types, sgcEditors_FMX_Value, sgcEditors_FMX_Date,
  sgcEditors_FMX_Token,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Axis, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Pie, sgcCharts_FMX,
  sgcDashboard_KPI, sgcDashboard_KPI_FMX, sgcDashboard_FMX,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_FMX,
  sgcPlanner_Const, sgcPlanner_DateUtils, sgcPlanner_TimeScale,
  sgcPlanner_Data, sgcPlanner_View, sgcPlanner_FMX, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_FMX, sgcPlanner_Gantt, sgcPlanner_Gantt_FMX,
  sgcPlanner_Kanban, sgcPlanner_Kanban_FMX,
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_FMX,
  sgcWizard_Model, sgcWizard_FMX,
  sgcMaps_Classes, sgcMaps_FMX,
  sgcPDF_Shaping, sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerFMX,
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_FMX,
  // demo
  RTL_Text;

    tbMain: TsgcFMXToolbar;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  // /highcontrast forces high contrast before the form is themed; without
  // it the Windows high contrast setting rules
  if FindCmdLineSwitch('highcontrast') then
    sgcUISetHighContrastMode(uhmOn);
  // follow Windows live: high contrast switched on or off
  sgcUIRegisterControl(Self, DoApplicationChange);
  FCharts := TList.Create;
  FPageIndex := 0;
  ClientWidth := CS_CLIENT_W;
  ClientHeight := CS_CLIENT_H;
  FPageW := CS_CLIENT_W - CS_NAV_W;
  FPages[0] := pnlPageGrid;
  FPages[1] := pnlPagePivot;
  FPages[2] := pnlPageEditors;
  FPages[3] := pnlPageCharts;
  FPages[4] := pnlPageDashboard;
  FPages[5] := pnlPageGauges;
  FPages[6] := pnlPageScheduler;
  FPages[7] := pnlPageGantt;
  FPages[8] := pnlPageKanban;
  FPages[9] := pnlPageDiagram;
  FPages[10] := pnlPageMap;
  FPages[11] := pnlPagePDF;
  FPages[12] := pnlPageReport;
  FItemBack := tbMain.Items.Items[0];
  FItemForward := tbMain.Items.Items[1];
  FItemPage := tbMain.Items.Items[8];
  FUpdating := True;
  try
    // FireMonkey: a styled item reads the reading direction of the form
    // once, when it takes its style; a combo box created in code styles
    // its items as they are added, the designed one only when they are
    // first painted, so the combo and its items take their style now,
    // before the form is shown
    cbxLang.ApplyStyleLookup;
    for i := 0 to cbxLang.Count - 1 do
      cbxLang.ListItems[i].ApplyStyleLookup;
    cbxLang.ItemIndex := 0;
    cbxDir.Items.Add('');
    cbxDir.Items.Add('');
    cbxDir.ItemIndex := 0;
  finally
    FUpdating := False;
  end;
  DoApply;
  if (ParamCount >= 2) and (SameText(ParamStr(1), '/snapshot') or
    SameText(ParamStr(1), '/allshots')) then
  begin
    Position := TFormPosition.Designed;
    Left := 0;
    Top := 0;
    FShotTimer := TTimer.Create(Self);
    FShotTimer.Interval := 500;
    FShotTimer.OnTimer := OnShotTimer;
    FShotTimer.Enabled := True;
  end;
end;

procedure TFormMain.DoLoadBody;
var
  i: Integer;
begin
  FData := TComponent.Create(nil);

  // toolbar: the arrow glyphs stay as drawn unless MirrorGlyph is set
  FItemBack.Caption := Tx(txBack);
  FItemForward.Caption := Tx(txForward);
  tbMain.Items.Items[3].Caption := Tx(txRefresh);
  tbMain.Items.Items[4].Caption := Tx(txExport);
  tbMain.Items.Items[6].Caption := Tx(txWizard);

  // navigation: the application docks it to the start side
  navPages.Align := SideAlign;
  for i := 0 to CS_PAGE_COUNT - 1 do
    navPages.Items.Items[i].Caption := TxItem(txPages, i);

  DoLoadGrid;
  DoLoadPivot;
  DoLoadEditors;
  DoLoadCharts;
  DoLoadDashboard;
  DoLoadGauges;
  DoLoadScheduler;
  DoLoadGantt;
  DoLoadKanban;
  DoLoadDiagram;
  DoLoadMap;
  DoLoadPDF;
  DoLoadReport;
  DoApplyMirror;
end;

```

