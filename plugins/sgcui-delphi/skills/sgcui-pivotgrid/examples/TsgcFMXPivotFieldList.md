# TsgcFMXPivotFieldList - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/SalesPivotFMX** demo: the interface `uses` clause, the `TsgcFMXPivotFieldList` instance declarations and the routines that use them.

API reference: [TsgcFMXPivotFieldList](../reference/api/TsgcFMXPivotFieldList.md)
Source demo: `PivotGrid/Delphi/SalesPivotFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.Controls.Presentation,
  FMX.TabControl,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcPivotGrid_Types,
  sgcPivotGrid_Result, sgcPivotGrid_Fields, sgcPivotGrid_Format,
  sgcPivotGrid_Engine, sgcPivotGrid_FMX, sgcPivotGrid_FieldList,
  sgcPivotGrid_FieldList_FMX, sgcUICore_AI, sgcUICore_AI_FMX,
  sgcPivotGrid_AI, sgcPivotGrid_ChartTable, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Pie, sgcCharts_TableLink, sgcCharts_FMX, sgcCharts_Editor,
  sgcCharts_Editor_FMX;

    FieldList: TsgcFMXPivotFieldList;
    ChartFields: TsgcFMXPivotFieldList;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  // the grid, the field lists, the chart and the FireMonkey controls
  Grid.Theme := aTheme;
  FieldList.Theme := aTheme;
  ChartFields.Theme := aTheme;
  Chart.Theme := aTheme;
  QueryBar.Theme := aTheme;
  sgcUIApplyThemeFMX(rctRoot, aTheme, True);
  chkDark.IsChecked := aTheme = utDark;
end;

procedure TFormMain.DoRunChecks;
var
  vDefault, vExpanded, vCollapsed, vTopRow: Integer;
  vScrollX: Integer;
  vTotal: Double;
  vProduct: TsgcPivotField;
begin
  DoCheck('the engine holds 50,000 source rows',
    Grid.Pivot.SourceRowCount = CS_ROWS);
  DoCheck('the field list is bound to the engine of the grid',
    FieldList.Engine = Grid.Pivot);
  vTotal := DoGrandTotal;
  DoCheck('the grand total equals the generated sales',
    not IsNan(vTotal) and (Abs(vTotal - FTotalSales) <= FTotalSales * 1E-9));
  DoCheck('the regions are sorted by sales, largest first',
    DoFirstRegion = 'Europe');
  chkSortByValue.IsChecked := False;
  DoCheck('without the value sort the regions are sorted by name',
    DoFirstRegion = 'Asia');
  chkSortByValue.IsChecked := True;
  // expand and collapse the Year > Quarter > Month columns
  vDefault := DoItemCount(pvxColumns);
  btnExpandColsClick(nil);
  vExpanded := DoItemCount(pvxColumns);
  btnCollapseColsClick(nil);
  vCollapsed := DoItemCount(pvxColumns);
  DoCheck('expanding every column shows the months', vExpanded > vDefault);
  DoCheck('collapsing every column leaves 3 years and the grand total',
    vCollapsed = 4);
  btnCollapseRowsClick(nil);
  DoCheck('collapsing the rows leaves 5 regions and the grand total',
    DoItemCount(pvxRows) = Length(CS_REGIONS) + 1);
  btnExpandRowsClick(nil);
  // touch pan: many rows (Product below Country) and every month shown
  vProduct := Grid.Pivot.AddField('Product', pvaRow);
  btnExpandColsClick(nil);
  Grid.TopRow := 0;
  Grid.ScrollX := 0;
  DoPump;
  DoCheck('with every month and product both scroll bars are needed',
    Grid.VertBarVisible and Grid.HorzBarVisible);
  DoPan(300, 240);
  vTopRow := Grid.TopRow;
  vScrollX := Grid.ScrollX;
  DoCheck('a pan gesture scrolls down by the rows the finger moved',
    vTopRow = 240 div Grid.RowHeight);
  DoCheck('a pan gesture scrolls right by the distance the finger moved',
    vScrollX = 300);
  DoPan(-300, -240);
  DoCheck('panning back returns to the first row and column',
    (Grid.TopRow = 0) and (Grid.ScrollX = 0));
  Grid.Pivot.RemoveField(vProduct);
  btnCollapseColsClick(nil);
  Grid.Pivot.ExpandLevel(pvxColumns, 0);
  DoCheck('the default layout is restored',
    DoItemCount(pvxColumns) = vDefault);
  // filter field
  FChannelField.FilterValues.Text := 'Online';
  vTotal := DoGrandTotal;
  DoCheck('the Channel filter keeps only the online sales',
    not IsNan(vTotal) and (Abs(vTotal - FOnlineSales) <= FOnlineSales *
    1E-9));
  FChannelField.FilterValues.Clear;
  // theme
  chkDark.IsChecked := True;
  DoCheck('Dark reaches the grid and the field list',
    (Grid.Theme = utDark) and (FieldList.Theme = utDark));
  DoCheck('Dark reaches the query bar', QueryBar.Theme = utDark);
  DoCheck('Dark reaches the chart and its field buttons',
    (ChartFields.Theme = utDark) and (Chart.Theme = utDark));
  chkDark.IsChecked := False;
  // export
  DeleteFile(DoFileName('.png'));
  btnPNGClick(nil);
  DoCheck('sales.png is written', FileExists(DoFileName('.png')));
end;

{ ... truncated, see the full demo at PivotGrid/Delphi/SalesPivotFMX/frmMain.pas }
```

