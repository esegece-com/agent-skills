# TsgcChartSeries_Bar - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BusinessCharts** demo: the interface `uses` clause, the `TsgcChartSeries_Bar` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Bar](../reference/api/TsgcChartSeries_Bar.md)
Source demo: `Charts/Delphi/BusinessCharts` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, DBGrids, DB, DBClient, MidasLib,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Business, sgcCharts_Annotation, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_VCL;

    serUnits: TsgcChartSeries_Bar;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // hidden switch used by the build verification: /snapshot <file.png>
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end;
  FSeed := 2026;
  // translucent bars keep the range and the line readable
  serUnits.Color := sgcUIARGB(110, 42, 120, 214);
  DoAddAnnotations;
  // the Live sources read the dataset when it opens and on every change
  DoFillDataSet;
  DoFillBusinessCharts;
  if FSnapshotFile <> '' then
    DoAppendRow;
end;

```

