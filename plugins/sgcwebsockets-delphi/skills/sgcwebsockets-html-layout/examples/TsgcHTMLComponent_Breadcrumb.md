# TsgcHTMLComponent_Breadcrumb - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_Breadcrumb` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Breadcrumb](../reference/api/TsgcHTMLComponent_Breadcrumb.md)
Source demo: `60.HTML/01.RunTime/10.ShopAssistant` (file `sgcShop_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.Generics.Collections,
  System.NetEncoding,
  // sgcHTML
  sgcHTML_Enums, sgcHTML_Nodes, sgcHTML_Nodes_Bootstrap, sgcHTML_Nodes_Forms,
  sgcHTML_Helpers, sgcHTML_Template_Bootstrap, sgcHTML_Component,
  sgcHTML_Component_AIChat, sgcHTML_Component_Badge,
  sgcHTML_Component_NavBar, sgcHTML_Component_Carousel,
  sgcHTML_Component_Rating, sgcHTML_Component_Breadcrumb,
  sgcHTML_Component_Tabs, sgcHTML_Component_Accordion,
  sgcHTML_Component_ButtonGroup, sgcHTML_Component_Toast,
  sgcHTML_Component_AutoComplete,
  // sgc
  sgcShop_Types, sgcShop_Catalog;

  oBreadcrumb: TsgcHTMLComponent_Breadcrumb;

function TShopPages.BuildBreadcrumbHTML(const aTexts,
  aHrefs: array of string): string;
var
  oBreadcrumb: TsgcHTMLComponent_Breadcrumb;
  oItem: TsgcHTMLBreadcrumbItem;
  vI: Integer;
begin
  oBreadcrumb := TsgcHTMLComponent_Breadcrumb.Create(nil);
  try
    for vI := 0 to High(aTexts) do
    begin
      oItem := oBreadcrumb.Items.Add;
      oItem.Text := aTexts[vI];
      // The last crumb always renders active/no-link regardless of Href or
      // Active (TsgcHTMLComponent_Breadcrumb.GetHTML: i = Count-1 forces
      // it), so aHrefs[High] is never actually used.
      if vI < High(aTexts) then
        oItem.Href := aHrefs[vI];
    end;
    Result := oBreadcrumb.HTML;
  finally
    oBreadcrumb.Free;
  end;
end;

```

