# TsgcFMXKPICard - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/SidebarFMX** demo: the interface `uses` clause, the `TsgcFMXKPICard` instance declarations and the routines that use them.

API reference: [TsgcFMXKPICard](../reference/api/TsgcFMXKPICard.md)
Source demo: `Navigation/Delphi/SidebarFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.TabControl,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcNavigation_Model,
  sgcNavigation_FMX, sgcDashboard_KPI, sgcDashboard_KPI_FMX, sgcDashboard_FMX;

    kpiOrders: TsgcFMXKPICard;
    kpiRevenue: TsgcFMXKPICard;

procedure TFormMain.DoFeedKPI(aCard: TsgcFMXKPICard; var aValue: Double;
  aStep, aMin, aMax: Double; const aFormat: string);
var
  vOld: Double;
begin
  vOld := aValue;
  aValue := aValue + (Random - 0.5) * 2 * aStep;
  if aValue < aMin then
    aValue := aMin;
  if aValue > aMax then
    aValue := aMax;
  aCard.AddValue(aValue);
  aCard.Value := FormatFloat(aFormat, aValue);
  if aValue > vOld then
    aCard.Trend := ktUp
  else if aValue < vOld then
    aCard.Trend := ktDown
  else
    aCard.Trend := ktNeutral;
  aCard.TrendValue := FormatFloat('+0.0;-0.0;0.0', (aValue - vOld) / vOld *
    100) + '%';
end;

procedure TFormMain.tmrFeedTimer(Sender: TObject);
begin
  DoFeedKPI(kpiOrders, FOrders, 12, 50, 900, '#,##0');
  DoFeedKPI(kpiRevenue, FRevenue, 600, 2000, 60000, '#,##0 "EUR"');
end;

procedure TFormMain.DoRunTest;
begin
  FTestLines := TStringList.Create;
  try
    FTestFailed := 0;
    DoCheck('starts on the Dashboard tab', (Nav.SelectedIndex = 0) and
      (tabPages.ActiveTab = tiDashboard));
    DoCheck('the Inbox item shows the badge 12', Nav.Items[1].Badge = '12');
    DoClickItem(1);
    DoCheck('a click on Inbox shows the Inbox tab',
      (tabPages.ActiveTab = tiInbox) and (lblStatus.Text = 'Clicked: Inbox'));
    DoClickItem(2);
    DoCheck('a click on Reports shows the Reports tab',
      tabPages.ActiveTab = tiReports);
    DoClickItem(3);
    DoCheck('a click on the disabled Billing item changes nothing',
      (tabPages.ActiveTab = tiReports) and (Nav.SelectedIndex = 2));
    DoCheck('the Settings item is pinned in the footer',
      Nav.Items[4].Placement = nipFooter);
    DoClickItem(4);
    DoCheck('a click on Settings shows the Settings tab',
      tabPages.ActiveTab = tiSettings);
    DoClickItem(CS_NAVIGATION_MENU_INDEX);
    DoCheck('the menu button folds the bar into the rail', Nav.Collapsed);
    DoClickItem(0);
    DoCheck('a click on the rail icon shows the Dashboard tab',
      tabPages.ActiveTab = tiDashboard);
    DoClickItem(CS_NAVIGATION_MENU_INDEX);
    DoCheck('the menu button expands the bar again', not Nav.Collapsed);
    Nav.SelectedIndex := 1;
    DoCheck('SelectedIndex set in code switches the tab',
      tabPages.ActiveTab = tiInbox);
    chkDark.IsChecked := True;
    chkDarkChange(nil);
    DoCheck('the dark theme reaches the bar, the dashboard and the KPI cards',
      (Nav.Theme = utDark) and (Dashboard.Theme = utDark) and
      (kpiOrders.Theme = utDark));
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestLines.Count,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

