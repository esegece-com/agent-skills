# TsgcFMXRibbon - Example

Extracted from `frmMain.pas` in the **RichEdit/FMX/Editor** demo: the interface `uses` clause, the `TsgcFMXRibbon` instance declarations and the routines that use them.

API reference: [TsgcFMXRibbon](../reference/api/TsgcFMXRibbon.md)
Source demo: `RichEdit/FMX/Editor` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.TypInfo, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.Dialogs, FMX.StdCtrls,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcToolbar_FMX, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_Controller,
  sgcToolbar_Ribbon_FMX, sgcRichEdit_Types, sgcRichEdit_Model,
  sgcRichEdit_Formats, sgcRichEdit_Commands, sgcRichEdit_FMX, sgcUICore_Spell;

    Ribbon: TsgcFMXRibbon;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  Ribbon.ActiveTab := 1;
  DoLoadDictionaries;
  DoLoadSample;
  DoUpdateZoom;
  // hidden switch used by the build verification: /test [file.txt] (or
  // --test, -test) runs the self test, writes one PASS / FAIL line per
  // check to the file and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'editorfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

function TFormMain.DoItem(const aName: string): TsgcRibbonItem;
begin
  Result := Ribbon.Model.FindItem(aName);
end;

procedure TFormMain.RibbonItemClick(Sender: TObject; aItem: TsgcRibbonItem);
var
  vName: string;
  vCommand: TsgcRichEditCommand;
begin
  // fired for every enabled item; a toggle has already flipped Down, the
  // state refresh below sets it from the document again
  vName := aItem.Name;
  if vName = 'New' then
    DoNew
  else if vName = 'Open' then
    DoOpen
  else if vName = 'SaveAs' then
    DoSaveAs
  else if vName = 'ExportPDF' then
    DoExportPDF
  else if vName = 'ExportPNG' then
    DoExportPNG
  else if vName = 'recInsertTable' then
    DoInsertTable
  else if vName = 'recInsertImage' then
    DoInsertImage
  else if vName = 'recInsertLink' then
    DoInsertLink
  else if vName = 'ZoomIn' then
    DoSetZoom(RichEdit.Zoom * CS_ZOOM_STEP)
  else if vName = 'ZoomOut' then
    DoSetZoom(RichEdit.Zoom / CS_ZOOM_STEP)
  else if vName = 'Zoom100' then
    DoSetZoom(1)
  else if vName = 'TouchMode' then
    DoSetTouchMode(aItem.Down)
  else if vName = 'Spelling' then
    DoSetSpelling(aItem.Down)
  else if DoCommandOf(vName, vCommand) then
  begin
    if RichEdit.ExecuteCommand(vCommand) then
      DoSetMessage(aItem.Caption);
  end;
  DoUpdateCommands;
  if (vName <> 'LinkURL') and RichEdit.CanFocus then
    RichEdit.SetFocus;
end;

procedure TFormMain.RibbonItemTextChange(Sender: TObject;
  aItem: TsgcRibbonItem);
var
  vName: string;
begin
  // a combo box choice or an edit committed with Enter
  if FUpdating then
    Exit;
  vName := aItem.Name;
  if vName = 'FontName' then
    DoApplyFontName(aItem.Text)
  else if vName = 'FontSize' then
    DoApplyFontSize(aItem.Text)
  else if vName = 'FontColor' then
  begin
    if (aItem.ItemIndex >= Low(CS_FONT_COLORS)) and
      (aItem.ItemIndex <= High(CS_FONT_COLORS)) then
      DoApplyColor(recFontColor, CS_FONT_COLORS[aItem.ItemIndex]);
  end
  else if vName = 'Highlight' then
  begin
    if (aItem.ItemIndex >= Low(CS_HIGHLIGHTS)) and
      (aItem.ItemIndex <= High(CS_HIGHLIGHTS)) then
      DoApplyColor(recHighlight, CS_HIGHLIGHTS[aItem.ItemIndex]);
  end
  else if vName = 'Style' then
    DoApplyStyle(aItem.Text)
  else
    Exit;
  DoUpdateCommands;
  if RichEdit.CanFocus then
    RichEdit.SetFocus;
end;

