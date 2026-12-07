# TsgcHTMLComponent_Rating - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_Rating` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Rating](../reference/api/TsgcHTMLComponent_Rating.md)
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

  oRating: TsgcHTMLComponent_Rating;

function BuildRatingHTML(const aProduct: TShopProduct): string;
var
  oRoot: TsgcHTMLNodeList;
  oRating: TsgcHTMLComponent_Rating;
  oValueSpan: TsgcHTMLContainer;
  vStars: Integer;
begin
  vStars := Round(aProduct.Rating);
  if vStars < 0 then
    vStars := 0
  else if vStars > 5 then
    vStars := 5;

  oRoot := TsgcHTMLNodeList.Create;
  oRating := TsgcHTMLComponent_Rating.Create(nil);
  try
    oRating.Value := vStars;
    oRating.MaxValue := 5;
    oRating.Size := '1rem';
    oRoot.AddRaw(oRating.HTML);

    oValueSpan := TsgcHTMLContainer.Create('span');
    oValueSpan.CSSClass := 'text-muted small ms-1';
    oValueSpan.AddText(FmtRating(aProduct.Rating) + ' (' +
      IntToStr(aProduct.ReviewCount) + ' reviews)');
    oRoot.Add(oValueSpan);

    Result := oRoot.HTML;
  finally
    oRating.Free;
    oRoot.Free;
  end;
end;

```

