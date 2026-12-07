# TsgcFMXRibbonForm - Example

Extracted from `frmMain.pas` in the **Toolbar/FMX/RibbonForm** demo: the interface `uses` clause, the `TsgcFMXRibbonForm` instance declarations and the routines that use them.

API reference: [TsgcFMXRibbonForm](../reference/api/TsgcFMXRibbonForm.md)
Source demo: `Toolbar/FMX/RibbonForm` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo, FMX.Memo.Types,
  FMX.ScrollBox, FMX.Text, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_FMX{$IFDEF SGC_TOOLBAR_ADVANCED},
  sgcToolbar_RibbonForm_FMX{$ENDIF};

    FFrame: TsgcFMXRibbonForm;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  memDocument.Lines.Text :=
    'Quarterly report' + sLineBreak + sLineBreak +
    'The Quick Access Toolbar (Save, Undo and Redo) is in the title bar, ' +
    'next to the window icon, and the caption is centred like Office.' +
    sLineBreak + sLineBreak +
    'Tick "QAT below the ribbon" to move the QAT to its own row, untick ' +
    '"Themed frame" to get the native frame back, and pick a theme to ' +
    'repaint the ribbon and the title bar together.';
  FLastCommand := 'Ready';

  // the ribbon, created in code: aligned to the top, below the title bar
  FRibbon := TsgcFMXRibbon.Create(Self);
  FRibbon.Parent := rctRoot;
  FRibbon.Align := TAlignLayout.Top;
  FRibbon.ApplicationButtonCaption := 'File';
  FRibbon.OnItemClick := RibbonItemClick;
  FRibbon.OnApplicationButtonClick := RibbonApplicationButtonClick;
  DoBuildRibbon;

{$IFDEF SGC_TOOLBAR_ADVANCED}
  // the ribbon form: the themed window frame with the QAT of the ribbon in
  // the title bar and the caption centred (CaptionAlignment fcaCenter)
  FFrame := TsgcFMXRibbonForm.Create(Self);
  FFrame.Ribbon := FRibbon;
{$ELSE}
  chkThemedFrame.IsChecked := False;
  chkThemedFrame.Enabled := False;
{$ENDIF}

  cbTheme.Items.Add('Light');
  cbTheme.Items.Add('Dark');
  cbTheme.Items.Add('Fluent');
  cbTheme.ItemIndex := 0;
  FCreated := True;
  DoApplyTheme(0);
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
  rctRoot.Fill.Color := TAlphaColor(sgcUIThemeColors(vTheme).Surface);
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
  lblStatus.Text := FLastCommand + '  |  ' + vFrame + '  |  ' +
    IntToStr(Length(memDocument.Text)) + ' characters';
end;

procedure TFormMain.chkThemedFrameChange(Sender: TObject);
begin
  if not FCreated then
    Exit;
{$IFDEF SGC_TOOLBAR_ADVANCED}
  // Enabled False restores the native frame
  FFrame.Enabled := chkThemedFrame.IsChecked;
{$ENDIF}
  FLastCommand := 'Frame changed';
  DoUpdateStatus;
end;

```

