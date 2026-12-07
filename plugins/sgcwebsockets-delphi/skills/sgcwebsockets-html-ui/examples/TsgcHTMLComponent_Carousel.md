# TsgcHTMLComponent_Carousel - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_Carousel` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Carousel](../reference/api/TsgcHTMLComponent_Carousel.md)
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

  oCarousel: TsgcHTMLComponent_Carousel;

function TShopPages.BuildHomePage(const aSession: TShopSession;
  const aReturnTo: string; aOpenChat: Boolean): string;
var
  oRoot: TsgcHTMLNodeList;
  oCarousel: TsgcHTMLComponent_Carousel;
  oHeroWrap, oCtaWrap: TsgcHTMLContainer;
  oHeroBtn: TsgcHTMLButton;
  oSectionHeading: TsgcHTMLHeading;
  oGrid, oCol: TsgcHTMLContainer;
  vInfo: TShopStoreInfo;
  vCatalog: TArray<TShopProduct>;
  vFeatured: TArray<TShopProduct>;
  vI: Integer;
  vBody: string;
begin
  vInfo := sgcShopGetStoreInfo;
  vCatalog := sgcShopGetCatalog;

  // One product per category (the catalog is seeded 4-per-category, so every
  // 4th entry starting at 0 lands on a fresh category's first product).
  SetLength(vFeatured, 0);
  vI := 0;
  while vI <= High(vCatalog) do
  begin
    SetLength(vFeatured, Length(vFeatured) + 1);
    vFeatured[High(vFeatured)] := vCatalog[vI];
    Inc(vI, 4);
  end;

  oRoot := TsgcHTMLNodeList.Create;
  oCarousel := TsgcHTMLComponent_Carousel.Create(nil);
  try
    oCarousel.CarouselID := 'shopHeroCarousel';
    oCarousel.CSSHeight := '340px';
    oCarousel.ShowIndicators := True;
    oCarousel.ShowControls := True;
    oCarousel.Autoplay := True;
    oCarousel.Interval := 5000;
    oCarousel.Dark := True;
    oCarousel.AddSlide(sgcShopSVGDataURI(CS_SHOP_HERO_SVG_1),
      vInfo.Name + ' - New Arrivals',
      'Discover the latest laptops, audio, smart home ' + 'and wearables.');
    oCarousel.AddSlide(sgcShopSVGDataURI(CS_SHOP_HERO_SVG_2), 'Free Shipping',
      vInfo.ShippingPolicy);
    oCarousel.AddSlide(sgcShopSVGDataURI(CS_SHOP_HERO_SVG_3),
      'TechNest Season Sale',
      'Great deals across every category, all season long.');

    oHeroWrap := TsgcHTMLContainer.Create('div');
    oHeroWrap.CSSClass := 'rounded-4 overflow-hidden shadow-sm mb-3';
    oHeroWrap.AddRaw(oCarousel.HTML);
    oRoot.Add(oHeroWrap);

    oCtaWrap := TsgcHTMLContainer.Create('div');
    oCtaWrap.CSSClass := 'text-center mb-5';
    oHeroBtn := TsgcHTMLButton.Create('Shop the catalog', bsPrimary);
    oHeroBtn.Href := '/catalog';
    oHeroBtn.CSSClass := 'btn-lg';
    oCtaWrap.Add(oHeroBtn);
    oRoot.Add(oCtaWrap);

    oSectionHeading := TsgcHTMLHeading.Create('Featured products', 2);
    oSectionHeading.CSSClass := 'h4 mb-3';
    oRoot.Add(oSectionHeading);

    oGrid := TsgcHTMLContainer.Create('div');
    oGrid.CSSClass := 'row row-cols-1 row-cols-md-2 row-cols-lg-4 g-3 mb-4';
    for vI := 0 to High(vFeatured) do
    begin
      oCol := TsgcHTMLContainer.Create('div');
      oCol.CSSClass := 'col';
      oCol.AddRaw(BuildProductCard(vFeatured[vI]));
      oGrid.Add(oCol);
    end;
    oRoot.Add(oGrid);

    vBody := oRoot.HTML;
  finally
    oCarousel.Free;
    oRoot.Free;
  end;

  Result := BuildPageShell(vInfo.Name, vBody, 'home', aReturnTo, aSession,
    aOpenChat);
end;

```

