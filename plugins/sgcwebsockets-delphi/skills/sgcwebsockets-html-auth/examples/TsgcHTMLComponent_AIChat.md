# TsgcHTMLComponent_AIChat - Example

Extracted from `sgcShop_Pages.pas` in the **60.HTML/01.RunTime/10.ShopAssistant** demo: the interface `uses` clause, the `TsgcHTMLComponent_AIChat` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_AIChat](../reference/api/TsgcHTMLComponent_AIChat.md)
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

  oAIChat: TsgcHTMLComponent_AIChat;

function TShopPages.BuildChatWidgetHTML(const aSession: TShopSession;
  const aReturnTo: string; aOpenChat: Boolean): string;
var
  oAIChat: TsgcHTMLComponent_AIChat;
  oRoot: TsgcHTMLNodeList;
  oOuter, oHeader, oStrong, oClose, oFormWrap, oCardBody: TsgcHTMLContainer;
  oForm: TsgcHTMLForm;
  oMsgField: TsgcHTMLField;
  oSendBtn: TsgcHTMLButton;
  oBubble: TsgcHTMLContainer;
  vI: Integer;
  vPanelDisplay, vBubbleDisplay: string;
begin
  oAIChat := TsgcHTMLComponent_AIChat.Create(nil);
  try
    oAIChat.AIChatID := 'shopChat';
    oAIChat.AIName := 'Nova';
    oAIChat.WelcomeMessage := 'Hi, I''m Nova! Ask me about TechNest ' +
      'products, pricing, stock, shipping or returns.';
    oAIChat.RAGEnabled := True;
    oAIChat.ShowModelSelector := False;
    oAIChat.StreamingEnabled := False;
    oAIChat.ShowSourceReferences := True;
    oAIChat.RAGLabel := 'Sources';
    oAIChat.RAGDisplayMode := rdCollapsible;
    // The component's own input form targets a JS/WS send handler this demo
    // does not wire up; a plain <form method="POST"> is rendered below
    // instead, matching the Helpdesk demo's synchronous, no-WebSocket flow.
    oAIChat.ShowInput := False;
    oAIChat.CSSHeight := '320px';

    for vI := 0 to High(aSession.Messages) do
      if aSession.Messages[vI].Role = scrUser then
        oAIChat.AddUserMessage(aSession.Messages[vI].Text)
      else
        oAIChat.AddAIMessageWithSources(aSession.Messages[vI].Text,
          aSession.Messages[vI].SourcesHTML);

    if aOpenChat then
    begin
      vPanelDisplay := 'flex';
      vBubbleDisplay := 'none';
    end
    else
    begin
      vPanelDisplay := 'none';
      vBubbleDisplay := 'flex';
    end;

    oRoot := TsgcHTMLNodeList.Create;
    try
      oOuter := TsgcHTMLContainer.Create('div');
      oOuter.Id := 'shopChatPanel';
      // Deliberately NOT Bootstrap's 'd-flex' utility class: it sets
      // 'display:flex !important', which would permanently beat the inline
      // display toggle below (shopToggleChat can never set it to 'none').
      // '.shop-chat-panel' (CS_SHOP_BASE_CSS) supplies its own plain
      // (non-!important) 'display:flex' instead.
      oOuter.CSSClass := 'shop-chat-panel';
      oOuter.Style := 'display:' + vPanelDisplay + ';';

      oHeader := TsgcHTMLContainer.Create('div');
      oHeader.CSSClass := 'card-header bg-primary text-white d-flex ' +
        'justify-content-between align-items-center';
      oStrong := TsgcHTMLContainer.Create('strong');
      oStrong.AddText('Nova');
      oStrong.AddRaw(' <span class="fw-normal small">&middot; ' +
        'TechNest Assistant</span>');
      oHeader.Add(oStrong);
      oClose := TsgcHTMLContainer.Create('button');
      oClose.Attributes := 'type="button" onclick="shopToggleChat()" ' +
        'aria-label="Close chat"';
      oClose.CSSClass := 'btn-close btn-close-white';
      oHeader.Add(oClose);
      oOuter.Add(oHeader);

      // The widget is added (not AddRaw'd), so the node tree renders it
      // without taking ownership; oAIChat is freed explicitly below.
      oOuter.Add(oAIChat);

      oFormWrap := TsgcHTMLContainer.Create('div');
      oFormWrap.CSSClass := 'card';
      oCardBody := TsgcHTMLContainer.Create('div');
      oCardBody.CSSClass := 'card-body p-2';

      oForm := TsgcHTMLForm.Create;
      oForm.Method := 'POST';
      oForm.Action := '/api/chat';
      oForm.CSSClass := 'd-flex gap-2';
      oForm.AddHidden('return_to', aReturnTo);

      oMsgField := TsgcHTMLField.Create(itText, 'message');
      oMsgField.Placeholder := 'Ask about products, shipping...';
      oMsgField.Required := True;
      oMsgField.MaxLength := 500;
      oMsgField.InputCSSClass := 'form-control form-control-sm';
      oForm.Add(oMsgField);

      oSendBtn := TsgcHTMLButton.Create('Send', bsPrimary);
      oSendBtn.ButtonType := 'submit';
      oSendBtn.CSSClass := 'btn-sm';
      oForm.Add(oSendBtn);

      oCardBody.Add(oForm);
      oFormWrap.Add(oCardBody);
      oOuter.Add(oFormWrap);

      oRoot.Add(oOuter);

      oBubble := TsgcHTMLContainer.Create('button');
      oBubble.Id := 'shopChatBubble';
      oBubble.Attributes := 'type="button" onclick="shopToggleChat()" ' +
        'aria-label="Open chat"';
      oBubble.CSSClass := 'btn btn-primary rounded-circle shop-chat-bubble';
      oBubble.Style := 'display:' + vBubbleDisplay + ';';
      oBubble.AddRaw('&#128172;');
      oRoot.Add(oBubble);

      oRoot.AddScript('function shopToggleChat(){' +
        'var p=document.getElementById(''shopChatPanel'');' +
        'var b=document.getElementById(''shopChatBubble'');' +
        'if(!p||!b)return;' +
        'if(p.style.display===''none''){p.style.display=''flex'';' +
        'b.style.display=''none'';}else{p.style.display=''none'';' +
        'b.style.display=''flex'';}}', False);

      Result := oRoot.HTML;
    finally
      oRoot.Free;
    end;
  finally
    oAIChat.Free;
  end;
end;

```

