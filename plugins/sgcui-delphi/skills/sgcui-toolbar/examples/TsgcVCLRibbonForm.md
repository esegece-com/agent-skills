# TsgcVCLRibbonForm - Example

Extracted from `frmMain.pas` in the **Toolbar/Delphi/RibbonForm** demo: the interface `uses` clause, the `TsgcVCLRibbonForm` instance declarations and the routines that use them.

API reference: [TsgcVCLRibbonForm](../reference/api/TsgcVCLRibbonForm.md)
Source demo: `Toolbar/Delphi/RibbonForm` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_VCL{$IFDEF SGC_TOOLBAR_ADVANCED},
  sgcToolbar_RibbonForm_VCL{$ENDIF};

    FFrame: TsgcVCLRibbonForm;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  memDocument.Lines.Text :=
    'Quarterly report' + #13#10 + #13#10 +
    'The Quick Access Toolbar (Save, Undo and Redo) is in the title bar, ' +
    'next to the window icon, and the caption is centred like Office.' +
    #13#10 + #13#10 +
    'Tick "QAT below the ribbon" to move the QAT to its own row, untick ' +
    '"Themed frame" to get the native Windows frame back, and pick a theme ' +
    'to repaint the ribbon and the title bar together.';
  FLastCommand := 'Ready';

  // the ribbon, created in code: aligned to the top, below the title bar
  FRibbon := TsgcVCLRibbon.Create(Self);
  FRibbon.Parent := Self;
  FRibbon.Align := alTop;
  FRibbon.ApplicationButtonCaption := 'File';
  FRibbon.OnItemClick := RibbonItemClick;
  FRibbon.OnApplicationButtonClick := RibbonApplicationButtonClick;
  DoBuildRibbon;

{$IFDEF SGC_TOOLBAR_ADVANCED}
  // the ribbon form: the themed window frame with the QAT of the ribbon in
  // the title bar and the caption centred (CaptionAlignment fcaCenter)
  FFrame := TsgcVCLRibbonForm.Create(Self);
  FFrame.Ribbon := FRibbon;
{$ELSE}
  chkThemedFrame.Checked := False;
  chkThemedFrame.Enabled := False;
{$ENDIF}

  cbTheme.ItemIndex := 0;
  DoApplyTheme(0);
  ActiveControl := memDocument;
end;

procedure TFormMain.DoApplyTheme(aIndex: Integer);
var
  vTheme: TsgcUITheme;
begin
  // Fluent is a preset of sgcUICore: every theme resolves with it
  if aIndex = 2 then
    sgcUISetApplicationThemePreset(CS_UI_THEME_FLUENT)
  else
    sgcUISetApplicationThemePreset(CS_UI_THEME_CLASSIC);
  if aIndex = 1 then
    vTheme := utDark
  else
    vTheme := utLight;
  sgcUIApplyThemeToForm(Self, vTheme);
  FRibbon.Theme := vTheme;
{$IFDEF SGC_TOOLBAR_ADVANCED}
  FFrame.Theme := vTheme;
{$ENDIF}
  FLastCommand := 'Theme: ' + cbTheme.Items[aIndex];
  DoUpdateStatus;
end;

procedure TFormMain.DoUpdateStatus;
var
  vFrame: string;
begin
{$IFDEF SGC_TOOLBAR_ADVANCED}
  if not FFrame.Applied then
    vFrame := 'native frame, the QAT is in its own row'
  else if FFrame.QATInTitleBar then
    vFrame := 'themed frame, the QAT is in the title bar'
  else
    vFrame := 'themed frame, the QAT is below the ribbon';
{$ELSE}
  vFrame := 'the ribbon form needs the Advanced edition';
{$ENDIF}
  lblStatus.Caption := FLastCommand + '  |  ' + vFrame + '  |  ' +
    IntToStr(Length(memDocument.Text)) + ' characters';
end;

procedure TFormMain.chkThemedFrameClick(Sender: TObject);
begin
{$IFDEF SGC_TOOLBAR_ADVANCED}
  // Enabled False restores the native frame of Windows
  FFrame.Enabled := chkThemedFrame.Checked;
{$ENDIF}
  FLastCommand := 'Frame changed';
  DoUpdateStatus;
end;

```

