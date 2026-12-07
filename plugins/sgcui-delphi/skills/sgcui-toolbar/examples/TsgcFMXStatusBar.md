# TsgcFMXStatusBar - Example

Extracted from `frmMain.pas` in the **RichEdit/FMX/Editor** demo: the interface `uses` clause, the `TsgcFMXStatusBar` instance declarations and the routines that use them.

API reference: [TsgcFMXStatusBar](../reference/api/TsgcFMXStatusBar.md)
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

    StatusBar: TsgcFMXStatusBar;

procedure TFormMain.DoSetMessage(const aText: string);
begin
  StatusBar.SetPanelText(CS_PANEL_MESSAGE, aText);
end;

procedure TFormMain.DoUpdateZoom;
begin
  StatusBar.SetPanelText(CS_PANEL_ZOOM,
    IntToStr(Round(RichEdit.Zoom * 100)) + '%');
end;

```

