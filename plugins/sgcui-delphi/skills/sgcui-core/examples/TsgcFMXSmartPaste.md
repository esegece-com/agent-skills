# TsgcFMXSmartPaste - Example

Extracted from `frmMain.pas` in the **Editors/FMX/BookingForm** demo: the interface `uses` clause, the `TsgcFMXSmartPaste` instance declarations and the routines that use them.

API reference: [TsgcFMXSmartPaste](../reference/api/TsgcFMXSmartPaste.md)
Source demo: `Editors/FMX/BookingForm` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.ListBox, FMX.DateTimeCtrls, FMX.Edit,
  FMX.Layouts, FMX.Memo, FMX.ScrollBox, FMX.Memo.Types, FMX.Objects,
  System.UITypes, System.SysUtils, System.Classes, FMX.Graphics,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, System.Math,
{$IFDEF MSWINDOWS}Winapi.Windows, {$ENDIF}
{$IFDEF MSWINDOWS}Winapi.Messages, {$ENDIF}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_Types, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_Color,
  sgcEditors_FMX_Token, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_FMX, sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup,
  sgcEditors_FMX_Memo, sgcUICore_Validation_FMX;

    SmartPaste: TsgcFMXSmartPaste;

procedure TFormMain.DoSelectProvider;
begin
  // the canned provider stands for any LLM call (your own OnRequest, or
  // TsgcUIAIChatProvider of the sgcWebSockets bridge); without a provider
  // the rule parser reads "Name: value" lines
  if SmartPaste = nil then
    Exit;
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
  DoStayFromPickers;
  lblPasteStatus.Text := 'Undo: the values before the last Smart Paste ' +
    'are back';
end;

procedure TFormMain.SmartPasteFilled(Sender: TObject);
begin
  DoStayFromPickers;
  lblPasteStatus.Text := Format('Smart Paste filled %d fields. Undo puts ' +
    'the previous values back', [SmartPaste.LastValues.Count]);
end;

procedure TFormMain.SmartPasteError(Sender: TObject; const aError: string);
begin
  lblPasteStatus.Text := 'Smart Paste: ' + StringReplace(aError, sLineBreak,
    ' ', [rfReplaceAll]);
end;

procedure TFormMain.DoWaitIdle;
var
  vEnd: Cardinal;
begin
  vEnd := TThread.GetTickCount + 10000;
  while SmartPaste.Busy and (TThread.GetTickCount < vEnd) do
    DoPump(20);
end;

{ ... truncated, see the full demo at Editors/FMX/BookingForm/frmMain.pas }
```

