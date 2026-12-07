# TsgcVCLSparkline - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/Sparkline** demo: the interface `uses` clause, the `TsgcVCLSparkline` instance declarations and the routines that use them.

API reference: [TsgcVCLSparkline](../reference/api/TsgcVCLSparkline.md)
Source demo: `Charts/Delphi/Sparkline` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Sparkline, sgcCharts_Sparkline_VCL;

    View: TsgcVCLSparkline;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i, j: Integer;
begin
  FSeed := 2784;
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
  pnlGridResize(nil);
  cbTheme.ItemIndex := 0;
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

  Result.Card := TPanel.Create(Self);
  Result.Card.Parent := pnlGrid;
  Result.Card.BevelOuter := bvNone;
  Result.Card.BorderWidth := 10;
  Result.Card.ParentBackground := False;

  Result.Title := TLabel.Create(Self);
  Result.Title.Parent := Result.Card;
  Result.Title.Align := alTop;
  Result.Title.AutoSize := False;
  Result.Title.Height := 20;
  Result.Title.Caption := aCaption;

  Result.Current := TLabel.Create(Self);
  Result.Current.Parent := Result.Card;
  // below the caption
  Result.Current.Top := Result.Title.Top + Result.Title.Height;
  Result.Current.Align := alTop;
  Result.Current.AutoSize := False;
  Result.Current.Height := 34;
  Result.Current.Font.Name := 'Segoe UI Semibold';
  Result.Current.Font.Size := 16;

  Result.View := TsgcVCLSparkline.Create(Self);
  Result.View.Parent := Result.Card;
  Result.View.Align := alClient;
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
    aKPI.Current.Caption := DoWinLossText(vModel)
  else
    aKPI.Current.Caption := Trim(FormatFloat('0.#', vValue) + ' ' +
      aKPI.Units);
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  vDef: TsgcUIThemeDef;
  i: Integer;
begin
  vDef := sgcUIThemeDef(aTheme);
  Color := DoColor(vDef.Overlay);
  pnlTop.Color := DoColor(vDef.Overlay);
  pnlGrid.Color := DoColor(vDef.Overlay);
  pnlStatus.Color := DoColor(vDef.Overlay);
  lblTheme.Font.Color := DoColor(vDef.Text);
  lblStatus.Font.Color := DoColor(vDef.TextMuted);
  for i := 0 to CS_KPI_COUNT - 1 do
  begin
    FKPIs[i].Card.Color := DoColor(vDef.Background);
    FKPIs[i].Title.Font.Color := DoColor(vDef.TextMuted);
    FKPIs[i].Current.Font.Color := DoColor(vDef.Text);
    FKPIs[i].View.Theme := aTheme;
  end;
end;

procedure TFormMain.OnSparklineMouseMove(Sender: TObject; Shift: TShiftState;
  X, Y: Integer);
var
  vView: TsgcVCLSparkline;
  vIndex: Integer;
begin
  vView := TsgcVCLSparkline(Sender);
  vIndex := vView.IndexAt(X, Y);
  if vIndex < 0 then
    lblStatus.Caption := FKPIs[vView.Tag].Caption
  else
    lblStatus.Caption := Format('%s: point %d of %d = %s',
      [FKPIs[vView.Tag].Caption, vIndex + 1, vView.Sparkline.Count,
      vView.Sparkline.TooltipText(vIndex)]);
end;

```

