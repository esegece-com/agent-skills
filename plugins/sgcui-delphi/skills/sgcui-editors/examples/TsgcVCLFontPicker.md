# TsgcVCLFontPicker - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/FontPicker** demo: the interface `uses` clause, the `TsgcVCLFontPicker` instance declarations and the routines that use them.

API reference: [TsgcVCLFontPicker](../reference/api/TsgcVCLFontPicker.md)
Source demo: `Editors/Delphi/FontPicker` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_FontPicker, sgcEditors_VCL,
  sgcEditors_VCL_FontPicker;

    FPicker: TsgcVCLFontPicker;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FPicker := TsgcVCLFontPicker.Create(Self);
  FPicker.Parent := pnlCard;
  FPicker.SetBounds(20, 38, 320, 26);
  FPicker.TabOrder := 0;
  // the families an application would restore from its settings
  FPicker.RecentFonts.Add('Georgia');
  FPicker.RecentFonts.Add('Consolas');
  FPicker.RecentFonts.Add('Segoe UI');
  FPicker.FontName := CS_DEFAULT_FONT;
  FPicker.OnChange := OnPickerChange;
  chkPreview.Checked := FPicker.ShowPreview;
  chkFixed.Checked := FPicker.FontFilter = fpfFixedPitch;
  cbRecentCount.ItemIndex := 2;
  cbSize.ItemIndex := 4;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  DoApplyFont;
  DoStatus;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  vDef: TsgcUIThemeDef;
begin
  vDef := sgcUIThemeDef(aTheme);
  Color := DoColor(vDef.Overlay);
  pnlTop.Color := DoColor(vDef.Overlay);
  pnlBody.Color := DoColor(vDef.Overlay);
  pnlStatus.Color := DoColor(vDef.Overlay);
  pnlCard.Color := DoColor(vDef.Background);
  lblTheme.Font.Color := DoColor(vDef.Text);
  lblPreview.Font.Color := DoColor(vDef.Text);
  lblFixed.Font.Color := DoColor(vDef.Text);
  lblFont.Font.Color := DoColor(vDef.Text);
  lblPreviewText.Font.Color := DoColor(vDef.Text);
  lblRecentCount.Font.Color := DoColor(vDef.Text);
  lblSize.Font.Color := DoColor(vDef.Text);
  lblSample.Font.Color := DoColor(vDef.Text);
  lblStatus.Font.Color := DoColor(vDef.TextMuted);
  memSample.Color := DoColor(vDef.Surface);
  memSample.Font.Color := DoColor(vDef.Text);
  FPicker.Theme := aTheme;
end;

procedure TFormMain.DoApplyFont;
begin
  // '' is the theme font: the sample goes back to the default face
  if FPicker.FontName <> '' then
    memSample.Font.Name := FPicker.FontName
  else
    memSample.Font.Name := CS_DEFAULT_FONT;
  memSample.Font.Size := StrToIntDef(cbSize.Text, 18);
end;

procedure TFormMain.DoStatus;
var
  i: Integer;
  vName, vRecent: string;
begin
  vRecent := '';
  for i := 0 to FPicker.RecentFonts.Count - 1 do
  begin
    if vRecent <> '' then
      vRecent := vRecent + ', ';
    vRecent := vRecent + FPicker.RecentFonts[i];
  end;
  if vRecent = '' then
    vRecent := '(none)';
  vName := FPicker.FontName;
  if vName = '' then
    vName := '(theme font)';
  lblStatus.Caption := 'FontName: ' + vName + '    RecentFonts: ' + vRecent;
end;

procedure TFormMain.chkPreviewClick(Sender: TObject);
begin
  FPicker.ShowPreview := chkPreview.Checked;
end;

procedure TFormMain.chkFixedClick(Sender: TObject);
begin
  if chkFixed.Checked then
    FPicker.FontFilter := fpfFixedPitch
  else
    FPicker.FontFilter := fpfAll;
end;

procedure TFormMain.btnRefreshClick(Sender: TObject);
begin
  // reloads Screen.Fonts, for a font installed while the demo runs
  FPicker.RefreshFonts;
  lblStatus.Caption := 'The font list was reloaded.';
end;

procedure TFormMain.btnClearRecentClick(Sender: TObject);
begin
  FPicker.RecentFonts.Clear;
  DoStatus;
end;

procedure TFormMain.edtPreviewTextChange(Sender: TObject);
begin
  FPicker.PreviewText := edtPreviewText.Text;
end;

procedure TFormMain.cbRecentCountChange(Sender: TObject);
begin
  // the first item is 0: no recent section, nothing recorded
  FPicker.RecentCount := StrToIntDef(cbRecentCount.Text, 0);
  DoStatus;
end;

```

