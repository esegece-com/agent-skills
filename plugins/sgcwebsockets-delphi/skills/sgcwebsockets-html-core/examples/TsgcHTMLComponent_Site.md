# TsgcHTMLComponent_Site - Example

Extracted from `sgcSiteDemo_Pages.pas` in the **60.HTML/01.RunTime/07.Site** demo: the interface `uses` clause, the `TsgcHTMLComponent_Site` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Site](../reference/api/TsgcHTMLComponent_Site.md)
Source demo: `60.HTML/01.RunTime/07.Site` (file `sgcSiteDemo_Pages.pas`)

```pascal
uses
  SysUtils, Classes;

  oSite: TsgcHTMLComponent_Site;

class function TsgcSiteDemoPages.BuildDemo(const aPage, aLayout, aTheme,
  aMode: string; const aBaseURL: string): string;
var
  oSite: TsgcHTMLComponent_Site;
  vPage, vLayout, vTheme, vMode: string;
begin
  vPage := NormPage(aPage);
  vLayout := NormLayout(aLayout);
  vTheme := NormTheme(aTheme);
  vMode := NormMode(aMode);

  oSite := TsgcHTMLComponent_Site.Create(nil);
  try
    oSite.Title := 'sgcHTML Site Layouts';
    oSite.OnPrepareTemplate := TsgcSiteDemoNavigation.DoPrepareTemplate;

    // Layout
    if vLayout = 'sidebar-left' then
      oSite.Layout := slSidebarLeft
    else if vLayout = 'sidebar-right' then
      oSite.Layout := slSidebarRight
    else if vLayout = 'topnav' then
      oSite.Layout := slTopNav
    else if vLayout = 'iconrail' then
      oSite.Layout := slIconRail
    else if vLayout = 'offcanvas' then
      oSite.Layout := slOffcanvas
    else
      oSite.Layout := slTopNavSidebarLeft;

    // Theme preset
    if vTheme = 'violet' then
      oSite.Theme.Preset := stpViolet
    else if vTheme = 'emerald' then
      oSite.Theme.Preset := stpEmerald
    else if vTheme = 'slate' then
      oSite.Theme.Preset := stpSlate
    else if vTheme = 'dark' then
      oSite.Theme.Preset := stpDark
    else
      oSite.Theme.Preset := stpBlue;

    // Theme mode
    if vMode = 'dark' then
      oSite.Theme.Mode := stmDark
    else if vMode = 'system' then
      oSite.Theme.Mode := stmSystem
    else
      oSite.Theme.Mode := stmLight;

    oSite.Brand.Text := 'eSeGeCe';
    oSite.Brand.Href := '/';
    oSite.Header.ShowThemeSwitcher := True;
    oSite.Header.ShowUser := True;
    oSite.Header.UserName := 'Demo User';
    oSite.Footer.Text := '(c) 2026 eSeGeCe.com';
    oSite.CustomHead :=
      '<link rel="stylesheet" href="/bootstrap-icons.min.css">';

    // Menu: each item routes to a DIFFERENT page while preserving the current
    // layout/theme/mode. The item matching the active page is highlighted.
    oSite.AddMenu('Dashboard', BuildURL('dashboard', vLayout, vTheme, vMode,
      aBaseURL), CS_BI_MENU_DASH).Active := (vPage = 'dashboard');
    oSite.AddMenu('Customers', BuildURL('customers', vLayout, vTheme, vMode,
      aBaseURL), CS_BI_MENU_CUST).Active := (vPage = 'customers');
    oSite.AddMenu('Orders', BuildURL('orders', vLayout, vTheme, vMode,
      aBaseURL), CS_BI_MENU_ORDERS).Active := (vPage = 'orders');
    oSite.AddMenu('Reports', BuildURL('reports', vLayout, vTheme, vMode,
      aBaseURL), CS_BI_MENU_REPORTS).Active := (vPage = 'reports');
    oSite.AddMenu('Settings', BuildURL('settings', vLayout, vTheme, vMode,
      aBaseURL), CS_BI_MENU_SETTINGS).Active := (vPage = 'settings');

    // Content: the switcher card (carries the current page) then the
    // page-specific body, both produced by node-tree builders.
    oSite.AddContent(BuildSwitcher(vPage, vLayout, vTheme, vMode, aBaseURL));
    if vPage = 'customers' then
      oSite.AddContent(BuildCustomersBody)
    else if vPage = 'orders' then
      oSite.AddContent(BuildOrdersBody)
    else if vPage = 'reports' then
      oSite.AddContent(BuildReportsBody)
    else if vPage = 'settings' then
      oSite.AddContent(BuildSettingsBody(BuildURL('settings', vLayout, vTheme,
        vMode, aBaseURL)))
    else
      oSite.AddContent(BuildDashboardBody);

    Result := oSite.HTML;
  finally
    oSite.Free;
  end;
end;

```

