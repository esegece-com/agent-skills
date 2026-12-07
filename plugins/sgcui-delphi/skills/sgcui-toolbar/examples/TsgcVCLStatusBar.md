# TsgcVCLStatusBar - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/Editor** demo: the interface `uses` clause, the `TsgcVCLStatusBar` instance declarations and the routines that use them.

API reference: [TsgcVCLStatusBar](../reference/api/TsgcVCLStatusBar.md)
Source demo: `RichEdit/Delphi/Editor` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Printers,
{$IF CompilerVersion >= 20}
  pngimage, jpeg, GIFImg,
{$ELSE}
  jpeg,
{$IFEND}
{$IF CompilerVersion >= 23}
  UITypes,
{$IFEND}
  // sgc
  sgcUICore_Lang, sgcToolbar_Model, sgcToolbar_VCL, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_VCL, sgcRichEdit_Types, sgcRichEdit_Formats,
  sgcRichEdit_Commands, sgcRichEdit_Strings, sgcRichEdit_VCL,
  sgcRichEdit_HTML, sgcRichEdit_HTML_Writer, sgcRichEdit_Markdown,
  sgcRichEdit_RTF_Reader, sgcRichEdit_RTF_Writer, sgcRichEdit_DOCX,
  sgcUICore_Spell;

    FStatus: TsgcVCLStatusBar;

procedure TFormMain.DoBuildStatusBar;
var
  oPanel: TsgcStatusBarPanel;
begin
  FStatus := TsgcVCLStatusBar.Create(Self);
  FStatus.Parent := Self;
  oPanel := FStatus.Panels.Add;
  oPanel.Width := 110;
  oPanel := FStatus.Panels.Add;
  oPanel.Width := 120;
  oPanel := FStatus.Panels.Add;
  oPanel.AutoSize := True;
  oPanel := FStatus.Panels.Add;
  oPanel.Width := 110;
  oPanel.Alignment := taRightJustify;
end;

procedure TFormMain.DoUpdateStatus;
begin
  if FStatus = nil then
    Exit;
  FStatus.SetPanelText(0, 'Pages: ' + IntToStr(FPages));
  FStatus.SetPanelText(1, 'Words: ' + IntToStr(FWords));
  if FEditor.Modified then
    FStatus.SetPanelText(2, 'Modified')
  else
    FStatus.SetPanelText(2, '');
  FStatus.SetPanelText(3, 'Zoom: ' + IntToStr(Round(FEditor.Zoom * 100)) + '%');
end;

```

