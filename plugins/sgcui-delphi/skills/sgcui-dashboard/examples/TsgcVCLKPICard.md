# TsgcVCLKPICard - Example

Extracted from `uHelloDashboard.pas` in the **Dashboard/Delphi/00.QuickStart/01.HelloDashboard** demo: the interface `uses` clause, the `TsgcVCLKPICard` instance declarations and the routines that use them.

API reference: [TsgcVCLKPICard](../reference/api/TsgcVCLKPICard.md)
Source demo: `Dashboard/Delphi/00.QuickStart/01.HelloDashboard` (file `uHelloDashboard.pas`)

```pascal
uses
  Classes, Controls, Forms,
  // sgc
  sgcDashboard_KPI_VCL, sgcDashboard_VCL;

    kpiSales: TsgcVCLKPICard;
    kpiOrders: TsgcVCLKPICard;
    kpiVisitors: TsgcVCLKPICard;

procedure TfrmHelloDashboard.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  { AddValue appends one point to the sparkline of a card. The text of the
    card (Value, TrendValue) is set in the DFM and does not change here. }
  for i := Low(CS_SALES) to High(CS_SALES) do
  begin
    kpiSales.AddValue(CS_SALES[i]);
    kpiOrders.AddValue(CS_ORDERS[i]);
    kpiVisitors.AddValue(CS_VISITORS[i]);
  end;
end;

```

