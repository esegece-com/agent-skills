# TsgcFMXKPICard - Example

Extracted from `uHelloDashboard.pas` in the **Dashboard/FMX/00.QuickStart/01.HelloDashboard** demo: the interface `uses` clause, the `TsgcFMXKPICard` instance declarations and the routines that use them.

API reference: [TsgcFMXKPICard](../reference/api/TsgcFMXKPICard.md)
Source demo: `Dashboard/FMX/00.QuickStart/01.HelloDashboard` (file `uHelloDashboard.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation,
  System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcDashboard_KPI_FMX, sgcDashboard_FMX;

    kpiSales: TsgcFMXKPICard;
    kpiOrders: TsgcFMXKPICard;
    kpiVisitors: TsgcFMXKPICard;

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

