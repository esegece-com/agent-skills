# TsgcVCLKPICard - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Basic** demo: the interface `uses` clause, the `TsgcVCLKPICard` instance declarations and the routines that use them.

API reference: [TsgcVCLKPICard](../reference/api/TsgcVCLKPICard.md)
Source demo: `Dashboard/Delphi/Basic` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL;

    kpiRevenue: TsgcVCLKPICard;
    kpiUsers: TsgcVCLKPICard;
    kpiCPU: TsgcVCLKPICard;
    kpiOrders: TsgcVCLKPICard;

procedure TFormMain.DoFeed(aCard: TsgcVCLKPICard; var aValue: Double;
  aStep, aMin, aMax: Double; const aFormat: string);
var
  vOld, vDelta: Double;
begin
  // random walk between aMin and aMax
  vOld := aValue;
  aValue := aValue + (Random - 0.5) * 2 * aStep;
  if aValue < aMin then
    aValue := aMin;
  if aValue > aMax then
    aValue := aMax;
  aCard.AddValue(aValue);
  aCard.Value := FormatFloat(aFormat, aValue);
  vDelta := aValue - vOld;
  if vDelta > 0 then
    aCard.Trend := ktUp
  else if vDelta < 0 then
    aCard.Trend := ktDown
  else
    aCard.Trend := ktNeutral;
  if vOld <> 0 then
    aCard.TrendValue := FormatFloat('+0.0;-0.0;0.0', vDelta / vOld * 100) + '%'
  else
    aCard.TrendValue := '';
end;

procedure TFormMain.tmrFeedTimer(Sender: TObject);
begin
  DoFeed(kpiRevenue, FRevenue, 400, 5000, 30000, '$#,##0');
  DoFeed(kpiUsers, FUsers, 25, 100, 2000, '#,##0');
  DoFeed(kpiCPU, FCPU, 6, 1, 99, '0" %"');
  DoFeed(kpiOrders, FOrders, 8, 0, 500, '#,##0');
  if (Sender <> nil) and (FCPU > 80) then
    DoLog(Format('CPU high: %.0f %%', [FCPU]));
end;

```