procedure TFormMain.DoRunTest;
var
  vHTML, vText: string;
  vFormat: TsgcRichEditFormat;
  vStream: TMemoryStream;
  vDocument: TsgcRichDocument;
  vItem: TsgcRibbonItem;
  vPages: Integer;
begin
  FTestLines := TStringList.Create;
  try
    try
      vHTML := RichEdit.AsHTML;
      DoCheck('the sample has a table', Pos('<table', vHTML) > 0);
      DoCheck('the sample has an image', Pos('<img', vHTML) > 0);
      DoCheck('the sample has a link', Pos('https://www.esegece.com',
        vHTML) > 0);
      DoCheck('the sample has an Arabic paragraph',
        Pos(#$0647#$0630#$0647, RichEdit.PlainText) > 0);
      DoCheck('four ribbon tabs, Home active', (Ribbon.Tabs.Count = 4) and
        (Ribbon.ActiveTab = 1));
      // bold from the ribbon on the whole document, then undo
      RichEdit.SelectAll;
      vItem := DoItem('recBold');
      Ribbon.Controller.ExecuteItem(vItem);
      DoCheck('Bold from the ribbon', RichEdit.CommandState(recBold).Checked and
        vItem.Down);
      Ribbon.Controller.ExecuteItem(DoItem('recUndo'));
      DoCheck('Undo from the ribbon', not RichEdit.CommandState(recBold)
        .Checked and not vItem.Down);
      // font size from the ribbon edit
      Ribbon.Controller.CommitText(DoItem('FontSize'), '18');
      DoCheck('Font size 18 from the ribbon',
        SameValue(RichEdit.CommandState(recFontSize).Value, 18));
      RichEdit.Undo;
      // every storage format keeps the table text
      for vFormat := refJSON to refText do
      begin
        vStream := TMemoryStream.Create;
        vDocument := TsgcRichDocument.Create;
        try
          RichEdit.SaveToStream(vStream, vFormat);
          vStream.Position := 0;
          sgcRichLoadFromStream(vDocument, vStream, vFormat);
          vText := sgcRichSaveToString(vDocument, refText);
          DoCheck(CS_FORMAT_NAMES[vFormat] + ' round trip',
            (Pos('Export only', vText) > 0) and
            (Pos('HTML and Markdown', vText) > 0));
        finally
          vDocument.Free;
          vStream.Free;
        end;
      end;
      // exports
      vStream := TMemoryStream.Create;
      try
        RichEdit.ExportToPDF(vStream);
        DoCheck('PDF export', (vStream.Size > 1000) and
          (PByte(vStream.Memory)^ = Ord('%')));
        vStream.Clear;
        vPages := RichEdit.ExportToPNG(vStream, 0, 96);
        DoCheck('PNG export', (vPages >= 1) and (vStream.Size > 1000));
      finally
        vStream.Free;
      end;
      // zoom and touch mode
      Ribbon.Controller.ExecuteItem(DoItem('ZoomIn'));
      DoCheck('Zoom in', RichEdit.Zoom > 1.2);
      Ribbon.Controller.ExecuteItem(DoItem('Zoom100'));
      DoCheck('Zoom 100%', SameValue(RichEdit.Zoom, 1));
      vItem := DoItem('TouchMode');
      Ribbon.Controller.ExecuteItem(vItem);
      DoCheck('Touch mode on', RichEdit.TouchMode and
        RichEdit.HandlesVisible and vItem.Down);
      Ribbon.Controller.ExecuteItem(vItem);
      DoCheck('Touch mode off', not RichEdit.TouchMode and not vItem.Down);
      // spelling: the English sample dictionary of the dict folder
      DoCheck('Spelling dictionary loaded', spcSpell.Dictionaries[0].Loaded);
      DoCheck('Spelling check', spcSpell.CheckWord('receive') and
        not spcSpell.CheckWord('recieve'));
      vItem := DoItem('Spelling');
      Ribbon.Controller.ExecuteItem(vItem);
      DoCheck('Spelling on', RichEdit.ShowSpelling and vItem.Down);
      Ribbon.Controller.ExecuteItem(vItem);
      DoCheck('Spelling off', not RichEdit.ShowSpelling and not vItem.Down);
    except
      on E: Exception do
        DoCheck('unexpected ' + E.ClassName + ': ' + E.Message, False);
    end;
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

