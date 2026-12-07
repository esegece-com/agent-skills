# TsgcHTMLComponent_Accordion - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_Accordion` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Accordion](../reference/api/TsgcHTMLComponent_Accordion.md)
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

  oAccordion: TsgcHTMLComponent_Accordion;

function TShopPages.BuildAboutPage(const aSession: TShopSession;
  const aReturnTo: string; aOpenChat: Boolean): string;
var
  oRoot: TsgcHTMLNodeList;
  oHeading: TsgcHTMLHeading;
  oCard: TsgcHTMLCard;
  oList: TsgcHTMLDescriptionList;
  oFaqHeading: TsgcHTMLHeading;
  oAccordion: TsgcHTMLComponent_Accordion;
  oAccItem: TsgcHTMLAccordionItem;
  vInfo: TShopStoreInfo;
  vBody: string;
begin
  vInfo := sgcShopGetStoreInfo;

  oRoot := TsgcHTMLNodeList.Create;
  try
    oRoot.AddRaw(BuildBreadcrumbHTML(['Home', 'About'], ['/', '']));

    oHeading := TsgcHTMLHeading.Create('About ' + vInfo.Name, 1);
    oHeading.CSSClass := 'mb-4';
    oRoot.Add(oHeading);

    oCard := TsgcHTMLCard.Create;
    oCard.CSSClass := 'shadow-sm mb-4';
    oCard.BodyClass := 'card-body';

    oList := TsgcHTMLDescriptionList.Create;
    oList.TermClass := 'col-sm-3 text-muted';
    oList.DescClass := 'col-sm-9';
    oList.AddItem('Founded', IntToStr(vInfo.FoundedYear));
    oList.AddItem('Hours', vInfo.Hours);
    oList.AddItem('Shipping', vInfo.ShippingPolicy);
    oList.AddItem('Returns', vInfo.ReturnPolicy);
    oList.AddItem('Contact', vInfo.ContactEmail);
    oCard.Body.Add(oList);

    oRoot.Add(oCard);

    oFaqHeading := TsgcHTMLHeading.Create('Frequently asked questions', 2);
    oFaqHeading.CSSClass := 'h4 mb-3';
    oRoot.Add(oFaqHeading);

    oAccordion := TsgcHTMLComponent_Accordion.Create(nil);
    try
      oAccordion.AccordionID := 'shopFaq';

      oAccItem := oAccordion.Items.Add;
      oAccItem.Title := 'What are your store hours?';
      oAccItem.Content := vInfo.Hours;
      oAccItem.Expanded := True;

      oAccItem := oAccordion.Items.Add;
      oAccItem.Title := 'What is your shipping policy?';
      oAccItem.Content := vInfo.ShippingPolicy;

      oAccItem := oAccordion.Items.Add;
      oAccItem.Title := 'What is your return policy?';
      oAccItem.Content := vInfo.ReturnPolicy;

      oAccItem := oAccordion.Items.Add;
      oAccItem.Title := 'How do I contact support?';
      oAccItem.Content := 'Email us at ' + vInfo.ContactEmail +
        ', or ask Nova, our shop assistant, right from this site.';

      oRoot.AddRaw(oAccordion.HTML);
    finally
      oAccordion.Free;
    end;

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;

  Result := BuildPageShell('About', vBody, 'about', aReturnTo, aSession,
    aOpenChat);
end;

```

