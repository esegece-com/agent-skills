# TsgcFMXFilterBuilder - Example

Extracted from `frmMain.pas` in the **Grid/FMX/FilterBuilder** demo: the interface `uses` clause, the `TsgcFMXFilterBuilder` instance declarations and the routines that use them.

API reference: [TsgcFMXFilterBuilder](../reference/api/TsgcFMXFilterBuilder.md)
Source demo: `Grid/FMX/FilterBuilder` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Variants, System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.Graphics, FMX.StdCtrls, FMX.Layouts, FMX.ListBox, FMX.Edit,
  FMX.ComboEdit, FMX.Memo,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
{$IFDEF D10_4}
  FMX.Memo.Types,
{$ENDIF}
  Data.DB, FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client, FireDAC.Stan.ExprFuncs,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101, sgcUICore_Lang,
  sgcUICore_Filter_SQL, sgcGrid_FMX, sgcGrid_Source_DataSet, sgcGrid_AI,
  sgcGrid_FilterBuilder, sgcGrid_FilterBuilder_FMX;

    fbMain: TsgcFMXFilterBuilder;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  cbTheme.ItemIndex := 0;
  cbLanguage.ItemIndex := 0;
  cbApplyMode.ItemIndex := Ord(fbMain.ApplyMode);
  cbDialect.ItemIndex := 0;
  DoCreateData;
  // the source reads the dataset once and creates no column: the columns
  // and their captions are in the designer
  GridSource.Active := True;
  // the first filter comes from FilterJSON in the designer
  fbMain.Apply;
  DoUpdatePreview;
end;

procedure TFormMain.DoUpdatePreview;
var
  vParams: TsgcUIFilterSQLParams;
  vDialect: TsgcUIFilterSQLDialect;
  vText: string;
  i: Integer;
begin
  vText := fbMain.AsText;
  if vText = '' then
    vText := '(empty filter: every order passes)';
  lblText.Text := vText;
  vDialect := TsgcUIFilterSQLDialect(cbDialect.ItemIndex);
  memSQL.Lines.BeginUpdate;
  try
    memSQL.Lines.Clear;
    if chkParams.IsChecked then
    begin
      // every value becomes a parameter, listed below the clause
      vParams := TsgcUIFilterSQLParams.Create;
      try
        vText := fbMain.SQLWhere(vDialect, vParams);
        if vText <> '' then
        begin
          memSQL.Lines.Add('WHERE ' + vText);
          memSQL.Lines.Add('');
          for i := 0 to vParams.Count - 1 do
            memSQL.Lines.Add(vParams.Names[i] + ' = ' +
              VarToStr(vParams.Values[i]));
        end;
      finally
        vParams.Free;
      end;
    end
    else
    begin
      // nil params: the values are written as literals of the dialect
      vText := fbMain.SQLWhere(vDialect, nil);
      if vText <> '' then
        memSQL.Lines.Add('WHERE ' + vText);
    end;
    if memSQL.Lines.Count = 0 then
      memSQL.Lines.Add('(no WHERE clause)');
  finally
    memSQL.Lines.EndUpdate;
  end;
  memDataSet.Text := fbMain.DataSetFilter;
end;

procedure TFormMain.cbApplyModeChange(Sender: TObject);
begin
  if cbApplyMode.ItemIndex >= 0 then
    fbMain.ApplyMode := TsgcGridFilterApplyMode(cbApplyMode.ItemIndex);
end;

procedure TFormMain.btnApplyClick(Sender: TObject);
begin
  // OnApply or OnApplyError reports the result
  fbMain.Apply;
end;

procedure TFormMain.chkAutoApplyChange(Sender: TObject);
begin
  fbMain.AutoApply := chkAutoApply.IsChecked;
  if fbMain.AutoApply then
    fbMain.Apply;
end;

procedure TFormMain.btnLoadFromGridClick(Sender: TObject);
begin
  fbMain.LoadFromGrid;
  DoStatus('Loaded the column filters and the condition of the grid.');
end;

procedure TFormMain.btnClearClick(Sender: TObject);
begin
  fbMain.Clear;
  if not fbMain.AutoApply then
    DoStatus('The filter is empty, Apply shows every order.');
end;

procedure TFormMain.DoDialogClose(Sender: TObject; aApplied: Boolean);
begin
  if aApplied then
  begin
    fbMain.LoadFromGrid;
    DoUpdateCount;
    DoStatus('The dialog applied the filter to the grid.');
  end
  else
    DoStatus('The dialog was cancelled.');
end;

procedure TFormMain.btnLoadFromAIClick(Sender: TObject);
begin
  // the rule based parser answers without a provider
  if GridAI.Ask(cbQuestion.Text) then
  begin
    fbMain.LoadFromAI(GridAI);
    // the builder owns the filter now: remove what the AI applied
    GridAI.Reset;
    fbMain.Apply;
    if GridAI.LastExplanation <> '' then
      DoStatus('AI: ' + GridAI.LastExplanation)
    else
      DoStatus('AI: the filters of the answer are in the builder.');
  end
  else
    DoStatus('AI: ' + GridAI.LastError);
end;

procedure TFormMain.btnSaveJSONClick(Sender: TObject);
begin
  TFile.WriteAllText(DoFileName, fbMain.FilterJSON);
  DoStatus('Saved ' + DoFileName);
end;

procedure TFormMain.btnLoadJSONClick(Sender: TObject);
begin
  if not TFile.Exists(DoFileName) then
  begin
    DoStatus('Save a filter first: ' + DoFileName + ' does not exist.');
    Exit;
  end;
  try
    // a bad document raises and keeps the tree unchanged
    fbMain.FilterJSON := Trim(TFile.ReadAllText(DoFileName));
    DoStatus('Loaded ' + DoFileName + ', Apply writes it to the grid.');
  except
    on E: Exception do
      DoStatus('Not loaded: ' + E.Message);
  end;
end;

procedure TFormMain.fbMainChange(Sender: TObject);
begin
  // the designer filter loads before FormCreate sets the dialect
  if cbDialect.ItemIndex >= 0 then
    DoUpdatePreview;
end;

procedure TFormMain.fbMainApply(Sender: TObject);
begin
  DoUpdateCount;
  DoStatus('Applied to the grid: ' + IntToStr(Grid.Data.ViewCount) +
    ' orders pass the filter.');
end;

procedure TFormMain.fbMainApplyError(Sender: TObject; const aError: string);
begin
  DoStatus('Not applied: ' + aError);
end;

```

