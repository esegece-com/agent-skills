# TsgcHTMLThemeBuilder - Example

Extracted from `sgcFileManagerDemo_Pages.pas` in the **60.HTML/01.RunTime/28.FileManager** demo: the interface `uses` clause, the `TsgcHTMLThemeBuilder` instance declarations and the routines that use them.

API reference: [TsgcHTMLThemeBuilder](../reference/api/TsgcHTMLThemeBuilder.md)
Source demo: `60.HTML/01.RunTime/28.FileManager` (file `sgcFileManagerDemo_Pages.pas`)

```pascal
uses
  SysUtils, Classes, SyncObjs,
  // sgc
  sgcHTML_Enums, sgcHTML_Component, sgcHTML_Component_Site,
  sgcHTML_Template_Bootstrap, sgcHTML_Component_FileManager,
  sgcHTML_Component_ActivityFeed, sgcHTML_Component_Presence,
  sgcHTML_Component_Chart, sgcHTML_Session;

  oTheme: TsgcHTMLThemeBuilder;

function TsgcFileManagerDemoPages.BuildPage(const aTheme: string): string;
var
  oSite: TsgcHTMLComponent_Site;
  oTheme: TsgcHTMLThemeBuilder;
  vUser: Integer;
  vBody, vCSS: string;
begin
  vUser := SessionUser(sgcHTMLRequestSession);
  vBody := BuildBody(vUser);
  vCSS := GetCSSOf(FFileManager1) + GetCSSOf(FActivity1) + GetCSSOf(FPresence1)
    + GetCSSOf(FChart1) + CS_PORTAL_CSS;
  oTheme := TsgcHTMLThemeBuilder.Create(nil);
  oSite := TsgcHTMLComponent_Site.Create(nil);
  try
    // the brand palette, in the mode chosen with the theme buttons
    if aTheme = 'dark' then
    begin
      oTheme.SetDarkDefaults;
      oTheme.PrimaryColor := '#818cf8';
      oSite.Theme.Mode := stmDark;
    end
    else if aTheme = 'system' then
    begin
      oTheme.SetSystemDefaults;
      oTheme.PrimaryColor := '#6366f1';
      oSite.Theme.Mode := stmSystem;
    end
    else
    begin
      oTheme.SetLightDefaults;
      oTheme.PrimaryColor := '#6366f1';
      oSite.Theme.Mode := stmLight;
    end;
    oTheme.BorderRadius := '0.6rem';
    oSite.Title := 'sgc Document Portal';
    oSite.Layout := slTopNav;
    oSite.ContentFluid := True;
    oSite.Theme.Preset := stpViolet;
    oSite.Brand.Text := 'sgc Document Portal';
    oSite.Brand.Href := CS_FM_PAGE_HOME;
    oSite.Header.ExtraHTML := GetHeaderHTML(vUser, aTheme);
    oSite.Footer.Text := 'sgc Document Portal, a fictional company. ' +
      'Built with sgcHTML: File Manager, Activity Feed, Presence, Stat ' +
      'Cards, Chart, Modal and Signature Pad.';
    oSite.CustomCSS := vCSS;
    // htmx sends the server events, its ws extension keeps the live sync
    oSite.CustomHead :=
      '<link rel="stylesheet" href="/bootstrap-icons.min.css">' +
      '<script src="/htmx.min.js"></script>';
{$IFDEF SGC_EDT_PRO}
    oSite.CustomHead := oSite.CustomHead +
      '<script src="/htmx-ext-ws.min.js"></script>';
{$ENDIF}
    oSite.CustomHead := oSite.CustomHead + oTheme.GetHTML;
    oSite.OnPrepareTemplate := DoPrepareTemplate;
    oSite.AddContent(vBody);
    Result := oSite.HTML;
  finally
    oSite.Free;
    oTheme.Free;
  end;
end;

```

