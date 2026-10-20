# TsgcFMXDiagramPalette - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/DiagramStudioFMX** demo: the interface `uses` clause, the `TsgcFMXDiagramPalette` instance declarations and the routines that use them.

API reference: [TsgcFMXDiagramPalette](../reference/api/TsgcFMXDiagramPalette.md)
Source demo: `Diagram/Delphi/DiagramStudioFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Dialogs, FMX.Edit,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_FMX, sgcDiagram_Types, sgcDiagram_Model,
  sgcDiagram_Palette, sgcDiagram_Layout, sgcDiagram_Stencil,
  sgcDiagram_Import, sgcDiagram_MindMap, sgcDiagram_Status, sgcDiagram_FMX;

    palDiagram: TsgcFMXDiagramPalette;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FTesting := (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test'));
  FUpdating := True;
  try
    cbSample.Items.Add('Flowchart');
    cbSample.Items.Add('BPMN process');
    cbSample.Items.Add('Mind map');
    cbSample.Items.Add('Network status');
    cbSample.ItemIndex := CS_SAMPLE_FLOWCHART;
    cbTheme.Items.Add('Light');
    cbTheme.Items.Add('Dark');
    cbTheme.ItemIndex := CS_THEME_LIGHT;
    // the live feed waits for a click while the self test runs
    chkLive.IsChecked := not FTesting;
  finally
    FUpdating := False;
  end;
  // five stencil libraries, filtered by the search box on top
  palDiagram.Libraries.CommaText := CS_LIBRARIES;
  palDiagram.ShowSearch := True;
  vwDiagram.Diagram.DefaultConnectorKind := dgcOrthogonal;
  vwDiagram.MindMap.Layout.LevelGap := 70;
  vwDiagram.MindMap.Layout.SiblingGap := 14;
  // the status binding colours the network sample; it never touches the
  // document, the undo stack and the JSON stay as they are
  FStatus := TsgcDiagramStatusBinding.Create(Self);
  FStatus.KeySource := dskData;
  FStatus.View := vwDiagram;
  DoBuildRules;
  DoApplyTheme(utLight);
  DoLoadSample(CS_SAMPLE_FLOWCHART);
  // hidden switch used by the build verification (Windows):
  // /test [file.txt] (or --test, -test) drives the studio, writes one
  // PASS / FAIL line per check to the file and exits with the failure count
  if FTesting then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'diagramstudiofmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
  vColors: TsgcUIThemeColors;
begin
  vwDiagram.Theme := aTheme;
  palDiagram.Theme := aTheme;
  // the window and the captions follow the theme of the diagram
  vColors := sgcUIThemeColors(aTheme);
  rctRoot.Fill.Color := TAlphaColor(vColors.Background);
  for i := 0 to ComponentCount - 1 do
    if Components[i] is TLabel then
    begin
      TLabel(Components[i]).StyledSettings := TLabel(Components[i])
        .StyledSettings - [TStyledSetting.FontColor];
      TLabel(Components[i]).TextSettings.FontColor := TAlphaColor(vColors.Text);
    end;
end;

procedure TFormMain.palDiagramItemClick(Sender: TObject;
  aItem: TsgcDiagramPaletteItem);
begin
  // the palette has armed the shape tool: the next tap on the view
  // creates the shape
  DoUpdateStatus;
end;

function TFormMain.DoSearchEdit: TEdit;
var
  i: Integer;
begin
  // the search box is a child TEdit of the palette
  Result := nil;
  for i := 0 to palDiagram.ControlsCount - 1 do
    if palDiagram.Controls[i] is TEdit then
    begin
      Result := TEdit(palDiagram.Controls[i]);
      Exit;
    end;
end;

function TFormMain.DoPaletteIndex(const aCaption: string): Integer;
var
  i: Integer;
begin
  Result := -1;
  for i := 0 to palDiagram.Items.Count - 1 do
    if SameText(palDiagram.Items[i].Caption, aCaption) then
    begin
      Result := i;
      Exit;
    end;
end;

function TFormMain.DoPalettePrefix(const aPrefix: string): Boolean;
var
  i: Integer;
begin
  Result := False;
  for i := 0 to palDiagram.Items.Count - 1 do
    if Copy(palDiagram.Items[i].StencilId, 1, Length(aPrefix)) = aPrefix then
    begin
      Result := True;
      Exit;
    end;
end;

function TFormMain.DoPaletteCenter(aIndex: Integer): TPointF;
var
  vRect: TsgcDiagramRect;
  vScale, vTop: Double;
  oEdit: TEdit;
begin
  // the palette lays out in device pixels, below the search box
  vRect := palDiagram.Model.ItemBounds(aIndex);
  vScale := palDiagram.Model.Scale;
  if vScale <= 0 then
    vScale := 1;
  vTop := 0;
  oEdit := DoSearchEdit;
  if (oEdit <> nil) and oEdit.Visible then
    vTop := oEdit.Position.Y + oEdit.Height;
  Result := PointF((vRect.Left + vRect.Right) / 2 / vScale,
    (vRect.Top + vRect.Bottom) / 2 / vScale + vTop);
end;

{ ... truncated, see the full demo at Diagram/Delphi/DiagramStudioFMX/frmMain.pas }
```

