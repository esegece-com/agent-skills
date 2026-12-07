# TsgcVCLRibbonBackstage - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/Editor** demo: the interface `uses` clause, the `TsgcVCLRibbonBackstage` instance declarations and the routines that use them.

API reference: [TsgcVCLRibbonBackstage](../reference/api/TsgcVCLRibbonBackstage.md)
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

    FBackstage: TsgcVCLRibbonBackstage;

procedure TFormMain.DoBuildBackstage;

  procedure DoCommand(const aName, aCaption: string;
    aKind: TsgcRibbonBackstageKind; aPage: Integer);
  var
    oCommand: TsgcRibbonBackstageCommand;
  begin
    oCommand := FRibbon.BackstageCommands.Add;
    oCommand.Name := aName;
    oCommand.Caption := aCaption;
    oCommand.Kind := aKind;
    oCommand.PageIndex := aPage;
  end;

  procedure DoLabel(aParent: TWinControl; aTop, aSize: Integer;
    const aText: string);
  var
    oLabel: TLabel;
  begin
    oLabel := TLabel.Create(Self);
    oLabel.Parent := aParent;
    oLabel.Left := DoPx(32);
    oLabel.Top := DoPx(aTop);
    oLabel.Font.Size := aSize;
    oLabel.Caption := aText;
  end;

var
  oPage: TsgcVCLRibbonBackstagePage;
begin
  FBackstage := TsgcVCLRibbonBackstage.Create(Self);
  FBackstage.Parent := Self;
  FRibbon.Backstage := FBackstage;
  // page 0: About
  oPage := TsgcVCLRibbonBackstagePage.Create(Self);
  oPage.Parent := FBackstage;
  DoLabel(oPage, 24, 18, 'About');
  DoLabel(oPage, 72, 10, 'sgcRichEdit Editor demo' + sLineBreak + sLineBreak +
    'A TsgcVCLRichEdit under a TsgcVCLRibbon: every ribbon item runs an' +
    sLineBreak + 'editor command and follows its state.' + sLineBreak +
    sLineBreak + 'Native format: JSON. Also reads and writes RTF, HTML,' +
    sLineBreak + 'Markdown and text, and exports DOCX and PDF.' + sLineBreak +
    sLineBreak + 'eSeGeCe, https://www.esegece.com');
  DoCommand('New', 'New', rbkCommand, -1);
  DoCommand('Open', 'Open...', rbkCommand, -1);
  DoCommand('Save', 'Save', rbkCommand, -1);
  DoCommand('SaveAs', 'Save as...', rbkCommand, -1);
  DoCommand('Sep1', '', rbkSeparator, -1);
  DoCommand('ExportDOCX', 'Export DOCX...', rbkCommand, -1);
  DoCommand('ExportPDF', 'Export PDF...', rbkCommand, -1);
  DoCommand('Sep2', '', rbkSeparator, -1);
  DoCommand('Print', 'Print...', rbkCommand, -1);
  DoCommand('PrintPreview', 'Print preview', rbkCommand, -1);
  DoCommand('Sep3', '', rbkSeparator, -1);
  DoCommand('About', 'About', rbkPage, 0);
  DoCommand('Exit', 'Exit', rbkCommand, -1);
end;

```

