# TsgcFMXFontPicker - Example

Extracted from `frmMain.pas` in the **Editors/FMX/FontPicker** demo: the interface `uses` clause, the `TsgcFMXFontPicker` instance declarations and the routines that use them.

API reference: [TsgcFMXFontPicker](../reference/api/TsgcFMXFontPicker.md)
Source demo: `Editors/FMX/FontPicker` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Edit, FMX.Graphics,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_FontPicker, sgcEditors_FMX,
  sgcEditors_FMX_FontPicker;

    FPicker: TsgcFMXFontPicker;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FDefaultFont := lblSample.TextSettings.Font.Family;
  FPicker := TsgcFMXFontPicker.Create(Self);
  FPicker.Parent := rctCard;
  FPicker.SetBounds(20, 38, 320, 28);
  FPicker.TabOrder := 0;
  // the families an application would restore from its settings
  FPicker.RecentFonts.Add('Georgia');
  FPicker.RecentFonts.Add('Consolas');
  FPicker.RecentFonts.Add('Segoe UI');
  FPicker.FontName := 'Segoe UI';
  FPicker.OnChange := OnPickerChange;
  chkPreview.IsChecked := FPicker.ShowPreview;
  chkFixed.IsChecked := FPicker.FontFilter = fpfFixedPitch;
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
  Fill.Kind := TBrushKind.Solid;
  Fill.Color := TAlphaColor(vDef.Overlay);
  rctTop.Fill.Color := TAlphaColor(vDef.Overlay);
  rctStatus.Fill.Color := TAlphaColor(vDef.Overlay);
  rctCard.Fill.Color := TAlphaColor(vDef.Background);
  rctSample.Fill.Color := TAlphaColor(vDef.Surface);
  rctSample.Stroke.Color := TAlphaColor(vDef.Border);
  lblTheme.TextSettings.FontColor := TAlphaColor(vDef.Text);
  chkPreview.TextSettings.FontColor := TAlphaColor(vDef.Text);
  chkFixed.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblFont.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblPreviewText.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblRecentCount.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblSize.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblSampleCaption.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblSample.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblStatus.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  FPicker.Theme := aTheme;
end;

procedure TFormMain.DoApplyFont;
begin
  // '' is the theme font: the sample goes back to the default face
  if FPicker.FontName <> '' then
    lblSample.TextSettings.Font.Family := FPicker.FontName
  else
    lblSample.TextSettings.Font.Family := FDefaultFont;
  lblSample.TextSettings.Font.Size := StrToIntDef(cbSize.Selected.Text, 18);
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
  lblStatus.Text := 'FontName: ' + vName + '    RecentFonts: ' + vRecent;
end;

procedure TFormMain.chkPreviewChange(Sender: TObject);
begin
  FPicker.ShowPreview := chkPreview.IsChecked;
end;

procedure TFormMain.chkFixedChange(Sender: TObject);
begin
  if chkFixed.IsChecked then
    FPicker.FontFilter := fpfFixedPitch
  else
    FPicker.FontFilter := fpfAll;
end;

procedure TFormMain.btnRefreshClick(Sender: TObject);
begin
  // reloads the platform families, for a font installed while the demo runs
  FPicker.RefreshFonts;
  lblStatus.Text := 'The font list was reloaded.';
end;

procedure TFormMain.btnClearRecentClick(Sender: TObject);
begin
  FPicker.RecentFonts.Clear;
  DoStatus;
end;

procedure TFormMain.edtPreviewTextChangeTracking(Sender: TObject);
begin
  FPicker.PreviewText := edtPreviewText.Text;
end;

procedure TFormMain.cbRecentCountChange(Sender: TObject);
begin
  // the first item is 0: no recent section, nothing recorded
  if Assigned(FPicker) and Assigned(cbRecentCount.Selected) then
  begin
    FPicker.RecentCount := StrToIntDef(cbRecentCount.Selected.Text, 0);
    DoStatus;
  end;
end;

procedure TFormMain.cbSizeChange(Sender: TObject);
begin
  if Assigned(FPicker) and Assigned(cbSize.Selected) then
    DoApplyFont;
end;

```

