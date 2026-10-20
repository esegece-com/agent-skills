# TsgcPivotChartTable - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/PivotChart** demo: the interface `uses` clause, the `TsgcPivotChartTable` instance declarations and the routines that use them.

API reference: [TsgcPivotChartTable](../reference/api/TsgcPivotChartTable.md)
Source demo: `PivotGrid/Delphi/PivotChart` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math, Variants,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Table, sgcUICore_Print, sgcUIPDF_Export,
  sgcPivotGrid_Types, sgcPivotGrid_Fields, sgcPivotGrid_Engine,
  sgcPivotGrid_VCL, sgcPivotGrid_FieldList, sgcPivotGrid_FieldList_VCL,
  sgcPivotGrid_ChartTable,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Pie,
  sgcCharts_TableLink, sgcCharts_Editor, sgcCharts_Editor_VCL, sgcCharts_VCL;

    ChartTable: TsgcPivotChartTable;

procedure TFormMain.DoCheckBuild;
var
  vSettings: IsgcUIChartSettings;
  vChart: IsgcUIChartTable;
  vLabels, s, k: Integer;
  vValue: Variant;
  vCell, vY: Double;
  vAll: Boolean;
begin
  vSettings := TableLink;
  DoCheck('the chart table is bound to the engine of the pivot grid',
    (ChartTable.PivotGrid = PivotGrid) and
    (ChartTable.Engine = PivotGrid.Pivot) and
    (PivotGrid.Pivot.ChartTableCount = 1) and
    (PivotGrid.Pivot.ChartTables[0] = ChartTable));
  DoCheck('the table link is the chart settings provider of the chart table',
    (TableLink.Table = ChartTable) and
    (Pointer(ChartTable.ChartSettings) = Pointer(vSettings)));
  DoCheck('the field buttons are the bar layout of a field list on the pivot',
    (FieldBar.Layout = pvlBar) and (FieldBar.PivotGrid = PivotGrid) and
    (DoBarModel.Engine = PivotGrid.Pivot) and (FieldList.Layout = pvlPanel));
  DoCheck('the chart starts at the region level: 5 categories, 6 series',
    DoWaitShape(CS_SERIES, CS_CATEGORIES));
  DoCheck('the categories are the regions',
    (TableLink.Categories.IndexOf('Europe') >= 0) and
    (TableLink.Categories.IndexOf('Oceania') >= 0));
  DoCheck('the measures are the groups of the chart table',
    Supports(ChartTable, IsgcUIChartTable, vChart) and
    (vChart.ChartGroupCount = 2) and (vChart.ChartGroupName(0) = 'Sales') and
    (vChart.ChartGroupName(1) = 'Units'));
  // every point is the cell of the chart table (series = value columns)
  vAll := Assigned(vChart);
  if vAll then
  begin
    ChartTable.TableLock;
    try
      vLabels := 0;
      while (vLabels < ChartTable.TableColCount) and
        (vChart.ChartColGroup(vLabels) < 0) do
        Inc(vLabels);
      vAll := ChartTable.TableColCount = vLabels + CS_SERIES;
      for s := 0 to TableLink.SeriesCount - 1 do
      begin
        if TableLink.Series[s].Title <> ChartTable.TableColName(vLabels + s)
        then
          vAll := False;
        for k := 0 to TableLink.Categories.Count - 1 do
        begin
          vValue := ChartTable.TableValue(k, vLabels + s);
          vY := DoSeriesY(s, k);
          if VarIsNull(vValue) or VarIsEmpty(vValue) or IsNan(vY) then
            vAll := False
          else
          begin
            vCell := vValue;
            if Abs(vY - vCell) > 0.005 then
              vAll := False;
          end;
        end;
      end;
    finally
      ChartTable.TableUnlock;
    end;
  end;
  DoCheck('every point equals its cell of the chart table', vAll);
end;

