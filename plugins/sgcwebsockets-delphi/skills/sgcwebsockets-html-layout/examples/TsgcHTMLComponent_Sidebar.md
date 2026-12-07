# TsgcHTMLComponent_Sidebar - Example

Extracted from `sgcHTMXDemo_Pages.pas` in the **60.HTML/01.RunTime/05.HTMX** demo: the interface `uses` clause, the `TsgcHTMLComponent_Sidebar` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Sidebar](../reference/api/TsgcHTMLComponent_Sidebar.md)
Source demo: `60.HTML/01.RunTime/05.HTMX` (file `sgcHTMXDemo_Pages.pas`)

```pascal
uses
  SysUtils, Classes;

  oSidebar: TsgcHTMLComponent_Sidebar;

class function TsgcHTMXDemoPages.BuildShell: string;
var
  oSidebar: TsgcHTMLComponent_Sidebar;
  oItem: TsgcHTMLSidebarItem;
  oMain: TsgcHTMLContainer;
begin
  oSidebar := TsgcHTMLComponent_Sidebar.Create(nil);
  try
    oSidebar.Brand := 'htmx Demo';
    oSidebar.Dark := True;
    oSidebar.CSSWidth := '220px';
    oSidebar.Fixed := True;
    oSidebar.SidebarID := 'sgcSidebar';
    oSidebar.FooterText := 'sgcHTML component library';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Live Dashboard';
    oItem.Href := '/demo/dashboard';
    oItem.Active := True;
    oSidebar.Items.Add.Divider := True;
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Smart Search';
    oItem.Href := '/demo/search';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Step Wizard';
    oItem.Href := '/demo/wizard';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Activity Feed';
    oItem.Href := '/demo/feed';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Inline Edit';
    oItem.Href := '/demo/edit';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Validation';
    oItem.Href := '/demo/validate';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Delete Row';
    oItem.Href := '/demo/delete';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Infinite Scroll';
    oItem.Href := '/demo/scroll';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Shopping Cart';
    oItem.Href := '/demo/cart';
    oItem := oSidebar.Items.Add;
    oItem.Text := 'Cascade Select';
    oItem.Href := '/demo/cascade';
    oMain := TsgcHTMLContainer.Create;
    try
      oMain.ID := 'demo-content';
      oMain.AddRaw(BuildDemoDashboard);
      Result := CS_PAGE_HEAD + oSidebar.HTML + oMain.HTML + BuildProductFooter +
        CS_PAGE_FOOT;
    finally
      oMain.Free;
    end;
  finally
    oSidebar.Free;
  end;
end;

```

