# TsgcFMXWizard - Example

Extracted from `RTL_MainFMX.pas` in the **Suite/Delphi/RightToLeftFMX** demo: the interface `uses` clause, the `TsgcFMXWizard` instance declarations and the routines that use them.

API reference: [TsgcFMXWizard](../reference/api/TsgcFMXWizard.md)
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

  oWizard: TsgcFMXWizard;

function TFormMain.DoCreateWizard: TForm;
var
  oRoot: TRectangle;
  oWizard: TsgcFMXWizard;
  oPage: TsgcFMXWizardPage;
  oForm: TForm;
  vY: Single;
  i: Integer;

  procedure DoAdd(aControl: TControl; aTop, aBottom, aHeight: Single);
  begin
    // top aligned controls stack in the order of their Position.Y
    aControl.Parent := oPage;
    aControl.Position.Y := vY;
    aControl.Align := TAlignLayout.Top;
    aControl.Height := aHeight;
    aControl.Margins.Rect := RectF(24, aTop, 24, aBottom);
    vY := vY + 1000;
  end;

  procedure DoText(const aText: string; aTop, aHeight: Single);
  var
    oLabel: TLabel;
  begin
    oLabel := TLabel.Create(oForm);
    oLabel.WordWrap := True;
    oLabel.TextSettings.HorzAlign := TTextAlign.Leading;
    oLabel.Text := aText;
    DoAdd(oLabel, aTop, 4, aHeight);
  end;

  procedure DoEdit(const aText: string);
  var
    oEdit: TEdit;
  begin
    oEdit := TEdit.Create(oForm);
    oEdit.Text := aText;
    DoAdd(oEdit, 4, 4, 26);
  end;

begin
  oForm := TForm.CreateNew(Self);
  Result := oForm;
  Result.BiDiMode := BiDiMode;
  Result.Caption := Tx(txWizard);
  Result.Position := TFormPosition.MainFormCenter;
  Result.ClientWidth := 820;
  Result.ClientHeight := 520;
  oRoot := TRectangle.Create(Result);
  oRoot.Parent := Result;
  oRoot.Align := TAlignLayout.Client;
  oRoot.Fill.Color := TAlphaColors.White;
  oRoot.Stroke.Kind := TBrushKind.None;
  FWizardRoot := oRoot;
  oWizard := TsgcFMXWizard.Create(Result);
  oWizard.Parent := oRoot;
  oWizard.Align := TAlignLayout.Client;
  oWizard.StepperPosition := wspLeft;
  oWizard.ShowCancel := True;
  oWizard.BackCaption := TxItem(txWizButtons, 0);
  oWizard.NextCaption := TxItem(txWizButtons, 1);
  oWizard.FinishCaption := TxItem(txWizButtons, 2);
  oWizard.CancelCaption := TxItem(txWizButtons, 3);
  for i := 0 to 3 do
  begin
    oPage := oWizard.AddPage(TxItem(txWizPages, i), Result);
    if i = 0 then
    begin
      vY := 0;
      DoText(Tx(txWizHint), 24, 44);
      DoText(Tx(txColCustomer), 8, 22);
      DoEdit(TxItem(txCustomers, 4));
      DoText(Tx(txColCity), 12, 22);
      DoEdit(TxItem(txCities, 4));
    end;
  end;
  oWizard.GoToPage(0);
  if sgcUIHighContrastActive then
  begin
    oRoot.Fill.Color := sgcUIThemeColors(utHighContrast).Background;
    sgcUIApplyThemeToForm(Result, utHighContrast);
  end;
end;

```