procedure TFormMain.DoCheckShaping;
begin
  TableLink.SeriesKind := tlkBar;
  TableLink.SeriesBy := tlsRows;
  DoCheck('series by rows: one series per region, the columns as categories',
    DoWaitShape(CS_CATEGORIES, CS_SERIES));
  TableLink.SeriesBy := tlsColumns;
  TableLink.TopCount := 3;
  DoCheck('top 3 keeps the three largest regions',
    DoWaitShape(CS_SERIES, 3));
  TableLink.TopCount := 0;
  ChartTable.RowTotals := True;
  DoCheck('the grand total row adds a category',
    DoWaitShape(CS_SERIES, CS_CATEGORIES + 1));
  ChartTable.ColumnTotals := True;
  DoCheck('the grand total columns add one series per measure',
    DoWaitShape(CS_SERIES + 2, CS_CATEGORIES + 1));
  TableLink.SeriesKind := tlkPie;
  DoCheck('a pie leaves the grand totals out', DoWaitShape(1, -1) and
    (TableLink.Series[0] is TsgcChartSeries_Pie) and
    (TsgcChartSeries_Pie(TableLink.Series[0]).ItemCount = CS_CATEGORIES));
  TableLink.SeriesKind := tlkBar;
  ChartTable.RowTotals := False;
  ChartTable.ColumnTotals := False;
  TableLink.DataLabels := True;
  TableLink.DataLabelFormat := '#,##0';
  DoCheck('data labels: one label per bar',
    DoWaitShape(CS_SERIES, CS_CATEGORIES) and
    (Chart.Annotations.Count = CS_SERIES * CS_CATEGORIES));
  TableLink.DataLabels := False;
  TableLink.DataLabelFormat := '';
  DoCheck('no labels once data labels are off',
    DoWaitShape(CS_SERIES, CS_CATEGORIES) and (Chart.Annotations.Count = 0));
end;

procedure TFormMain.DoCheckDesigner;
var
  vModel: TsgcChartEditorModel;
  i: Integer;
  vRead: Boolean;
begin
  // what OK in the chart designer does, without the modal window
  vModel := TsgcChartEditorModel.Create;
  try
    vModel.LoadLink(TableLink);
    vRead := (vModel.Link = TableLink) and (vModel.LinkKind = tlkBar) and
      vModel.HasTotals and (vModel.GroupCount = 2);
    for i := 0 to vModel.GroupCount - 1 do
      if vModel.Groups[i].Name = 'Units' then
      begin
        vModel.Groups[i].Kind := tlkLine;
        vModel.Groups[i].SecondaryAxis := True;
      end
      else
      begin
        vModel.Groups[i].Kind := tlkBar;
        vModel.Groups[i].SecondaryAxis := False;
      end;
    DoCheck('the designer reads the link, the totals and the measures', vRead);
    vModel.LinkKind := tlkCombo;
    vModel.DataLabels := True;
    vModel.DataLabelFormat := '#,##0';
    vModel.RowTotals := True;
    vModel.Apply(Chart);
  finally
    vModel.Free;
  end;
  DoSyncControls;
  DoCheck('Apply of the designer sets the kind, the labels and the totals',
    (TableLink.SeriesKind = tlkCombo) and TableLink.DataLabels and
    (TableLink.DataLabelFormat = '#,##0') and ChartTable.RowTotals and
    (cboKind.ItemIndex = Ord(tlkCombo)));
  DoCheck('Apply of the designer puts Units on the secondary axis',
    Assigned(TableLink.Groups.Find('Units')) and
    TableLink.Groups.Find('Units').SecondaryAxis and
    DoWaitShape(CS_SERIES, CS_CATEGORIES + 1) and
    Assigned(Chart.FindAxis(CS_SECONDARY_AXIS)) and
    (Chart.Annotations.Count > 0));
end;

procedure TFormMain.DoCheckLayout;
var
  vJSON, vLayout, vTitle, vTitles, vCategories: string;
begin
  vTitle := Chart.Title.Text;
  vTitles := DoSeriesTitles;
  vCategories := TableLink.Categories.Text;
  vLayout := PivotGrid.SaveLayoutToString;
  DeleteFile(DoFileName(CS_LAYOUT_FILE));
  btnSaveClick(nil);
  vJSON := DoFileText(DoFileName(CS_LAYOUT_FILE));
  DoCheck('Save layout writes the chart settings in the "charts" member',
    (Pos('"charts":[{"name":"ChartTable","rowTotals":true', vJSON) > 0) and
    (Pos('"kind":"combo"', vJSON) > 0) and
    (Pos('"dataLabels":true', vJSON) > 0));
  // change the chart and the pivot, then load the layout
  TableLink.SeriesKind := tlkPie;
  TableLink.DataLabels := False;
  ChartTable.RowTotals := False;
  Chart.Title.Text := 'Changed';
  PivotGrid.Pivot.ExpandLevel(pvxRows, 0);
  DoSettle;
  btnLoadClick(nil);
  DoCheck('Load layout restores the kind, the labels, the totals and the title',
    (TableLink.SeriesKind = tlkCombo) and TableLink.DataLabels and
    ChartTable.RowTotals and (Chart.Title.Text = vTitle) and
    (cboKind.ItemIndex = Ord(tlkCombo)));
  DoCheck('the reloaded chart has the same series and categories',
    DoWaitShape(CS_SERIES, CS_CATEGORIES + 1) and
    (DoSeriesTitles = vTitles) and (TableLink.Categories.Text = vCategories));
  DoCheck('the layout saved again is the same',
    PivotGrid.SaveLayoutToString = vLayout);
end;

```

