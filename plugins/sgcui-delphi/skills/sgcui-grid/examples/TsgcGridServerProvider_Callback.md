# TsgcGridServerProvider_Callback - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/ServerModeAndCardsFMX** demo: the interface `uses` clause, the `TsgcGridServerProvider_Callback` instance declarations and the routines that use them.

API reference: [TsgcGridServerProvider_Callback](../reference/api/TsgcGridServerProvider_Callback.md)
Source demo: `Grid/Delphi/ServerModeAndCardsFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Variants, System.SyncObjs, System.Math, System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.Controls.Presentation,
  // sgc
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_Filter, sgcGrid_Render,
  sgcGrid_Lines, sgcGrid_Card, sgcGrid_Server, sgcGrid_FMX;

    FProvider: TsgcGridServerProvider_Callback;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vStart: Cardinal;
begin
  vStart := TThread.GetTickCount;
  FStore := TOrderStore.Create;
  FStore.Generate;
  FLoadTicks := TThread.GetTickCount - vStart;
  FWorker := TServerWorker.Create(FStore);
  // the cards: the customer in the caption bar, the other columns as fields
  Grid.CardOptions.CaptionField := 'customer';
  Grid.CardOptions.CardWidth := 230;
  // the provider: pages and group lists through the worker thread, the
  // count, the summaries and the filter values at once
  FProvider := TsgcGridServerProvider_Callback.Create(Self);
  FProvider.KeyField := 'order';
  FProvider.PageSize := 100;
  FProvider.OnFetchRows := ProviderFetchRows;
  FProvider.OnFetchGroups := ProviderFetchGroups;
  FProvider.OnGetRowCount := ProviderGetRowCount;
  FProvider.OnGetSummaries := ProviderGetSummaries;
  FProvider.OnGetFilterValues := ProviderGetFilterValues;
  FProvider.OnFetchError := ProviderFetchError;
  FProvider.Grid := Grid;
  FProvider.Active := True;
  // hidden switch used by the build verification: /test [file.txt] (or
  // --test) checks the server mode, writes one PASS / FAIL line per check to
  // the file and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) +
        'servermodeandcardsfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  // cancels the pending requests; the worker completes them on its way out
  if FProvider <> nil then
    FProvider.Active := False;
  FreeAndNil(FWorker);
  FreeAndNil(FStore);
end;

procedure TFormMain.ProviderGetFilterValues(Sender: TObject;
  aQuery: TsgcGridServerQuery; aCol: Integer; aList: TsgcGridFilterValueList;
  var aMore: Boolean);
var
  vRows: TOrderIntArray;
  vField, i: Integer;
  vValue: Variant;
  vText: string;
  vNeedsText: Boolean;
begin
  // the distinct values of a column under every other filter (aQuery has no
  // filter on aCol), with their counts, at most MaxFilterValues
  Inc(FFilterLists);
  if (aCol < 0) or (aCol >= aQuery.FieldCount) then
    Exit;
  vField := FStore.FieldOf(aQuery.Fields[aCol]);
  if vField < 0 then
    Exit;
  vRows := FStore.Select(aQuery, False);
  vNeedsText := aList.NeedsText;
  for i := 0 to High(vRows) do
  begin
    vValue := FStore.Value(vField, vRows[i]);
    if vNeedsText then
      vText := TDataAccess(Grid.Data).FormatValue(Grid.Columns[aCol], vValue)
    else
      vText := '';
    aList.Add(vValue, vText);
    if (aList.Count >= FProvider.MaxFilterValues) and (i < High(vRows)) then
    begin
      aMore := True;
      Break;
    end;
  end;
  aList.Sort;
end;

```

