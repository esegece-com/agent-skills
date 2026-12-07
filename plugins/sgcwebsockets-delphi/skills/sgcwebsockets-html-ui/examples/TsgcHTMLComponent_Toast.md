# TsgcHTMLComponent_Toast - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_Toast` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Toast](../reference/api/TsgcHTMLComponent_Toast.md)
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

  oToast: TsgcHTMLComponent_Toast;

function TShopPages.BuildCartToastHTML: string;
var
  oToast: TsgcHTMLComponent_Toast;
  vToastHTML: string;
begin
  oToast := TsgcHTMLComponent_Toast.Create(nil);
  try
    oToast.ToastID := 'shopCartToast';
    oToast.Title := 'TechNest';
    oToast.Body := '<span id="shopCartToastMsg">Added to cart.</span>';
    oToast.ColorStyle := hcLight;
    oToast.AutoHide := True;
    oToast.Delay := 2500;
    vToastHTML := oToast.HTML;
    // The component always renders class="toast ... show" (visible right
    // away); this toast only appears on demand via shopAddToCart(), so the
    // initial 'show' is stripped here - bootstrap.Toast.show() re-adds it.
    vToastHTML := StringReplace(vToastHTML, ' show"', '"', [rfReplaceAll]);
    Result := TsgcHTMLComponent_Toast.BuildContainer(vToastHTML, tpTopEnd);
  finally
    oToast.Free;
  end;
end;

```

