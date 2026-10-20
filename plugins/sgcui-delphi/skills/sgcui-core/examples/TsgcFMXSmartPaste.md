# TsgcFMXSmartPaste - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXSmartPaste` instance declarations and the routines that use them.

API reference: [TsgcFMXSmartPaste](../reference/api/TsgcFMXSmartPaste.md)
Source demo: `Editors/Delphi/GalleryFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo,
{$IFDEF DXE8}
  FMX.ScrollBox,
{$ENDIF}
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  FMX.Edit, FMX.DateTimeCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_FMX, sgcEditors_Types, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_Color,
  sgcEditors_FMX_Token, sgcEditors_Button, sgcEditors_FMX_Button,
  sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup, sgcEditors_FMX_Memo,
  sgcEditors_CheckGroup, sgcEditors_FMX_CheckGroup, sgcEditors_RadioGroup,
  sgcEditors_FMX_RadioGroup, sgcUICore_Font;

    SmartPaste: TsgcFMXSmartPaste;

procedure TFormMain.DoSelectProvider;
begin
  // the canned provider stands for any LLM call (your own OnRequest, or
  // TsgcUIAIChatProvider of the sgcWebSockets bridge); without a provider
  // the rule parser reads "Name: value" lines
  if chkAIProvider.IsChecked then
    SmartPaste.Provider := CannedProvider
  else
    SmartPaste.Provider := nil;
end;

procedure TFormMain.btnFillClick(Sender: TObject);
begin
  // a synchronous paste of the text box; the Smart Paste button reads the
  // clipboard and asks the provider in a worker thread
  if not SmartPaste.Paste(memPaste.Text) then
  begin
    if SmartPaste.LastError <> '' then
      lblPasteStatus.Text := 'Nothing filled: ' +
        StringReplace(SmartPaste.LastError, sLineBreak, ' ', [rfReplaceAll])
    else
      lblPasteStatus.Text := 'Nothing filled: no booking value in the text';
  end;
end;

procedure TFormMain.btnUndoClick(Sender: TObject);
begin
  if not SmartPaste.CanUndo then
  begin
    lblPasteStatus.Text := 'Nothing to undo';
    Exit;
  end;
  SmartPaste.Undo;
  lblPasteStatus.Text := 'Undo: the values before the last Smart Paste ' +
    'are back';
end;

procedure TFormMain.SmartPasteFilled(Sender: TObject);
begin
  lblPasteStatus.Text := Format('Smart Paste filled %d fields. Undo puts ' +
    'the previous values back', [SmartPaste.LastValues.Count]);
  DoLog(Format('SmartPaste.OnFilled: %d fields',
    [SmartPaste.LastValues.Count]));
end;

procedure TFormMain.SmartPasteError(Sender: TObject; const aError: string);
begin
  lblPasteStatus.Text := 'Smart Paste: ' + StringReplace(aError, sLineBreak,
    ' ', [rfReplaceAll]);
end;

{ ... truncated, see the full demo at Editors/Delphi/GalleryFMX/frmMain.pas }
```

