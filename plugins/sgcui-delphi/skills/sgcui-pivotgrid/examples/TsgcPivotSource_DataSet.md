# TsgcPivotSource_DataSet - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/DataSetPivot** demo: the interface `uses` clause, the `TsgcPivotSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcPivotSource_DataSet](../reference/api/TsgcPivotSource_DataSet.md)
Source demo: `PivotGrid/Delphi/DataSetPivot` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, DBGrids, Math, DB, DBClient, MidasLib,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcPivotGrid_Types, sgcPivotGrid_Result, sgcPivotGrid_Fields,
  sgcPivotGrid_Engine, sgcPivotGrid_VCL, sgcPivotGrid_Source_DataSet;

    PivotSource: TsgcPivotSource_DataSet;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  DoCreateDataSet;
  DoCreateLayout;
  // Active loads the dataset once; LiveUpdates reloads it on every change
  PivotSource.Active := True;
  DoShowInfo;
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the window to a PNG file and exits;
  // /test [file.txt] (also -test and --test) edits the dataset, drills
  // down, writes one PASS / FAIL line per check to the file and exits with
  // the failure count
  if DoFindSwitch('snapshot', vArg) and (vArg <> '') then
  begin
    FSnapshotFile := vArg;
    tmrSnapshot.Enabled := True;
  end
  else if DoFindSwitch('test', vArg) then
  begin
    if vArg <> '' then
      FTestFile := vArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'datasetpivot_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.chkLiveClick(Sender: TObject);
begin
  PivotSource.LiveUpdates := chkLive.Checked;
  // catch up with the changes made while the updates were off
  if chkLive.Checked then
    PivotSource.Refresh;
  DoShowInfo;
end;

procedure TFormMain.DoRunChecks;
var
  vAmount, vQty, vPrice, vExpected: Double;
  vRow, vGrandRow: Integer;
  vLabel: string;
  vRows: TsgcPivotIntegers;
  vHandled: Boolean;
begin
  DoCheck('the source loads the 400 orders', PivotSource.Active and
    (Grid.Pivot.SourceRowCount = CS_ORDERS));
  vAmount := DoDataSetTotal('Amount');
  vQty := DoDataSetTotal('Qty');
  DoCheck('the grand total amount equals the dataset',
    Abs(DoGrandTotal(0) - vAmount) < 0.005);
  DoCheck('the grand total qty equals the dataset',
    Abs(DoGrandTotal(1) - vQty) < 0.005);
  // an edit posted to the dataset (what the TDBGrid does) reloads
  cdsOrders.Locate('ID', 1, []);
  vPrice := cdsOrders.FieldByName('Price').AsFloat;
  cdsOrders.Edit;
  cdsOrders.FieldByName('Qty').AsInteger :=
    cdsOrders.FieldByName('Qty').AsInteger + 5;
  cdsOrders.Post;
  vExpected := DoDataSetTotal('Amount');
  DoCheck('an edit of the dataset reaches the pivot',
    (Abs(DoGrandTotal(1) - (vQty + 5)) < 0.005) and
    (Abs(DoGrandTotal(0) - vExpected) < 0.005) and
    (Abs(vExpected - vAmount - 5 * vPrice) < 0.02));
  // scrolling does not reload, append and delete do
  cdsOrders.Next;
  DoCheck('scrolling keeps the pivot', Grid.Pivot.SourceRowCount =
    CS_ORDERS);
  btnAppendClick(nil);
  DoCheck('an appended order reaches the pivot',
    Grid.Pivot.SourceRowCount = CS_ORDERS + 1);
  btnDeleteClick(nil);
  DoCheck('a deleted order leaves the pivot',
    (Grid.Pivot.SourceRowCount = CS_ORDERS) and
    (Abs(DoGrandTotal(0) - vExpected) < 0.005));
  // drill down on the first region, grand total column
  vRow := DoFirstMemberRow(vLabel);
  SetLength(vRows, 0);
  DoDrillDown(vRow, -1);
  DoCheck('the drill down lists the orders of the first region',
    (vRow >= 0) and (lvDrill.Items.Count > 0) and
    (lvDrill.Items.Count = Grid.Pivot.GetSourceRows(vRow, -1, vRows)));
  DoCheck('every listed order belongs to that region',
    DoDrillAll(DoDrillColumn('Region'), vLabel));
  DoCheck('the list shows every dataset column',
    lvDrill.Columns.Count = cdsOrders.FieldCount);
  // OnDrillDown fills the list the same way
  Grid.Pivot.Lock;
  try
    vGrandRow := DoFindGrandTotal(Grid.Pivot.Result, pvxRows);
  finally
    Grid.Pivot.Unlock;
  end;
  lvDrill.Items.Clear;
  vHandled := False;
  Grid.OnDrillDown(Grid, vGrandRow, -1, vHandled);
  DoCheck('a drill down on the grand total lists every order',
    vHandled and (lvDrill.Items.Count = CS_ORDERS));
  // LiveUpdates off: the pivot waits for Refresh
  chkLive.Checked := False;
  cdsOrders.Locate('ID', 2, []);
  cdsOrders.Edit;
  cdsOrders.FieldByName('Qty').AsInteger :=
    cdsOrders.FieldByName('Qty').AsInteger + 100;
  cdsOrders.Post;
  DoCheck('without live updates the pivot keeps the old values',
    Abs(DoGrandTotal(1) - (vQty + 5)) < 0.005);
  chkLive.Checked := True;
  DoCheck('turning live updates on reloads the dataset',
    Abs(DoGrandTotal(1) - (vQty + 105)) < 0.005);
end;

```

