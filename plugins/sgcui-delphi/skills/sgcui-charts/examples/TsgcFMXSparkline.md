# TsgcFMXSparkline - Example

Extracted from `frmMain.pas` in the **Charts/FMX/Sparkline** demo: the interface `uses` clause, the `TsgcFMXSparkline` instance declarations and the routines that use them.

API reference: [TsgcFMXSparkline](../reference/api/TsgcFMXSparkline.md)
Source demo: `Charts/FMX/Sparkline` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcCharts_Sparkline, sgcCharts_Sparkline_FMX;

    View: TsgcFMXSparkline;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i, j: Integer;
begin
  FSeed := 2784;
  cboTheme.Items.Add('Light');
  cboTheme.Items.Add('Dark');
  FKPIs[0] := DoKPI(0, 'Revenue', 'k$', 120, 6, cskLine);
  FKPIs[1] := DoKPI(1, 'Visitors', '', 3400, 260, cskArea);
  FKPIs[2] := DoKPI(2, 'Orders', '', 42, 9, cskColumn);
  FKPIs[3] := DoKPI(3, 'Trades won / lost', '', 0, 1, cskWinLoss);
  FKPIs[4] := DoKPI(4, 'CPU', '%', 45, 7, cskArea);
  FKPIs[5] := DoKPI(5, 'Profit / loss', 'k$', 2, 5, cskColumn);
  FKPIs[6] := DoKPI(6, 'Latency', 'ms', 80, 12, cskLine);
  FKPIs[7] := DoKPI(7, 'Temperature', #$B0 + 'C', 1, 1.5, cskLine);
  // per card options: markers, target band, reference line
  FKPIs[0].View.Sparkline.Markers := [csmHigh, csmLow, csmLast];
  FKPIs[2].View.Sparkline.Markers := [csmHigh];
  FKPIs[3].View.Sparkline.Markers := [];
  with FKPIs[4].View.Sparkline do
  begin
    ShowBand := True;
    BandLow := 30;
    BandHigh := 70;
    AutoMin := False;
    MinValue := 0;
    AutoMax := False;
    MaxValue := 100;
  end;
  FKPIs[5].View.Sparkline.Markers := [csmNegative];
  with FKPIs[6].View.Sparkline do
  begin
    ShowReferenceLine := True;
    ReferenceValue := 100;
    Markers := [csmHigh, csmLast];
  end;
  FKPIs[7].View.Sparkline.Markers := [csmNegative, csmLast];
  FKPIs[7].View.Sparkline.ValueFormat := '0.0';
  // a history to start from
  for i := 0 to CS_KPI_COUNT - 1 do
    for j := 0 to CS_WINDOW - 1 do
      DoTick(FKPIs[i]);
  lytGridResize(nil);
  // the OnChange of the combo box applies the theme
  cboTheme.ItemIndex := 0;
  DoApplyTheme(utLight);
end;

function TFormMain.DoKPI(aIndex: Integer; const aCaption, aUnits: string;
  aValue, aStep: Double; aKind: TsgcChartSparklineKind): TKPI;
begin
  Result := TKPI.Create;
  Result.Caption := aCaption;
  Result.Units := aUnits;
  Result.Value := aValue;
  Result.Step := aStep;

  Result.Card := TRectangle.Create(Self);
  Result.Card.Parent := lytGrid;
  Result.Card.Stroke.Kind := TBrushKind.None;
  Result.Card.XRadius := 6;
  Result.Card.YRadius := 6;
  Result.Card.Padding.Rect := RectF(12, 8, 12, 12);

  Result.Title := DoLabel(Result.Card, 20, 12, False);
  Result.Title.Text := aCaption;
  Result.Current := DoLabel(Result.Card, 34, 22, True);
  // below the caption
  Result.Current.Position.Y := Result.Title.Position.Y + Result.Title.Height;

  Result.View := TsgcFMXSparkline.Create(Self);
  Result.View.Parent := Result.Card;
  Result.View.Align := TAlignLayout.Client;
  Result.View.Tag := aIndex;
  Result.View.Sparkline.Kind := aKind;
  Result.View.OnMouseMove := OnSparklineMouseMove;
end;

procedure TFormMain.DoTick(aKPI: TKPI);
var
  vValue: Double;
  vModel: TsgcChartSparkline;
  vLast: array of Double;
  i: Integer;
begin
  // a random walk; the win / loss card adds +1, -1 or 0
  if aKPI.View.Sparkline.Kind = cskWinLoss then
  begin
    vValue := DoRandom;
    if vValue > 0.55 then
      vValue := 1
    else if vValue > 0.15 then
      vValue := -1
    else
      vValue := 0;
  end
  else
  begin
    aKPI.Value := aKPI.Value + (DoRandom - 0.5) * 2 * aKPI.Step;
    if (aKPI.Caption = 'Orders') or (aKPI.Caption = 'Visitors') or
      (aKPI.Caption = 'Latency') then
      if aKPI.Value < aKPI.Step then
        aKPI.Value := aKPI.Step;
    if aKPI.Caption = 'CPU' then
    begin
      if aKPI.Value < 0 then
        aKPI.Value := 0;
      if aKPI.Value > 100 then
        aKPI.Value := 100;
    end;
    vValue := aKPI.Value;
  end;
  vModel := aKPI.View.Sparkline;
  vModel.BeginUpdate;
  try
    vModel.AddValue(vValue);
    if vModel.Count > CS_WINDOW then
    begin
      // keep the last CS_WINDOW values
      SetLength(vLast, CS_WINDOW);
      for i := 0 to CS_WINDOW - 1 do
        vLast[i] := vModel.Values[vModel.Count - CS_WINDOW + i];
      vModel.SetValues(vLast);
    end;
  finally
    vModel.EndUpdate;
  end;
  if vModel.Kind = cskWinLoss then
    aKPI.Current.Text := DoWinLossText(vModel)
  else
    aKPI.Current.Text := Trim(FormatFloat('0.#', vValue) + ' ' + aKPI.Units);
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  vDef: TsgcUIThemeDef;
  i: Integer;
begin
  // TsgcUIColor and TAlphaColor are both $AARRGGBB
  vDef := sgcUIThemeDef(aTheme);
  Fill.Kind := TBrushKind.Solid;
  Fill.Color := TAlphaColor(vDef.Overlay);
  rctTop.Fill.Color := TAlphaColor(vDef.Overlay);
  rctStatus.Fill.Color := TAlphaColor(vDef.Overlay);
  lblTheme.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblStatus.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  for i := 0 to CS_KPI_COUNT - 1 do
  begin
    FKPIs[i].Card.Fill.Color := TAlphaColor(vDef.Background);
    FKPIs[i].Title.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
    FKPIs[i].Current.TextSettings.FontColor := TAlphaColor(vDef.Text);
    FKPIs[i].View.Theme := aTheme;
  end;
end;

procedure TFormMain.OnSparklineMouseMove(Sender: TObject; Shift: TShiftState;
  X, Y: Single);
var
  vView: TsgcFMXSparkline;
  vIndex: Integer;
begin
  vView := TsgcFMXSparkline(Sender);
  vIndex := vView.IndexAt(X, Y);
  if vIndex < 0 then
    lblStatus.Text := FKPIs[vView.Tag].Caption
  else
    lblStatus.Text := Format('%s: point %d of %d = %s',
      [FKPIs[vView.Tag].Caption, vIndex + 1, vView.Sparkline.Count,
      vView.Sparkline.TooltipText(vIndex)]);
end;

```

